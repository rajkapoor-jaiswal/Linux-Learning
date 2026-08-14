# Linux Commands Cheatsheet

A practical quick reference for Linux commands used in Cloud and DevOps.

---

## 1. File Listing

View files and directories and their details.

| Command | Description |
|---|---|
| `ls` | List directory contents |
| `ls -l` | List files with detailed information |
| `ls -a` | Show hidden files |
| `ls -la` | Show all files with details |
| `ls -lh` | Show human-readable file sizes |
| `ls -R` | List directories recursively |

---

## 2. Navigation

Move around the Linux filesystem.

| Command | Description |
|---|---|
| `pwd` | Show current working directory |
| `cd directory` | Change to a directory |
| `cd ..` | Move to the parent directory |
| `cd ~` | Go to the home directory |
| `cd -` | Go to the previous directory |
| `cd /` | Go to the root directory |

---

## 3. Create & Delete

Create and remove files and directories.

| Command | Description |
|---|---|
| `mkdir directory` | Create a directory |
| `mkdir -p a/b/c` | Create nested directories |
| `touch file.txt` | Create an empty file |
| `rm file.txt` | Remove a file |
| `rm -r directory` | Remove a directory recursively |
| `rm -rf directory` | Force remove a directory recursively |
| `rmdir directory` | Remove an empty directory |

---

## 4. Copy & Move

Copy, move, and rename files and directories.

| Command | Description |
|---|---|
| `cp file1 file2` | Copy a file |
| `cp -r source destination` | Copy a directory |
| `mv file destination` | Move a file |
| `mv oldname newname` | Rename a file |
| `ln -s target link` | Create a symbolic link |

---

## 5. File Viewing

Read and monitor file contents.

| Command | Description |
|---|---|
| `cat file.txt` | Display file contents |
| `less file.txt` | View file page by page |
| `more file.txt` | View file page by page |
| `head file.txt` | Show the beginning of a file |
| `tail file.txt` | Show the end of a file |
| `tail -f file.log` | Monitor a log file continuously |

---

## 6. File Search

Find files and directories.

| Command | Description |
|---|---|
| `find . -name "file.txt"` | Find a file by name |
| `find . -type f` | Find files |
| `find . -type d` | Find directories |
| `find / -name "file"` | Search from root |
| `locate filename` | Quickly search for a file |

---

## 7. Text Search

Search for text inside files.

| Command | Description |
|---|---|
| `grep "text" file` | Search for text |
| `grep -i "text" file` | Case-insensitive search |
| `grep -n "text" file` | Show matching line numbers |
| `grep -v "text" file` | Show lines that don't match |
| `grep -r "text" directory` | Search recursively |

---

## 8. File Information

Get information about files and commands.

| Command | Description |
|---|---|
| `file filename` | Show file type |
| `stat filename` | Show detailed file information |
| `which command` | Locate a command |
| `whereis command` | Locate binary, source and manual |
| `basename /path/file` | Extract filename from path |


---

## 9. Permissions

Manage file permissions and ownership.

| Command | Description |
|---|---|
| `chmod 755 file` | Set file permissions |
| `chmod +x file` | Add execute permission |
| `chmod -x file` | Remove execute permission |
| `chown user file` | Change file owner |
| `chown user:group file` | Change owner and group |
| `chgrp group file` | Change group ownership |
| `umask` | Show default permission mask |

---

## 10. User Information

Display information about users.

| Command | Description |
|---|---|
| `whoami` | Show current username |
| `id` | Show user ID and groups |
| `who` | Show logged-in users |
| `w` | Show users and their activities |
| `last` | Show login history |

---

## 11. User Management

Create and manage Linux users.

| Command | Description |
|---|---|
| `sudo useradd username` | Create a user |
| `sudo userdel username` | Delete a user |
| `sudo passwd username` | Set or change password |
| `sudo usermod` | Modify a user |
| `su username` | Switch user |
| `sudo command` | Run command with elevated privileges |

---

## 12. Group Management

Manage Linux groups.

| Command | Description |
|---|---|
| `sudo groupadd group` | Create a group |
| `sudo groupdel group` | Delete a group |
| `groups username` | Show user's groups |
| `sudo usermod -aG group user` | Add user to a group |

---

## 13. Process Management

Monitor running processes.

| Command | Description |
|---|---|
| `ps` | Show current processes |
| `ps aux` | Show all running processes |
| `top` | Interactive process monitor |
| `htop` | Interactive process viewer |
| `pgrep name` | Find process by name |
| `pidof name` | Find process ID |
| `pstree` | Display process tree |

---

## 14. Process Control

Manage and terminate processes.

| Command | Description |
|---|---|
| `kill PID` | Terminate a process |
| `kill -9 PID` | Force terminate a process |
| `pkill name` | Kill processes by name |
| `killall name` | Kill all processes with a name |
| `timeout command` | Run command with a time limit |

---

## 15. Background Jobs

Run and manage background processes.

| Command | Description |
|---|---|
| `command &` | Run command in background |
| `jobs` | List active jobs |
| `bg` | Resume job in background |
| `fg` | Bring job to foreground |
| `nohup command &` | Keep command running after logout |

---

## 16. Disk Usage

Check disk space and memory usage.

