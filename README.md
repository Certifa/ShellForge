# ShellForge

**Reverse shell one-liners, filled in with your own IP and port.**

ShellForge saves you from looking up the same line and swapping the address by
hand. It reads your VPN IP from `tun0`, checks the port and prints a payload
you can copy or pipe. It works offline.

## Install

You need Linux and Python 3.8 or newer. There are no dependencies.

```bash
pipx install git+https://github.com/Certifa/ShellForge.git
```

Or clone the repository and run `python3 shell.py` directly.

## Usage

Pick from a menu:

```
$ shellforge tun0 4444
  1  bash        Bash, /dev/tcp
  2  python      Python 3, with a pty
  3  mkfifo      Netcat, any version
  4  nc          Netcat with -e (traditional, ncat)
  5  php         PHP command line
  6  powershell  Windows PowerShell

Payload:
```

Or name the payload and skip the menu:

```bash
shellforge 10.10.14.5 4444 bash
shellforge tun0 4444 mkfifo > shell.sh
```

The first argument is an IP, a hostname or a network interface. `--tun0` from
version 1 still works. Only the payload goes to standard output, so pipes and
redirects stay clean. The listener command goes to standard error.

## Which one to pick

| Payload | Needs on the target | Good to know |
|---|---|---|
| `bash` | Bash | Uses `/dev/tcp`, which `sh` and `dash` don't have |
| `python` | Python 3 | Gives you a pty straight away |
| `mkfifo` | Any netcat | For the OpenBSD netcat, which has no `-e` |
| `nc` | Traditional netcat or ncat | Shortest, but often not available |
| `php` | PHP on the command line | Assumes the socket gets file descriptor 3 |
| `powershell` | Windows PowerShell | Plain and unobfuscated, so expect Defender to stop it |

## Tests

```bash
python3 -m unittest discover tests
```

The Linux payloads run for real against a listener on `127.0.0.1`. A payload is
skipped when its program isn't installed. The PowerShell payload has no
automatic test.

## Legal

For CTFs, labs and systems you have explicit permission to test. Released under
the [MIT License](LICENSE).
