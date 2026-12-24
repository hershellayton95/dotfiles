# Dotfiles

Repository privato per la gestione dei dotfile e delle configurazioni personali/aziendali tramite **[chezmoi](https://www.chezmoi.io/)** con crittografia **[age](https://github.com/FiloSottile/age)**.

Supporta profili **Casa / Lavoro** e si adatta automaticamente a **Arch Linux**, **Arch WSL** e **Fedora**.

---

## Architettura e principi

- **Crittografia (`age`):** tutti i file sensibili (chiavi SSH e GPG private, token `.env`, kubeconfig, VPN, certificati) sono cifrati con `age`. La chiave privata (`~/.config/chezmoi/key.txt`) **non è nel repository** ed è custodita in **KeePassXC**.
- **Profili automatici (`.chezmoi.toml.tmpl`):**
  - `is_work`: richiesto una sola volta durante `chezmoi init`.
  - `is_wsl`: rilevato automaticamente dal kernel.
  - `distro`: rilevato automaticamente (`arch`, `fedora`, ecc.).
- **Esclusioni intelligenti (`.chezmoiignore`):**
  - Isola i file aziendali da quelli personali (non vengono mai decifrati né scritti sulla macchina sbagliata).
  - Applica le configurazioni dei tool (es. `atuin`, `k9s`, `starship`, `nvim`) solo se il binario è presente nel `$PATH` tramite `lookPath`.
- **Sicurezza Git (`.githooks/pre-commit`):** blocca automaticamente il commit di file `.age` non cifrati, nomi di file sensibili o token in chiaro, con scansione opzionale tramite `gitleaks`.
- **Separazione dei ruoli:** questo repo gestisce solo `$HOME`. I pacchetti di sistema, i font (es. `FiraCode Nerd Font`) e i timer `systemd` sono gestiti dal package manager e dal repo [`workstation-setup`](https://github.com/hershellayton95/workstation-setup).

---

## Setup su una nuova macchina

### 1. Installa i prerequisiti

- **Arch Linux / Arch WSL:**
  ```bash
  sudo pacman -S --needed chezmoi age git gitleaks
  ```
- **Fedora:**
  ```bash
  sudo dnf install chezmoi age git gitleaks
  ```

### 2. Ripristina la chiave privata `age`

Copia la chiave salvata in **KeePassXC** dentro `~/.config/chezmoi/key.txt`:

```bash
mkdir -p ~/.config/chezmoi
nano ~/.config/chezmoi/key.txt
chmod 600 ~/.config/chezmoi/key.txt
```

### 3. Inizializza e applica i dotfile

```bash
# Usa HTTPS se non hai ancora le chiavi SSH su questa macchina
chezmoi init https://github.com/hershellayton95/dotfiles.git

# Verifica cosa verrà applicato e cosa viene ignorato
chezmoi ignored
chezmoi diff

# Applica le configurazioni (importa automaticamente anche le chiavi GPG)
chezmoi apply -v
```

### 4. Attiva gli hook di sicurezza (e passa a SSH)

```bash
chezmoi cd
git config core.hooksPath .githooks

# Opzionale: se avevi clonato via HTTPS e ora hai le chiavi SSH
git remote set-url origin git@github.com:hershellayton95/dotfiles.git
```

### 5. Ricarica la shell

```bash
exec $SHELL
```

---

## Gestione file e convenzioni

| Categoria | Dove vive | Note | Gestione |
| --- | --- | --- | --- |
| **Git** | `~/.gitconfig`, `~/.config/git/.gitconfig-*` | Gestione multi-identità tramite `includeIf` (incluso `~/.local/share/chezmoi/**`). I file di lavoro possono essere cifrati e isolati. | Gestito via `lookPath "git"`. |
| **SSH** | `~/.ssh/config`, `id_ed25519_*` | Chiavi private sempre con `--encrypt` (permessi `0600` automatici). `known_hosts` escluso. | Gestito via `lookPath "ssh"`. |
| **GPG** | `~/.gnupg/private-keys.asc`, `ownertrust.txt` | Tutte le chiavi private esportate in un unico file cifrato con `--encrypt`. Importate automaticamente via `run_onchange_import-gpg.sh.tmpl` solo quando il file cifrato cambia. | Gestito via `command -v gpg`. |
| **Zsh & Banner** | `~/.zsh/zshrc`, `~/.zsh/zsh-banner` | Funzione unificata `_workstation_banners` nel prompt + wrapper `chezmoi()` per pulizia automatica della cache di drift. | Caricato da Zsh. |
| **Token e `.env`** | `~/.config/env/secrets-{personal,work}.env` | Sempre cifrati con `--encrypt` e caricati condizionalmente dalla shell. | |
| **Atuin** | `~/.config/atuin/config.toml` | Solo configurazione. Database (`history.db`) sincronizzato tramite sync nativo di Atuin; chiave sync in KeePassXC. | Gestito via `lookPath "atuin"`. |
| **k9s** | `~/.config/k9s/{config,plugins,aliases}.yaml`, `skins/`, `plugins/` | Solo configurazione e temi. Esclusi stato/cache dei cluster. | Gestito via `lookPath "k9s"`. |
| **Starship** | `~/.config/starship.toml` | | Gestito via `lookPath "starship"`. |

---

## Banner di stato Zsh (`.zsh/zsh-banner`)

Per evitare *alert fatigue*, il terminale mostra avvisi solo quando è necessario intervenire:

- **Drift `chezmoi` (rosso):** segnala file locali non allineati (`~/.cache/chezmoi-drift.txt`). Il wrapper `chezmoi()` rimuove automaticamente il banner al termine di `apply`, `update` o `re-add` quando lo stato torna pulito.
- **Errore `ansible-pull` (rosso):** appare se `/var/lib/ansible-pull/failed` è presente dopo un run fallito del servizio `systemd`.
- **Promemoria aggiornamento Arch (blu):** appare se sono passati più di **14 giorni** dall'ultimo `starting full system upgrade` in `/var/log/pacman.log` (si azzera automaticamente dopo `yay` o `pacman -Syu`).

---

## Workflow quotidiano

- **Aggiornare questa macchina dal repo remoto:**
  ```bash
  chezmoi update
  ```
- **Aggiungere un nuovo file normale o cifrato:**
  ```bash
  chezmoi add ~/.config/app/config.toml
  chezmoi add --encrypt ~/.config/app/secrets.env
  ```
- **Importare nel repo modifiche fatte localmente nella `$HOME`:**
  ```bash
  chezmoi re-add              # Per file normali e cifrati
  chezmoi merge ~/.ssh/config # Per file template (.tmpl)
  ```
- **Modificare direttamente un file (anche cifrato) dal repo:**
  ```bash
  chezmoi edit ~/.config/env/secrets-personal.env
  chezmoi apply
  ```
- **Aggiornare le chiavi GPG tracciate** (dopo nuove chiavi o rinnovo scadenze):
  ```bash
  gpg --armor --export-secret-keys > ~/.gnupg/private-keys.asc
  gpg --export-ownertrust > ~/.gnupg/ownertrust.txt
  chmod 600 ~/.gnupg/private-keys.asc ~/.gnupg/ownertrust.txt

  chezmoi add --encrypt ~/.gnupg/private-keys.asc
  chezmoi add ~/.gnupg/ownertrust.txt
  ```
  *(Al successivo `chezmoi apply`, l'hash in `run_onchange_import-gpg.sh.tmpl` cambierà e le chiavi verranno re-importate automaticamente sulle altre macchine.)*
- **Fare commit e push:**
  ```bash
  chezmoi cd
  git add . && git commit -m "chore: update dotfiles" && git push
  ```