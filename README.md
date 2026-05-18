# The Complete Linux Filesystem Guide

**Topic:** Linux / Filesystem  
**Report type:** GitHub README-style technical report  
**Main idea:** Explaining the most important Linux filesystem directories, their purpose, examples, and safe usage.

---

## 1. Introduction

Linux is an operating system that organizes all files and system components inside one main directory called the **root directory**, written as `/`. Unlike Windows, which often separates drives as `C:`, `D:`, and so on, Linux places everything under one unified filesystem tree.

Understanding the Linux filesystem is important for system administration, cybersecurity, programming, cloud computing, and troubleshooting. Every directory has a specific role. Some directories store user files, some store configuration files, some contain programs, and others represent hardware devices or live system information.

This report explains the most important Linux filesystem directories using a simple technical style, with examples of terminal commands and a clear overview for each directory.

---

## 2. Report Objectives

The objectives of this report are:

- To explain the structure of the Linux filesystem.
- To identify the purpose of important Linux directories.
- To show examples of commands used to explore each directory.
- To explain why each directory matters in real system administration.
- To support GitHub documentation using a clean README-style format.

---

## 3. What Is the Linux Filesystem?

The Linux filesystem is a hierarchical structure used to organize files, programs, configuration, users, devices, logs, and system information. The top of the structure is the root directory `/`.

Everything in Linux is treated as a file or file-like object. This includes text files, directories, devices, processes, and system information. This design makes Linux flexible and powerful because users and administrators can interact with the system using standard commands.

Example command to list root directories:

```bash
ls /
```

Example output:

```bash
bin boot dev etc home lib mnt opt proc root sys tmp usr var
```

---

## 4. Main Linux Filesystem Directories

This report covers the following important directories:

| No. | Directory | Main Purpose |
|---:|---|---|
| 1 | `/etc` | System configuration files |
| 2 | `/var` | Variable and changing data |
| 3 | `/home` | User home directories |
| 4 | `/tmp` | Temporary files |
| 5 | `/proc` | Process and kernel information |
| 6 | `/sys` | Hardware and kernel device information |
| 7 | `/usr` | User programs and shared resources |
| 8 | `/root` | Root user home directory |
| 9 | `/opt` | Optional third-party software |
| 10 | `/dev` | Device files |
| 11 | `/boot` | Boot loader and kernel files |
| 12 | `/bin` | Essential user commands |
| 13 | `/lib` | Essential shared libraries |
| 14 | `/mnt` | Temporary mount point |

---

# 01 / 14 — `/etc`

## System Configuration Files

The `/etc` directory contains system-wide configuration files. These files control how the operating system and installed services behave.

### Example Commands

```bash
ls /etc
cat /etc/passwd | head -1
```

### Important Files

| File | Purpose |
|---|---|
| `/etc/passwd` | Stores user account information such as username, UID, GID, home directory, and shell. |
| `/etc/shadow` | Stores hashed user passwords and password aging information. It is readable only by privileged users. |
| `/etc/sudoers` | Defines which users can run commands with administrative privileges. |
| `/etc/crontab` | Stores system-wide scheduled tasks. |
| `/etc/hosts` | Maps hostnames to IP addresses locally. |
| `/etc/ssh/` | Stores SSH server and client configuration files. |

### Overview

`/etc` is one of the most important directories in Linux. It is used to configure users, networking, services, security rules, and system behavior. Editing files in this directory can affect the whole system, so changes should be made carefully.

### Safety Note

Before editing important configuration files, it is recommended to create a backup:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup
```

---

# 02 / 14 — `/var`

## Variable and Ever-Changing Data

The `/var` directory stores files that change while the system is running. This includes logs, cache, mail queues, databases, and spool files.

### Example Commands

```bash
ls /var
ls /var/log
tail -n 20 /var/log/syslog
```

### Important Subdirectories

| Directory | Purpose |
|---|---|
| `/var/log/` | Stores system and application log files. |
| `/var/cache/` | Stores cached application data. |
| `/var/spool/` | Stores queued jobs such as printing and mail. |
| `/var/mail/` | Stores local mailboxes on some Linux systems. |
| `/var/www/` | Common location for web server files. |

### Overview

`/var` is very important for monitoring and troubleshooting. Logs inside `/var/log` help administrators understand system errors, login attempts, service failures, and security events.

### Example Use

To check authentication logs on many Debian-based systems:

```bash
sudo tail -n 20 /var/log/auth.log
```

---

# 03 / 14 — `/home`

## User Home Directories

The `/home` directory contains personal directories for regular users. Each user normally has a separate folder inside `/home`.

### Example Commands

```bash
ls /home
ls -la /home/username
```

### Important Files and Folders

| File or Folder | Purpose |
|---|---|
| `.bashrc` | User shell configuration file. |
| `.ssh/` | Stores SSH keys and SSH configuration for the user. |
| `.config/` | Stores user application settings. |
| `Documents/` | Stores personal user documents. |
| `Downloads/` | Stores downloaded files. |

### Overview

`/home` keeps user data separated from system data. This makes Linux easier to manage in multi-user environments. Every user can have private files, personal settings, SSH keys, and application configurations.

### Security Note

The `.ssh` folder should have restricted permissions because it may contain private keys:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
```

