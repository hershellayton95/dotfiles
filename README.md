# Dotfiles

Repository privato per la gestione dei dotfile e delle configurazioni personali/aziendali tramite **[chezmoi](https://www.chezmoi.io/)** con crittografia **[age](https://github.com/FiloSottile/age)**.

Supporta profili **Casa / Lavoro** e si adatta automaticamente a **Arch Linux**, **Arch WSL** e **Fedora**.

---

## Architettura e principi

* **Crittografia (`age`):** tutti i file sensibili (chiavi SSH private, token `.env`, kubeconfig, VPN, certificati) sono cifrati con `age`. La chiave privata (`~/.config/chezmoi/key.txt`) **non è nel repository** ed è custodita in **KeePassXC**.
* **Profili automatici (`.chezmoi.toml.tmpl`):**
  * `is_work`: richiesto una sola volta durante `chezmoi init`.
  * `is_wsl`: rilevato automaticamente dal kernel.
  * `distro`: rilevato automaticamente (`arch`, `fedora`, ecc.).
* **Esclusioni intelligenti (`.chezmoiignore`):**
  * Isola i file aziendali da quelli personali (non vengono mai decifrati né scritti sulla macchina sbagliata).
  * Applica le configurazioni dei tool (es. `atuin`, `k9s`, `starship`, `nvim`) solo se il binario è presente nel `$PATH` tramite `lookPath`.
* **Sicurezza Git (`.githooks/pre-commit`):** blocca automaticamente il commit di file `.age` non cifrati, nomi di file sensibili o token in chiaro, con scansione opzionale tramite `gitleaks`.
* **Separazione dei ruoli:** questo repo gestisce solo `$HOME`. I pacchetti di sistema e i font (es. `FiraCode Nerd Font`) restano a carico del package manager (e di un futuro repo `ansible-pull`).

---

## Setup su una nuova macchina

### 1. Installa i prerequisiti
* **Arch Linux / Arch WSL:**
  ```bash
  sudo pacman -S --needed chezmoi age git gitleaks
  ```

* **Fedora:**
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

# Applica le configurazioni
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
| **SSH** | `~/.ssh/config`, `id_ed25519_*` | Chiavi private sempre con `--encrypt` (permessi `0600` automatici). `known_hosts` escluso. |Gestito via `lookPath "ssh"`. |
| **Token e `.env`** | `~/.config/env/secrets-{personal,work}.env` | Sempre cifrati con `--encrypt` e caricati condizionalmente dalla shell. | |
| **Atuin** | `~/.config/atuin/config.toml` | Solo configurazione. Database (`history.db`) sincronizzato tramite sync nativo di Atuin; chiave sync in KeePassXC. | Gestito via `lookPath "atuin"`. |
| **k9s** | `~/.config/k9s/{config,plugins,aliases}.yaml`, `skins/` , `plugins/` | Solo configurazione e temi. Esclusi stato/cache dei cluster. | Gestito via `lookPath "k9s"`. |
| **Starship** | `~/.config/starship.toml` | | Gestito via `lookPath "starship"`. |

---

## Workflow quotidiano

* **Aggiornare questa macchina dal repo remoto:**
```bash
chezmoi update
```


* **Aggiungere un nuovo file normale o cifrato:**
```bash
chezmoi add ~/.config/app/config.toml
chezmoi add --encrypt ~/.config/app/secrets.env
```


* **Importare nel repo modifiche fatte localmente nella `$HOME`:**
```bash
chezmoi re-add              # Per file normali e cifrati
chezmoi merge ~/.ssh/config # Per file template (.tmpl)
```


* **Modificare direttamente un file (anche cifrato) dal repo:**
```bash
chezmoi edit ~/.config/env/secrets-personal.env
chezmoi apply
```


* **Fare commit e push:**
```bash
chezmoi cd
git add . && git commit -m "chore: update dotfiles" && git push
```