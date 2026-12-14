# Linux Terminal Commands

> The most-used Linux commands, from beginner to advanced.
> Loops: [bash-loops.md](bash-loops.md)
> Examples assume Ubuntu (e.g. an EC2 Ubuntu instance).

## Contents

- [Beginner](#beginner)
  - [Help](#help)
  - [Navigation](#navigation)
  - [Files & Folders](#files--folders)
  - [Viewing Files](#viewing-files)
  - [Shortcuts](#shortcuts)
- [Intermediate](#intermediate)
  - [Searching](#searching)
  - [Permissions](#permissions)
  - [Users & sudo](#users--sudo)
  - [Processes](#processes)
  - [Installing Packages](#installing-packages)
  - [Disk & Memory](#disk--memory)
  - [Archives](#archives)
  - [Environment Variables](#environment-variables)
  - [Redirection & Pipes](#redirection--pipes)
- [Advanced](#advanced)
  - [Services (systemd)](#services-systemd)
  - [Logs](#logs)
  - [Networking](#networking)
  - [SSH & Copying Files](#ssh--copying-files)
  - [Text Processing](#text-processing)
  - [Troubleshooting Checklist](#troubleshooting-checklist)

---

# Beginner

## Help

```bash
man ls        # manual page (q to quit)
ls --help     # short help
```

## Navigation

```bash
pwd           # where am I?
ls            # list files
ls -la        # list all files (including hidden) with details
cd folder     # go into a folder
cd ..         # go up one level
cd ~          # go to home folder
cd -          # go back to previous folder
```

## Files & Folders

```bash
touch file.txt          # create empty file
mkdir myfolder          # create folder
mkdir -p a/b/c          # create nested folders
cp file.txt copy.txt    # copy file
cp -r dir1 dir2         # copy folder
mv old.txt new.txt      # rename or move
rm file.txt             # delete file
rm -r myfolder          # delete folder
```

> There is no recycle bin. Deleted means gone. Be careful with `rm -rf`.

## Viewing Files

```bash
cat file.txt          # show whole file
less file.txt         # scroll through file (q to quit)
head file.txt         # first 10 lines
tail file.txt         # last 10 lines
tail -f app.log       # watch a file live (Ctrl+C to stop)
nano file.txt         # simple text editor (Ctrl+O save, Ctrl+X exit)
```

## Shortcuts

| Key | Action |
|-----|--------|
| `Tab` | autocomplete |
| `↑` / `↓` | previous / next command |
| `Ctrl+C` | stop the running command |
| `Ctrl+R` | search old commands |
| `Ctrl+L` | clear screen |
| `!!` | repeat last command (`sudo !!` = repeat with sudo) |

---

# Intermediate

## Searching

```bash
# Find files by name
find . -name "*.log"
find / -name nginx.conf 2>/dev/null    # whole system, hide errors

# Find text inside files
grep "error" app.log          # lines containing "error"
grep -i "error" app.log       # ignore case
grep -r "DB_HOST" .           # search all files in folder
grep -n "error" app.log       # show line numbers
grep -v "DEBUG" app.log       # lines NOT containing DEBUG
```

## Permissions

```
-rwxr-xr--
 │  │  │
 │  │  └── others: r--  = 4
 │  └───── group:  r-x  = 5
 └──────── owner:  rwx  = 7      (r=4, w=2, x=1)
```

| Number | Use for |
|--------|---------|
| `755` | scripts, folders |
| `644` | normal files |
| `600` / `400` | private keys, secrets |

```bash
chmod +x script.sh              # make a script runnable
chmod 644 file.txt              # set permissions
chmod 400 my-key.pem            # needed before using a key with SSH
chown ubuntu:ubuntu file.txt    # change owner:group
chown -R www-data:www-data /var/www/html   # whole folder
```

## Users & sudo

```bash
whoami                          # current user
sudo command                    # run as admin (root)
sudo usermod -aG docker $USER   # use docker without sudo (log out and back in)
```

## Processes

```bash
ps aux | grep node      # find a running process
top                     # live CPU/memory view (q to quit)
htop                    # nicer version (sudo apt install htop)
kill 1234               # stop process with PID 1234
kill -9 1234            # force stop (last resort)
pkill node              # stop by name
```

## Installing Packages

```bash
sudo apt update             # refresh package list (always do this first)
sudo apt upgrade -y         # update everything
sudo apt install nginx -y   # install
sudo apt remove nginx       # uninstall
```

> Amazon Linux / RHEL use `dnf` (older: `yum`) instead: `sudo dnf install nginx -y`.

## Disk & Memory

```bash
df -h               # disk space left
du -sh *            # size of each item in current folder
free -h             # RAM usage
uptime              # how long running + load
```

## Archives

```bash
tar -czvf backup.tar.gz folder/   # create
tar -xzvf backup.tar.gz           # extract
unzip file.zip                    # extract zip
```

## Environment Variables

```bash
echo $HOME                    # print a variable
export APP_ENV=production     # set (for this terminal session)
env                           # list all
echo 'export APP_ENV=production' >> ~/.bashrc   # keep it permanently
source ~/.bashrc              # reload
```

## Redirection & Pipes

```bash
cmd > file.txt        # save output (overwrite)
cmd >> file.txt       # save output (append)
cmd 2>/dev/null       # hide errors
cmd > out.txt 2>&1    # save output and errors together
cmd1 | cmd2           # send output of cmd1 into cmd2
cmd1 && cmd2          # run cmd2 only if cmd1 worked
```

Example: `ps aux | grep nginx`, `cat app.log | grep error | wc -l`

---

# Advanced

## Services (systemd)

```bash
sudo systemctl status nginx     # is it running?
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx     # reload config without downtime
sudo systemctl enable nginx     # start automatically on boot
```

## Logs

```bash
journalctl -u nginx             # logs of a service
journalctl -u nginx -f          # follow live
journalctl -u nginx --since "1 hour ago"
tail -f /var/log/nginx/error.log
```

## Networking

```bash
ip a                            # my IP addresses
ping -c 4 google.com            # is the host reachable?
curl http://localhost:3000      # make an HTTP request
curl -I https://example.com     # headers only
ss -tulpn                       # which ports are open and by which process
sudo lsof -i :80                # what is using port 80?
dig example.com                 # DNS lookup
```

> On EC2, if a port works locally but not from outside, check the **Security Group**.

## SSH & Copying Files

```bash
ssh -i my-key.pem ubuntu@1.2.3.4                    # connect to a server
ssh-keygen -t ed25519                               # create a key pair
scp -i my-key.pem file.txt ubuntu@1.2.3.4:/tmp/     # copy to server
scp -i my-key.pem ubuntu@1.2.3.4:/tmp/file.txt .    # copy from server
rsync -avz ./dist/ ubuntu@1.2.3.4:/var/www/html/    # sync a folder (only changes)
```

Save a shortcut in `~/.ssh/config`, then just run `ssh myserver`:

```
Host myserver
    HostName 1.2.3.4
    User ubuntu
    IdentityFile ~/.ssh/my-key.pem
```

## Text Processing

```bash
sort file.txt | uniq -c         # count duplicate lines
awk '{print $1}' access.log     # print first column
sed -i 's/old/new/g' file.txt   # find and replace in a file
wc -l file.txt                  # count lines
jq '.name' data.json            # read JSON (sudo apt install jq)
```

Example: top 10 IPs visiting your Nginx server:

```bash
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head
```

## Troubleshooting Checklist

Use this when the app is down on a server:

```bash
sudo systemctl status myapp     # 1. Is it running?
journalctl -u myapp -n 50       # 2. What do the logs say?
ss -tulpn | grep 3000           # 3. Is it listening on its port?
curl localhost:3000             # 4. Does it respond on the server?
df -h                           # 5. Is the disk full?
free -h                         # 6. Is memory full?
```

If step 4 works but the browser doesn't, check the firewall / Security Group / Nginx.