---

# 04 / 14 — `/tmp`

## Temporary Files

The `/tmp` directory stores temporary files created by the system and applications. These files are usually not needed permanently.

### Example Commands

```bash
ls /tmp
mktemp
```

### Common Uses

| Use | Explanation |
|---|---|
| Temporary downloads | Applications may store short-term downloads here. |
| Installer files | Software installers may unpack files into `/tmp`. |
| Session files | Some applications create temporary session files. |
| Script output | Scripts may write temporary data here. |

### Overview

`/tmp` is useful because it allows programs to create temporary files without filling user folders. However, files in `/tmp` may be deleted after reboot or by cleanup services.

### Safety Note

Do not store important files permanently in `/tmp`.

---

# 05 / 14 — `/proc`

## Process and Kernel Information

The `/proc` directory is a virtual filesystem. It does not store normal files on disk. Instead, it provides live information about running processes and the Linux kernel.

### Example Commands

```bash
ls /proc
cat /proc/cpuinfo
cat /proc/meminfo
```

### Important Files

| File or Folder | Purpose |
|---|---|
| `/proc/cpuinfo` | Shows CPU information. |
| `/proc/meminfo` | Shows memory information. |
| `/proc/uptime` | Shows how long the system has been running. |
| `/proc/[PID]/` | Shows information about a specific running process. |
| `/proc/version` | Shows kernel version information. |

### Overview

`/proc` is important for monitoring and diagnostics. Administrators can use it to view hardware details, memory usage, process information, and kernel settings.

### Example Use

To check system memory:

```bash
cat /proc/meminfo | head
```

---

# 06 / 14 — `/sys`

## System and Hardware Information

The `/sys` directory is another virtual filesystem. It exposes information about devices, drivers, kernel modules, and hardware relationships.

### Example Commands

```bash
ls /sys
ls /sys/class
```

### Important Subdirectories

| Directory | Purpose |
|---|---|
| `/sys/class/` | Groups devices by class such as network, block, and power. |
| `/sys/block/` | Shows block devices such as disks. |
| `/sys/bus/` | Shows devices organized by bus type. |
| `/sys/devices/` | Shows the device tree. |

### Overview

`/sys` helps Linux manage hardware. It is often used by system tools to detect devices, configure hardware behavior, and monitor device status.

### Safety Note

Some files under `/sys` can change hardware or kernel behavior. They should not be edited unless the user understands the effect.

---

# 07 / 14 — `/usr`

## User Programs and Shared Resources

The `/usr` directory contains many installed programs, libraries, documentation, and shared resources. It is one of the largest directories on most Linux systems.

### Example Commands

```bash
ls /usr
ls /usr/bin | head
```

### Important Subdirectories

| Directory | Purpose |
|---|---|
| `/usr/bin/` | Contains many user commands and programs. |
| `/usr/sbin/` | Contains system administration commands. |
| `/usr/lib/` | Contains libraries used by programs. |
| `/usr/share/` | Contains shared data such as icons, documentation, and man pages. |
| `/usr/local/` | Used for locally installed software. |

### Overview

`/usr` stores software and resources used by users and applications. Many commands that users run from the terminal are located in `/usr/bin`.

### Example Use

To find where a command is located:

```bash
which python3
```

Possible output:

```bash
/usr/bin/python3
```

---

# 08 / 14 — `/root`

## Root User Home Directory

The `/root` directory is the home directory of the root user. The root user is the main administrator account in Linux.

### Example Commands

```bash
sudo ls /root
sudo -i
```

### Overview

`/root` is separate from `/home` because the root account is special. It stores root-specific files, configurations, and command history.

### Security Note

