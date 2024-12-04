# Linux Basics

## Kali Basics

Kali Linux is a Debian-based distribution built for penetration testing. It comes with hundreds of security tools pre-installed — Nmap, Metasploit, Wireshark, Aircrack-ng, Burp Suite, and a lot more.

### The desktop

The default desktop environment in recent Kali versions is XFCE — lightweight and fast. The layout is straightforward: taskbar at the top, applications menu on the left.

### Key directories

| Directory | What it holds |
|---|---|
| `/` | Root of the filesystem |
| `/home/kali` | My home directory |
| `/etc` | Configuration files |
| `/var/log` | Log files |
| `/usr/share` | Shared data for installed tools |
| `/tmp` | Temporary files, cleared on reboot |

### Package management

Kali is Debian-based so it uses `apt`.

```bash
sudo apt update          # refresh package lists
sudo apt upgrade         # install available updates
sudo apt install <tool>  # install a package
sudo apt remove <tool>   # remove a package
```

---

## The Terminal & Linux Commands

The terminal is where basically everything happens in Kali. Getting comfortable here is non-negotiable.

### Navigation

```bash
pwd               # print working directory — shows where I am
ls                # list files in current directory
ls -la            # list all files including hidden, with permissions
cd /path/to/dir   # change directory
cd ..             # go up one level
cd ~              # go to home directory
```

### File operations

```bash
touch file.txt          # create an empty file
mkdir myfolder          # create a directory
cp file.txt /tmp/       # copy a file
mv file.txt /tmp/       # move (or rename) a file
rm file.txt             # delete a file
rm -rf myfolder/        # delete a folder and everything inside it
cat file.txt            # print file contents to terminal
nano file.txt           # open file in nano text editor
```

> `rm -rf` has no undo. Be careful where I run it.

### Searching

```bash
locate filename          # find a file by name (uses a database, fast)
find / -name "file.txt"  # search live from root (slower but current)
grep "word" file.txt     # search inside a file for a string
grep -r "word" /path/    # recursive search across a directory
```

### Permissions

Linux permissions are shown as a 10-character string, e.g. `-rwxr-xr--`.

| Character | Meaning |
|---|---|
| `-` or `d` | File or directory |
| `rwx` | Read, write, execute for owner |
| `r-x` | Read, execute for group |
| `r--` | Read only for others |

```bash
chmod +x script.sh        # make a file executable
chmod 755 script.sh       # owner rwx, group rx, others rx
chown kali:kali file.txt  # change owner and group
```

### Networking commands

```bash
ifconfig                  # show network interfaces (install net-tools if missing)
ip a                      # modern alternative to ifconfig
ping google.com           # test connectivity
netstat -tulpn            # show open ports and listening services
ss -tulpn                 # modern alternative to netstat
```

### Useful shortcuts

```bash
Ctrl + C    # kill current process
Ctrl + Z    # suspend current process
Ctrl + L    # clear terminal
Tab         # autocomplete
!!          # repeat last command
sudo !!     # repeat last command with sudo
```

### Piping and redirection

```bash
command | grep "word"     # pipe output into grep
command > output.txt      # redirect output to a file (overwrites)
command >> output.txt     # append output to a file
command 2>/dev/null       # discard error messages
```

---


_@kayShahbaaz (kayn0x)_
