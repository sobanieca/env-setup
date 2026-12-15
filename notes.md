# Notes

## Updating the dotfiles

`update-configs` (in `~/tools`) downloads the latest `bashrcx`, tmux, gitmux and Claude configs and the tools from this
repository, and the neovim configs when `nvim` is installed (see `neovim-setup`). In a local clone, `./sync` copies them
from the working tree instead.

## Server

### Re-running the setup scripts

`server-setup` and `dev-setup` can run again, e.g. to change the SSH port or the timezone. `server-setup` keeps the
previous user and port as defaults. `neovim-setup` can run again too, it updates Neovim to the latest release.

### Open or close ports

`server-setup --open-ports` only adds ports. Manage them later with ufw:

```bash
sudo ufw allow 8500/tcp
sudo ufw delete allow 8400/tcp
sudo ufw status verbose
```

### Check sshd

The effective configuration, after all files and `Match` blocks:

```bash
sudo sshd -T -C user=$USER,host=x,addr=203.0.113.1 | grep -Ei 'passwordauthentication|permitrootlogin|^port'
```

`server-setup` writes its settings to `/etc/ssh/sshd_config.d/00-env-setup.conf`. sshd takes the first value it reads
and the `00-` file is read first, so it wins over files like `50-cloud-init.conf`.

### Lock SSH to the login IP

`dev-setup` adds a block marked `# >>> env-setup: lock-ssh-ip >>>` to `~/.bashrc`. On each SSH login (not inside
tmux) it adds iptables rules that accept the SSH port only from the IP you connected from and drop SSH on the other IP
protocol. The rules are not persistent: after a reboot ufw's allow rule applies again. If your IP changes and you are
locked out, reboot the machine from the provider's panel and log in again. To turn it off, run
`dev-setup --no-lock-ip` or delete the block.

### Console login

The user has no password, so it can log in only with the SSH key. To log in from the provider's web console, set one:
`sudo passwd $USER`.

## Connect

`ssh-new-host` writes a `Host` block with keep-alives, connection sharing (`ControlMaster`) and one `LocalForward`
per port, and adds to `~/.bashrc` an alias plus `fwd-NAME` / `unfwd-NAME` functions:

```bash
my-dev                    # connect (same as: ssh my-dev)
fwd-my-dev 5173 6006      # forward more ports on the running connection
unfwd-my-dev 5173         # remove a forward
ssh -O exit my-dev        # close the shared connection and all its forwards
```

- All sessions and forwards share one connection, so `fwd-NAME` needs no second login. They also go down together if
  it drops. After a network drop the connection closes itself within 45 seconds (`ServerAliveInterval 15` x
  `ServerAliveCountMax 3`) and a new `ssh` connects again. To close it right away, run `ssh -O exit NAME`.
- `ControlPersist 10m` keeps the connection up for 10 minutes after the last session closes. Forwards added with
  `fwd-NAME` last only as long as the connection, put ports you always need into the config.
- `ssh-host-ip` without arguments lists the hosts with their HostName. `ssh-host-ip my-dev 203.0.113.7` changes the
  address and first closes a shared connection still open to the old one.
- The server's host key is stored in `~/.ssh/known_hosts` under the connection name (`HostKeyAlias NAME`), not
  under its IP, so a server with a dynamic IP does not ask to confirm the fingerprint again after an IP change. A
  different machine answering on that IP still triggers the "host key changed" warning.
- To remove a host, delete its `# ssh-new-host: NAME` blocks from `~/.ssh/config` and `~/.bashrc`.
- To install the client tools to `~/tools` instead of running them with `bash -c`:

  ```bash
  mkdir -p ~/tools
  for t in ssh-key-new ssh-new-host ssh-host-ip; do
      curl -fsSL https://raw.githubusercontent.com/sobanieca/env-setup/master/$t -o ~/tools/$t
      chmod +x ~/tools/$t
  done
  ```

- Connection sharing does not work with Windows OpenSSH (outside WSL and Git Bash). There, connect with plain flags:
  `ssh -o ServerAliveInterval=15 -L 8000:localhost:8000 -p {port} -i ~/.secret/ssh-keys/{name}-key {user}@{host}`

## Claude Remote Control on boot

`claude-rc-service` (set up by `dev-setup`) installs a systemd user service that keeps `claude remote-control` running
in a directory, so the machine's sessions are reachable from claude.ai/code and the Claude mobile app after every
reboot.

```bash
claude-rc-service -s same-dir ~/code   # what dev-setup runs
claude-rc-service ~/work               # worktree spawn mode, needs a git repository
systemctl --user status claude-rc          # is it running
journalctl --user -u claude-rc -f          # follow logs (session name, QR link)
systemctl --user disable --now claude-rc   # turn it off
```

## Claude usage window pinger

`claude-ping-cron` (set up by `dev-setup`) registers cron jobs that run `claude -p ping` at fixed hours, so the 5-hour
usage window always starts at a predictable time of day.

```bash
claude-ping-cron                       # default times, pings in ~/code
claude-ping-cron 04:00 09:01 14:01     # custom times (UTC)
claude-ping-cron --show                # print the registered jobs
claude-ping-cron --remove              # drop the jobs
tail -f ~/.claude/ping-cron.log        # what each run printed
```

Re-running it replaces its block in the crontab, other entries are left alone.

## Termux

Proot-distro has a bash init script which sets the TERM variable:
`./profile.d/termux-proot.sh:export TERM=xterm-256color`. Remove this line, it is not compatible with `tmux`.

## Font (Nerd font)