Access to `/root` is restricted. Regular users cannot open it without administrative privileges. This protects sensitive administrator data.

---

# 09 / 14 — `/opt`

## Optional Third-Party Software

The `/opt` directory is used for optional software packages, especially third-party applications that are not installed through the default system package structure.

### Example Commands

```bash
ls /opt
```

### Common Uses

| Use | Explanation |
|---|---|
| Third-party tools | Applications from external vendors may be installed here. |
| Manual installations | Software manually downloaded and installed may use `/opt`. |
| Large application suites | Some software packages keep all their files inside one folder under `/opt`. |

### Overview

`/opt` helps keep third-party software organized. Instead of mixing external application files with core system files, Linux can store them separately in `/opt`.

### Example

A manually installed application may be stored as:

```bash
/opt/my-application/
```

---

# 10 / 14 — `/dev`

## Device Files

The `/dev` directory contains device files. In Linux, hardware devices are represented as files so programs can interact with them.

### Example Commands

```bash
ls /dev
lsblk
```

### Important Device Files

| Device File | Purpose |
|---|---|
| `/dev/sda` | Represents a storage disk on many systems. |
| `/dev/null` | Discards all data written to it. |
| `/dev/zero` | Produces zero bytes. |
| `/dev/random` | Provides random data. |
| `/dev/tty` | Represents terminal devices. |

### Overview

`/dev` is important because it connects software to hardware. Disks, USB devices, terminals, and other hardware components appear as files inside this directory.

### Example Use

To list storage devices:

```bash
lsblk
```

---

# 11 / 14 — `/boot`

## Boot Loader and Kernel Files

The `/boot` directory contains files required to start the Linux system. This includes kernel images, initial RAM disk files, and boot loader configuration.

### Example Commands

```bash
ls /boot
```

### Important Files

| File | Purpose |
|---|---|
| `vmlinuz` | Linux kernel image. |
| `initrd` or `initramfs` | Initial RAM filesystem used during boot. |
| `grub/` | GRUB boot loader files. |

### Overview

`/boot` is essential for system startup. If important files inside `/boot` are deleted or damaged, the system may fail to boot.

### Safety Note

Do not delete files from `/boot` unless you are performing a controlled kernel cleanup or system maintenance.

---

# 12 / 14 — `/bin`

## Essential User Commands

The `/bin` directory contains essential commands needed for basic system operation. These commands are available even in minimal or recovery environments.

### Example Commands

```bash
ls /bin
```

### Common Commands

| Command | Purpose |
|---|---|
| `ls` | Lists files and directories. |
| `cp` | Copies files. |
| `mv` | Moves or renames files. |
| `rm` | Removes files. |
| `cat` | Displays file content. |
| `bash` | Opens the Bash shell. |

### Overview

`/bin` contains basic tools needed by all users. Without these commands, it would be difficult to navigate, copy, remove, or view files from the terminal.

---

# 13 / 14 — `/lib`

## Essential Shared Libraries

The `/lib` directory contains shared libraries required by essential commands and system programs. Libraries provide reusable code that programs need to run.

### Example Commands

```bash
ls /lib
```

### Common Uses

| Use | Explanation |
|---|---|
| Shared libraries | Code used by many programs. |
| Kernel modules | Drivers and modules used by the Linux kernel. |
| Essential runtime files | Files required for basic system commands to work. |

### Overview

`/lib` supports critical system programs. If required libraries are missing or damaged, commands may fail to run.

### Example Use

To show libraries used by a command:

```bash
ldd /bin/ls
```

---

# 14 / 14 — `/mnt`

## Temporary Mount Point

The `/mnt` directory is commonly used as a temporary mount location for external filesystems, network shares, or storage devices.

### Example Commands

```bash
ls /mnt
sudo mount /dev/sdb1 /mnt
```

### Common Uses

| Use | Explanation |
|---|---|
| Mounting USB drives | A USB storage device can be mounted temporarily. |
| Mounting disks | Extra disks or partitions can be mounted here. |
| Mounting network storage | Network shares can be attached to the filesystem. |

### Overview

`/mnt` is useful when an administrator wants to attach another filesystem temporarily. Permanent mounts are usually configured in `/etc/fstab`.

### Safety Note

Before removing a mounted device, it should be unmounted safely:

```bash
sudo umount /mnt
```

---

## 5. Useful Linux Filesystem Commands

