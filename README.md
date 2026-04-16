# zsh-selinux-completions

Zsh tab completions for SELinux and POSIX ACL command-line tools.

> **These completions were written by [Claude](https://claude.ai) (Anthropic's AI assistant), not by the repository owner.**

---

## Covered tools

| File | Command | Package (Fedora/RHEL) |
|---|---|---|
| `_setfacl` | `setfacl` | `acl` |
| `_getfacl` | `getfacl` | `acl` |
| `_semanage` | `semanage` | `policycoreutils-python-utils` |
| `_restorecon` | `restorecon` | `policycoreutils` |
| `_chcon` | `chcon` | `coreutils` |
| `_setsebool` | `setsebool` | `policycoreutils` |
| `_getsebool` | `getsebool` | `policycoreutils` |
| `_audit2allow` | `audit2allow` | `policycoreutils-python-utils` |
| `_ausearch` | `ausearch` | `audit` |
| `_sestatus` | `sestatus` | `policycoreutils` |
| `_seinfo` | `seinfo` | `setools-console` |
| `_sesearch` | `sesearch` | `setools-console` |
| `_semodule` | `semodule` | `policycoreutils` |

## Features

- **Full flag coverage** for all commands, including long and short forms where applicable
- **Subcommand dispatch** — `semanage` completions branch per subcommand (`fcontext`, `port`, `boolean`, `login`, `user`, `module`, `node`, `interface`, …) with each subcommand's own flags
- **Live system queries** — type, boolean, role, and user lists are populated dynamically from your running policy via `seinfo`, `semanage`, and `getsebool`. Falls back gracefully if the tools are absent or no policy is loaded
- **Auto-dash on Tab** — pressing Tab on an empty argument immediately shows the options list (inserts `-` as prefix) rather than falling through to file completion
- **`ausearch` multi-char flags** handled correctly — `ausearch` uses multi-character "short" flags like `-ga`, `-ge`, `-ts`, `-te` which are not valid in zsh's grouped brace syntax; each is declared individually to avoid `invalid argument` errors

## Requirements

- Zsh 5.1 or later
- For live completions: `policycoreutils`, `policycoreutils-python-utils`, `setools-console` installed and a loaded SELinux policy (`sestatus` shows `SELinux status: enabled`)

## Installation

### Option A — user-local (recommended)

```zsh
mkdir -p ~/.local/share/zsh/completions
git clone https://github.com/YOUR_USERNAME/zsh-selinux-completions.git
cp zsh-selinux-completions/_* ~/.local/share/zsh/completions/
```

In `~/.zshrc`, add the following **before** the `autoload -Uz compinit && compinit` line:

```zsh
fpath=(~/.local/share/zsh/completions $fpath)
```

Then rebuild the completion cache:

```zsh
rm -f ~/.zcompdump && exec zsh
```

### Option B — oh-my-zsh

```zsh
git clone https://github.com/YOUR_USERNAME/zsh-selinux-completions.git \
  ~/.oh-my-zsh/custom/completions
exec zsh
```

oh-my-zsh adds `~/.oh-my-zsh/custom/completions` to `fpath` automatically.

### Option C — system-wide

```zsh
sudo cp _* /usr/share/zsh/site-functions/
```

## Usage example

```
$ sudo semanage <Tab>
fcontext  -- manage file context mappings
port      -- manage network port type definitions
boolean   -- manage SELinux booleans
login     -- manage login-to-SELinux-user mappings
user      -- manage SELinux user records
module    -- manage SELinux policy modules
...

$ sudo semanage fcontext <Tab>
-a  --add     -- add a file context record
-d  --delete  -- delete a file context record
-l  --list    -- list file context records
-m  --modify  -- modify a file context record
...

$ sudo restorecon <Tab>
-F  --force      -- force reset of context even if already correct
-R  --recursive  -- change files and directories recursively
-n  --dry-run    -- do not change any file labels (report only)
-v  --verbose    -- show changes in file labels
...
```

## Notes

- `chcon` and `sesearch` complete **type names** from your live policy. On a large policy this may take a moment on the first Tab press; results are cached by zsh for the session.
- `semanage boolean` completes boolean names live from `semanage boolean -l`.
- `setsebool` and `getsebool` complete boolean names from `getsebool -a`.
- `ausearch` event type completions (`-m`) are a static curated list of the most common message types, not queried live.

## License

MIT
