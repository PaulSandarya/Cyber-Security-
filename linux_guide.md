# Linux Guide: Line by Line

A beginner-to-intermediate guide. Each command is shown on its own line with a short explanation.

---

## 1. What is Linux?

- Linux is an open-source operating system kernel created by Linus Torvalds in 1991.
- A **distribution (distro)** bundles the kernel with software, e.g. Ubuntu, Debian, Fedora, Arch, CentOS.
- The **shell** is the program that reads your commands (most common: `bash`).
- The **terminal** is the window where you type commands.

---

## 2. Filesystem Layout

| Path | Purpose |
|------|---------|
| `/` | Root of the entire filesystem |
| `/home` | Users' personal files |
| `/root` | Home directory of the root user |
| `/etc` | System configuration files |
| `/var` | Variable data (logs, caches) |
| `/tmp` | Temporary files |
| `/usr` | User programs and libraries |
| `/bin`, `/sbin` | Essential system commands |
| `/dev` | Device files |
| `/proc` | Virtual files about running processes |
| `/opt` | Optional third-party software |
| `/mnt`, `/media` | Mount points for drives |

---

## 3. Navigation Commands

```bash
pwd              # Print the current working directory
ls               # List files in the current directory
ls -l            # Long listing (permissions, owner, size, date)
ls -a            # Show hidden files (names starting with .)
ls -lh           # Long listing with human-readable sizes
cd /path/to/dir  # Change to the given directory
cd ..            # Go up one directory
cd ~             # Go to your home directory
cd -             # Go back to the previous directory
clear            # Clear the terminal screen
```

---

## 4. Files and Directories

```bash
mkdir mydir          # Create a directory
mkdir -p a/b/c       # Create nested directories at once
touch file.txt       # Create an empty file (or update its timestamp)
cp file.txt copy.txt # Copy a file
cp -r dir1 dir2      # Copy a directory recursively
mv old.txt new.txt   # Rename a file
mv file.txt /tmp/    # Move a file to another location
rm file.txt          # Delete a file
rm -r mydir          # Delete a directory and its contents
rm -rf mydir         # Force delete without prompts (use with care!)
rmdir emptydir       # Delete an empty directory
ln -s target link    # Create a symbolic link
```

> **Warning:** There is no recycle bin in the terminal. `rm` is permanent.

---

## 5. Viewing File Contents

```bash
cat file.txt         # Print the whole file
less file.txt        # View file page by page (q to quit)
head file.txt        # Show the first 10 lines
head -n 5 file.txt   # Show the first 5 lines
tail file.txt        # Show the last 10 lines
tail -f log.txt      # Follow a file as it grows (great for logs)
wc -l file.txt       # Count lines in a file
file file.txt        # Detect the file type
```

---

## 6. Searching

```bash
find / -name "file.txt"        # Find files by name starting at /
find . -type d -name "src"     # Find directories named src here
find . -mtime -7               # Files modified in the last 7 days
grep "word" file.txt           # Search for text in a file
grep -i "word" file.txt        # Case-insensitive search
grep -r "word" .               # Search recursively in a directory
grep -n "word" file.txt        # Show line numbers of matches
grep -v "word" file.txt        # Show lines that do NOT match
which python3                  # Show the path of a command
locate file.txt                # Fast search using an index database
```

---

## 7. Text Editors

```bash
nano file.txt   # Beginner-friendly editor
vim file.txt    # Powerful modal editor
```

**nano keys**
- `Ctrl + O` saves the file.
- `Ctrl + X` exits.
- `Ctrl + W` searches.

**vim basics**
- `i` enters insert mode.
- `Esc` returns to normal mode.
- `:w` saves.
- `:q` quits.
- `:wq` saves and quits.
- `:q!` quits without saving.
- `dd` deletes a line.
- `yy` copies a line, `p` pastes it.
- `/word` searches for text.

---

## 8. Users and Permissions

### Reading permissions

Example output of `ls -l`:

```
-rwxr-xr-- 1 alice dev 1024 Jan 1 10:00 script.sh
```

- First character: type (`-` file, `d` directory, `l` link).
- Next three (`rwx`): owner permissions.
- Next three (`r-x`): group permissions.
- Last three (`r--`): everyone else.
- `r` = read (4), `w` = write (2), `x` = execute (1).

### Commands