`termux.sh` installs the font in Termux. For other terminals (like Windows Terminal) install InconsolataGo from
`https://github.com/ryanoasis/nerd-fonts/releases/download/v3.0.2/InconsolataGo.zip`
([Nerd fonts](https://www.nerdfonts.com/font-downloads)).

# Tips & Tricks

## Git

`git config credential.useHttpPath true`:
Setup repo specific credentials (useful, if one wants to keep `env-setup` repo, but works with other Github repos)

`git config user.email {email}`:
Setup user email locally for given repository

`git diff main...`:
Show changes only from feature branch relative to main

`gsquash -m "feat: some feature" 3`:
Squash last 3 commits into a single one with given single-line message

## Neovim

`ctrl+w,W`:
Focus on floating window

`ctrl+w,=`:
Realign windows after resize

`ctrl+w,{number},+ - > <`:
Resize split pane (width / height)

`g?`:
While on nvim-tree - show keyboard shortcuts

`:messages`:
View debug messages (for instance `print()` results from lua script)

`:checkhealth`:
Display health checks which may help troubleshooting plugins issues. For instance, if on `save` file, error occurs that `!` is required, it's indicator that
something is messed up.

`VISUAL mode + gc/gb`:
Comment out highlighted text (line/block comment)

`:!gshow 3 % feat/some-branch`:
Show current file content from 3 days ago on `feat/some-branch`

`neovim tree, select folder, press '.', type 'tcd'`:
Change working directory temporarily for current tab/window. Useful when doing things like `live-grep` in specific folder.

`visual mode, select area, ':', 's/.{4}$/;$/`:
Replace end of line (4 last characters) with ; symbol;

`ctrl+k, shift+k`:
Refresh autocomplete, show documentation

`gf`:
Go to file under cursor (if path is available)

`:windo set scrollbind`:
Lock scroll

## Chrome

Remote debug - to enable remote debug (Chrome MCP etc.) use following to start chrome:

`"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="C:\Users\{My USER}\chrome-debug"`

## Claude Code

Configure MCP servers in `~/.claude.json` file under root level:

```json
"mcpServers": {                                                                        
  "chrome-devtools": {                                                                 
    "type": "stdio",                                                                   
    "command": "npx",                                                                  
    "args": [                                                                          
      "chrome-devtools-mcp@latest",                                                    
      "--browserUrl",                                                                  
      "http://localhost:9222"                                                          
    ],                                                                                 
    "env": {}                                                                          
  },                                                                                   
  "figma-remote-mcp": {                                                                
    "type": "http",                                                                    
    "url": "https://mcp.figma.com/mcp"                                                 
  },                                                                                   
  "grafana": {                                                                         
    "command": "uvx",                                                                  
    "args": [                                                                          
      "mcp-grafana",                                                                   
      "--enabled-tools",                                                               
      "clickhouse,prometheus,datasource,cloudwatch,runpanelquery,dashboard"            
    ],                                                                                 
    "env": {                                                                           
      "GRAFANA_URL": "{url}",                                    
      "GRAFANA_SERVICE_ACCOUNT_TOKEN": "*****"
    }                                                                                
  }                                                                                    
}                                                                                      
```

## WSL

To enable systemd, create `/etc/wsl.conf` with:

```
[boot]
systemd=true
```

`.wslconfig` content (in `C:\Users\<YourUsername>\.wslconfig`), mirrored network mode is beneficial:

```
[wsl2]
memory=14GB
processors=8
networkingMode=mirrored
```

## Docker

Docker writes its own iptables rules and ufw does not filter published ports, so out of the box every `-p` port is open
to the internet. `dev-setup` closes this in two layers:

1. **Bind to localhost.** `/etc/docker/daemon.json` sets `"ip": "127.0.0.1"` (the default bridge) and
   `default-network-opts.bridge."com.docker.network.bridge.host_binding_ipv4": "127.0.0.1"` (every network created
   afterwards, like the one Compose makes per project). `"ip"` alone does not cover those networks: there `-p 8080:80`
   binds to `0.0.0.0` and `[::]`. The option is stored when a network is created, so a network from before the change
   still binds publicly until it is created again (`docker compose down`, then `up`).
2. **Drop outside access in `DOCKER-USER`.** A block between `# >>> env-setup: docker-user >>>` markers in
   `/etc/ufw/after.rules` and `/etc/ufw/after6.rules` lets traffic from the Docker bridges (`docker*`, `br-*`) and
   replies through, and drops every new connection from anywhere else to a container. This also catches a port
   published on `0.0.0.0` or `[::]` explicitly. ufw loads the block on boot and on `ufw reload`, and Docker keeps the
   rules of `DOCKER-USER`. The host itself still reaches every published port.

Check it:

```bash
sudo iptables -S DOCKER-USER; sudo ip6tables -S DOCKER-USER
docker ps --format '{{.Names}} {{.Ports}}'   # no 0.0.0.0 or [::] expected
```

To let in a VPN or to open a port to everyone, add a line above the DROP lines of the block in both files, then
`sudo ufw reload` (`dev-setup` rewrites the block when run again):

```
-A DOCKER-USER -i tailscale0 -j RETURN
-A DOCKER-USER -p tcp -m conntrack --ctorigdstport 8080 -j RETURN
```

`DOCKER-USER` sees a packet after Docker rewrote its destination to the container, so match the published host port
with `--ctorigdstport`, not `--dport`. Not covered: containers with `--network host` (ufw's default deny on input
covers those) and Docker's nftables firewall backend, which does not use `DOCKER-USER` (the default is iptables).