| Command | Purpose |
|---|---|
| `pwd` | Shows the current directory. |
| `ls` | Lists files and folders. |
| `cd` | Changes directory. |
| `mkdir` | Creates a new directory. |
| `touch` | Creates an empty file. |
| `cp` | Copies files or directories. |
| `mv` | Moves or renames files. |
| `rm` | Removes files or directories. |
| `cat` | Displays file contents. |
| `less` | Opens a file for reading page by page. |
| `find` | Searches for files and directories. |
| `du` | Shows disk usage. |
| `df` | Shows filesystem disk space. |
| `mount` | Mounts filesystems. |
| `chmod` | Changes file permissions. |
| `chown` | Changes file ownership. |

---

## 6. Example Terminal Session

The following example shows how a user can explore the Linux filesystem from the terminal:

```bash
pwd
ls /
cd /etc
ls
cat /etc/os-release
cd /var/log
ls
cd /home
ls
```

This session begins from the current directory, lists the root filesystem, checks system configuration files, views operating system information, then moves to log files and user directories.

---

## 7. Linux Filesystem Permissions

Linux uses permissions to control access to files and directories. Every file has an owner, a group, and permission rules.

Example command:

```bash
ls -l
```

Example output:

```bash
-rw-r--r-- 1 user user 1200 May 18 report.txt
```

### Permission Meaning

| Symbol | Meaning |
|---|---|
| `r` | Read permission |
| `w` | Write permission |
| `x` | Execute permission |
| `-` | Permission not granted |

### Example

To make a script executable:

```bash
chmod +x script.sh
```

Permissions are important because they protect system files, user data, passwords, SSH keys, and application configurations.

---

## 8. Why the Linux Filesystem Matters

Understanding the Linux filesystem helps users and administrators:

- Find configuration files quickly.
- Troubleshoot system errors using logs.
- Manage users and permissions.
- Understand where programs are installed.
- Work safely with system files.
- Investigate security incidents.
- Manage storage devices and mounted filesystems.
- Use Linux servers more confidently.

For example, if a web server is not working, an administrator may check configuration files in `/etc`, logs in `/var/log`, web files in `/var/www`, and running process information in `/proc`.

---

## 9. Practical GitHub Project Idea

This report can be uploaded to GitHub as a technical documentation project. The repository can include:

```bash
linux-filesystem-guide/
├── README.md
├── images/
│   ├── cover.png
│   ├── etc.png
│   ├── var.png
│   └── home.png
└── examples/
    └── filesystem-commands.sh
```

### Suggested Repository Name

```text
linux-filesystem-guide
```

### Suggested Repository Description

```text
A simple GitHub report explaining the main Linux filesystem directories with terminal examples.
```

---

## 10. Conclusion

The Linux filesystem is the foundation of how Linux organizes and manages files, programs, users, devices, logs, and system information. The root directory `/` contains many important directories, each with a clear purpose.

Directories such as `/etc`, `/var`, and `/home` are used often in real administration tasks. Other directories such as `/proc`, `/sys`, and `/dev` provide access to live system, kernel, process, and hardware information. Understanding these directories makes it easier to use Linux, troubleshoot problems, manage servers, and work in cybersecurity or cloud computing environments.

This report provides a complete beginner-friendly guide to the most important Linux filesystem paths and supports practical GitHub documentation using clear examples and commands.

---

## 11. References

| Source | Use in Report |
|---|---|
| Linux manual pages | Used for understanding common Linux commands and filesystem behavior. |
| Filesystem Hierarchy Standard | Used for general Linux directory structure and directory purposes. |
| Ubuntu and Debian documentation | Used for examples of common Linux system directories and configuration locations. |
| Red Hat Linux documentation | Used for general Linux administration concepts. |

---

## 12. README Short Version

```markdown
# The Complete Linux Filesystem Guide

This project explains the most important Linux filesystem directories using simple examples and terminal commands.

## Covered Directories

- `/etc` — system configuration files
- `/var` — variable data and logs
- `/home` — user home directories
- `/tmp` — temporary files
- `/proc` — process and kernel information
- `/sys` — hardware and kernel device information
- `/usr` — user programs and shared resources
- `/root` — root user home directory
- `/opt` — optional third-party software
- `/dev` — device files
- `/boot` — boot loader and kernel files
- `/bin` — essential commands
- `/lib` — essential shared libraries
- `/mnt` — temporary mount point

## Example

```bash
ls /
cd /etc
cat /etc/os-release
```

## Goal

The goal of this repository is to help beginners understand how Linux organizes files and directories.
```