```bash
chmod 755 script.sh     # Owner rwx, group r-x, others r-x
chmod +x script.sh      # Make a file executable
chmod u+w file.txt      # Add write permission for the owner
chown alice file.txt    # Change the file owner
chown alice:dev file    # Change owner and group
whoami                  # Show your username
id                      # Show your user ID and groups
sudo command            # Run a command as administrator
su - username           # Switch to another user
useradd bob             # Create a user
passwd bob              # Set or change a password
usermod -aG sudo bob    # Add a user to the sudo group
userdel bob             # Delete a user
groups bob              # Show a user's groups
```

---

## 9. Package Management

### Debian / Ubuntu (apt)

```bash
sudo apt update              # Refresh the package list
sudo apt upgrade             # Upgrade installed packages
sudo apt install nginx       # Install a package
sudo apt remove nginx        # Remove a package
sudo apt autoremove          # Remove unused dependencies
apt search keyword           # Search for packages
```

### Fedora / RHEL / CentOS (dnf)

```bash
sudo dnf install nginx       # Install a package
sudo dnf remove nginx        # Remove a package
sudo dnf update              # Update all packages
```

### Arch (pacman)

```bash
sudo pacman -Syu             # Sync and upgrade the whole system
sudo pacman -S nginx         # Install a package
sudo pacman -R nginx         # Remove a package
```

---

## 10. Processes

```bash
ps aux              # List all running processes
top                 # Live view of processes (q to quit)
htop                # Friendlier version of top (may need install)
kill 1234           # Politely stop process with PID 1234
kill -9 1234        # Force kill process 1234
killall firefox     # Kill all processes by name
pkill -f pattern    # Kill processes matching a pattern
command &           # Run a command in the background
jobs                # List background jobs in this shell
fg %1               # Bring job 1 to the foreground
bg %1               # Resume job 1 in the background
nohup command &     # Keep running after you log out
```

Keyboard shortcuts:
- `Ctrl + C` stops the running program.
- `Ctrl + Z` suspends the running program.
- `Ctrl + D` sends end-of-input (exits a shell).

---

## 11. Redirection and Pipes

```bash
echo "hello" > file.txt        # Write output to a file (overwrites)
echo "more" >> file.txt        # Append output to a file
command 2> errors.txt          # Redirect error messages to a file
command > out.txt 2>&1         # Send both output and errors to a file
command < input.txt            # Use a file as input
ls | grep ".txt"               # Pipe: send output of ls into grep
cat file.txt | sort | uniq     # Chain several commands together
ls | wc -l                     # Count files in a directory
command | tee out.txt          # Show output and save it to a file
```

---

## 12. Text Processing

```bash
sort file.txt               # Sort lines alphabetically
sort -n file.txt            # Sort numerically
uniq file.txt               # Remove adjacent duplicate lines
cut -d',' -f1 data.csv      # Extract the first comma-separated column
awk '{print $1}' file.txt   # Print the first word of each line
sed 's/old/new/g' file.txt  # Replace text (prints the result)
sed -i 's/old/new/g' file   # Replace text in place
tr 'a-z' 'A-Z' < file.txt   # Convert lowercase to uppercase
diff file1 file2            # Compare two files
```

---

## 13. Disk and Memory

```bash
df -h               # Disk space used per filesystem
du -sh folder       # Size of a folder
du -h --max-depth=1 # Size of each subfolder
free -h             # Memory usage
lsblk               # List block devices (disks, partitions)
mount /dev/sdb1 /mnt  # Mount a partition
umount /mnt         # Unmount it
uptime              # How long the system has been running
uname -a            # Kernel and system information
lscpu               # CPU information
```

---

## 14. Networking

```bash
ip a                     # Show IP addresses and interfaces
ping google.com         # Test connectivity (Ctrl + C to stop)
curl https://example.com # Fetch a URL and print it
curl -O URL              # Download a file keeping its name
wget URL                 # Download a file
ss -tuln                 # Show listening ports
nslookup example.com     # DNS lookup
traceroute example.com   # Show the network path to a host
ssh user@host            # Connect to a remote machine
scp file user@host:/path # Copy a file to a remote machine
rsync -av src/ dest/     # Efficiently sync directories
```

---

## 15. Archives and Compression

