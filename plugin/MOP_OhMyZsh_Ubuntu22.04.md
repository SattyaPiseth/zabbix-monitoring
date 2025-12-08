# Method of Procedure (MOP): Install and Configure Oh My Zsh on Ubuntu 22.04 LTS

## Scope and Outcome
- Install Zsh and Oh My Zsh for a single user on Ubuntu 22.04 LTS
- Set Zsh as the default shell
- Apply a DevOps-oriented plugin set and verify operation

## Preconditions
- You have sudo rights on the target host
- Internet access for apt and GitHub fetches
- Backup recommended: `cp ~/.zshrc ~/.zshrc.pre-ohmyzsh.$(date +%s) 2>/dev/null || true`

## Change Plan
1) Prepare system
   - `sudo apt update`
   - `sudo apt install -y zsh git curl`
   - Optional for prompt symbols: `sudo apt install -y fonts-powerline` (or install a Nerd Font on your terminal)
   - Validate: `zsh --version`

2) Make Zsh the default shell
   - `command -v zsh`
   - `chsh -s $(command -v zsh)`
   - Log out and back in (or start a new login shell) so the change takes effect

3) Install Oh My Zsh
   - Keep existing zshrc if present: `export KEEP_ZSHRC=yes`
   - Prevent auto-switch during install: `export RUNZSH=no`
   - Install: `sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"`
   - After install, start Zsh: `exec zsh` (or open a new terminal)

4) Configure DevOps plugin bundle
   Edit `~/.zshrc` plugins line:
   ```zsh
   plugins=(
     git docker docker-compose
     kubectl kubectx helm
     terraform ansible
     aws gcloud azure vault
     jenkins
     pip python pipenv virtualenv
     node npm yarn
     ssh-agent fzf aliases
   )
   ```
   - Save the file, then reload: `source ~/.zshrc` (or `exec zsh`)

5) Validation
   - `echo $SHELL` should show `/usr/bin/zsh` (or your zsh path)
   - `omz plugin list | grep -E "(docker|kube|terraform|aws|gcloud|azure|ansible)"`
   - `type omz` should report the Oh My Zsh CLI function

6) Plugin usage quick reference (DevOps bundle)
   - git: `gst` (status), `gco` (checkout), `gcmsg "msg"` (commit), `gl` (pull), `gp` (push)
   - docker: `dps` (ps), `dcu`/`dcd` (compose up/down), `dcb` (compose build)
   - kubectl/kubectx: `k get pods`, `kgp` (get pods), `kctx` (switch context), `kns` (switch namespace)
   - helm: `helm ls`, `h lint <chart>`, `h upgrade --install <release> <chart>`
   - terraform: `tf` (terraform), `tfi` (init), `tfp` (plan), `tfa` (apply), `tff` (fmt)
   - ansible: `ansible all -m ping`, `ansible-playbook site.yml`, `ansible-vault view vars.yml`
   - aws/gcloud/azure: completions + aliases; examples: `aws s3 ls`, `gcloud config list`, `az group list`
   - vault: `vault login`, `vault kv get <path>`
   - jenkins: `jenkins open`, `jenkins build <job>`
   - python stack: `workon <env>` (virtualenvwrapper if present), `pipenv shell`, `pip list`
   - node/npm/yarn: `npm run <script>`, `yarn start`, completions for package scripts
   - ssh-agent: auto-start agent; `ssh-add -l` to confirm keys loaded
   - fzf: `Ctrl+R` for fuzzy history search, `fzf` for files (if installed)
   - aliases: `alias` or `omz plugin list-available` to discover shortcuts

7) Optional UX helpers (external plugins)
   - zsh-autosuggestions (context7: zsh-users/zsh-autosuggestions)
     - Install: `git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions`
     - Enable: add `zsh-autosuggestions` to `plugins=(...)`
     - Effect: shows faint inline suggestions from history as you type; press → or End to accept
   - zsh-syntax-highlighting
     - Install: `git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting`
     - Enable: add `zsh-syntax-highlighting` as the LAST entry in `plugins=(...)` to avoid conflicts
     - Effect: colors commands/flags/paths and highlights errors before you run them
   - Load order tip: in `plugins=(...)` keep `... zsh-autosuggestions zsh-syntax-highlighting)` with syntax-highlighting last.

## Rollback
- Restore previous shell: `chsh -s $(command -v bash)` and re-login
- Restore config if backed up: `mv ~/.zshrc.pre-ohmyzsh.* ~/.zshrc` (pick the right backup)
- Remove framework: `rm -rf ~/.oh-my-zsh`

## Maintenance
- Update Oh My Zsh periodically: `omz update`
- Adjust plugin list to match installed tools to keep startup fast