| Command | Description |
|---|---|
| `df -h` | Show available disk space |
| `du -h` | Show directory sizes |
| `du -sh directory` | Show total directory size |
| `free -h` | Show memory usage |
| `lsblk` | List block devices |

---

## 17. Networking

Configure and test network connections.

| Command | Description |
|---|---|
| `ip a` | Show IP addresses |
| `ip link` | Show network interfaces |
| `ping google.com` | Test network connectivity |
| `curl URL` | Transfer/request data |
| `wget URL` | Download files |
| `dig domain.com` | Perform DNS lookup |
| `hostname -I` | Show system IP address |

---

## 18. SSH

Connect to and manage remote servers.

| Command | Description |
|---|---|
| `ssh user@host` | Connect to remote server |
| `ssh -p 22 user@host` | Connect using a specific port |
| `ssh-keygen` | Generate SSH key pair |
| `ssh-copy-id user@host` | Copy public key to server |
| `scp file user@host:/path` | Copy file to remote server |
| `sftp user@host` | Secure file transfer |

---

## 19. Network Tools

Diagnose network connections and ports.

| Command | Description |
|---|---|
| `ss -tulpn` | Show listening ports |
| `netstat -tulpn` | Show network connections |
| `lsof -i :80` | Find process using port 80 |
| `nc` | Network connection utility |
| `tcpdump` | Capture network packets |

---

## 20. Archives

Create and extract compressed files.

| Command | Description |
|---|---|
| `tar -cvf archive.tar directory` | Create tar archive |
| `tar -xvf archive.tar` | Extract tar archive |
| `tar -czvf archive.tar.gz directory` | Create tar.gz archive |
| `tar -xzvf archive.tar.gz` | Extract tar.gz archive |
| `gzip file` | Compress a file |
| `gunzip file.gz` | Decompress a gzip file |
| `zip -r archive.zip directory` | Create ZIP archive |
| `unzip archive.zip` | Extract ZIP archive |

---

## 21. Text Processing

Process and manipulate text data.

| Command | Description |
|---|---|
| `sort file` | Sort lines |
| `uniq file` | Remove duplicate lines |
| `wc file` | Count lines, words and characters |
| `cut` | Extract sections from lines |
| `tr` | Translate or replace characters |
| `paste` | Merge lines from files |

---

## 22. sed & awk

Process and manipulate structured text.

| Command | Description |
|---|---|
| `sed 's/old/new/g' file` | Find and replace text |
| `sed -i 's/old/new/g' file` | Replace text directly |
| `awk '{print $1}' file` | Print first field |
| `awk '{print $2}' file` | Print second field |
| `awk -F: '{print $1}' file` | Use a custom delimiter |

---

## 23. Pipes & Redirection

Connect commands and redirect output.

| Command | Description |
|---|---|
| `command > file` | Redirect output to a file |
| `command >> file` | Append output to a file |
| `command 2>&1` | Redirect errors to standard output |
| `command1 \| command2` | Send output to another command |
| `command \| tee file` | Display and save output |
| `diff file1 file2` | Compare two files |

---

## 24. System Information

Display Linux system information.

| Command | Description |
|---|---|
| `uname -a` | Show system information |
| `hostname` | Show hostname |
| `hostnamectl` | Show/manage hostname |
| `uptime` | Show system uptime |
| `date` | Show current date and time |
| `dmesg` | Show kernel messages |
| `history` | Show command history |

---

## 25. Services with systemctl

Manage Linux services.

| Command | Description |
|---|---|
| `systemctl status service` | Check service status |
| `systemctl start service` | Start a service |
| `systemctl stop service` | Stop a service |
| `systemctl restart service` | Restart a service |
| `systemctl enable service` | Enable service at boot |
| `systemctl disable service` | Disable service at boot |
| `systemctl is-active service` | Check if service is active |

---
## 26. Package Management

Install and manage software packages.

### Ubuntu / Debian

| Command | Description |
|---|---|
| `sudo apt update` | Update package information |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install package` | Install a package |
| `sudo apt remove package` | Remove a package |
| `apt search package` | Search for a package |

### RHEL / CentOS / Amazon Linux

| Command | Description |
|---|---|
| `sudo yum install package` | Install a package |
| `sudo yum update` | Update packages |
| `sudo dnf install package` | Install using DNF |
| `sudo dnf update` | Update packages |

---

## 27. Environment Variables

Work with environment variables.

| Command | Description |
|---|---|
| `env` | Display environment variables |
| `printenv` | Display environment variables |
| `echo $PATH` | Display PATH |
| `export NAME=value` | Set environment variable |
| `unset NAME` | Remove environment variable |

---

## 28. Bash Built-ins

Common shell built-in commands.

| Command | Description |
|---|---|
| `echo` | Print text |
| `printf` | Format and print text |
| `read` | Read user input |
| `source file.sh` | Execute script in current shell |
| `export` | Set environment variable |
| `exit` | Exit the shell |
| `wait` | Wait for a process |

---

## 29. File Operations

Additional file management commands.

| Command | Description |
|---|---|
| `nano file.txt` | Open file in Nano editor |
| `unlink file` | Remove a link |
| `ln -s target link` | Create symbolic link |
| `basename /path/file` | Get filename from path |
| `dirname /path/file` | Get directory from path |