```bash
tar -cvf archive.tar dir/      # Create a tar archive
tar -czvf archive.tar.gz dir/  # Create a gzip-compressed archive
tar -xvf archive.tar           # Extract a tar archive
tar -xzvf archive.tar.gz       # Extract a .tar.gz archive
zip -r archive.zip dir/        # Create a zip file
unzip archive.zip              # Extract a zip file
gzip file.txt                  # Compress a file
gunzip file.txt.gz             # Decompress it
```

---

## 16. Environment and Variables

```bash
echo $HOME                 # Print a variable
NAME="Alice"               # Set a shell variable (no spaces around =)
export NAME="Alice"        # Make it available to child processes
env                        # List all environment variables
echo $PATH                 # Show where the shell looks for commands
export PATH=$PATH:/my/bin  # Add a folder to PATH
alias ll='ls -lah'         # Create a shortcut command
source ~/.bashrc           # Reload your shell configuration
history                    # Show command history
!!                         # Repeat the last command
```

Make changes permanent by adding them to `~/.bashrc` or `~/.zshrc`.

---

## 17. Shell Scripting Basics

Create a file `hello.sh`:

```bash
#!/bin/bash
# The line above tells the system to run this with bash

name="World"                 # Define a variable
echo "Hello, $name!"         # Print using the variable

# Conditional
if [ -f "file.txt" ]; then   # Check if file.txt exists
    echo "File exists"
else
    echo "File not found"
fi

# Loop
for i in 1 2 3; do           # Repeat for each value
    echo "Number $i"
done

# Function
greet() {
    echo "Hi, $1"            # $1 is the first argument
}
greet "Alice"                # Call the function
```

Run it:

```bash
chmod +x hello.sh   # Make it executable
./hello.sh          # Run it
```

Special variables:
- `$0` is the script name.
- `$1`, `$2`... are arguments.
- `$#` is the number of arguments.
- `$?` is the exit status of the last command (0 means success).

---

## 18. Services (systemd)

```bash
systemctl status nginx      # Check a service's status
sudo systemctl start nginx  # Start a service
sudo systemctl stop nginx   # Stop a service
sudo systemctl restart nginx # Restart a service
sudo systemctl enable nginx # Start automatically at boot
sudo systemctl disable nginx # Do not start at boot
journalctl -u nginx         # View logs of a service
journalctl -f               # Follow system logs live
```

---

## 19. Scheduling Tasks (cron)

```bash
crontab -e    # Edit your scheduled jobs
crontab -l    # List your scheduled jobs
```

Format:

```
* * * * *  command
| | | | |
| | | | +-- day of week (0-7)
| | | +---- month (1-12)
| | +------ day of month (1-31)
| +-------- hour (0-23)
+---------- minute (0-59)
```

Example: run a backup every day at 2:30 AM.

```
30 2 * * * /home/alice/backup.sh
```

---

## 20. Getting Help

```bash
man ls          # Full manual for a command (q to quit)
ls --help       # Short usage summary
info ls         # Alternative documentation
whatis ls       # One-line description
apropos copy    # Find commands related to a keyword
```

---

## 21. Practice Tasks

1. Create a folder called `practice` and move into it.
2. Create three files: `a.txt`, `b.txt`, `c.txt`.
3. Write some text into `a.txt` using `echo`.
4. Copy `a.txt` to `d.txt` and rename `b.txt` to `bb.txt`.
5. Search for a word inside all files using `grep -r`.
6. Make a script that prints today's date (`date`) and make it executable.
7. Compress the folder into `practice.tar.gz`.
8. Check disk usage and memory with `df -h` and `free -h`.

---

## 22. Quick Cheat Sheet

| Task | Command |
|------|---------|
| Where am I? | `pwd` |
| List files | `ls -la` |
| Copy | `cp src dest` |
| Move/rename | `mv src dest` |
| Delete | `rm file` |
| Search text | `grep -r "text" .` |
| Find file | `find . -name "x"` |
| Permissions | `chmod 755 file` |
| Install (Ubuntu) | `sudo apt install pkg` |
| Running processes | `ps aux` |
| Disk space | `df -h` |
| Remote login | `ssh user@host` |

---

## 23. Next Steps

- Practice daily in a terminal or a virtual machine (VirtualBox, WSL on Windows).
- Learn `git` for version control.
- Explore Docker and containers.
- Study networking and security (firewalls with `ufw` or `iptables`).
- Try certifications such as LPIC-1, CompTIA Linux+, or RHCSA.
