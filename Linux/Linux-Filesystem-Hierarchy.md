# Linux Filesystem Hierarchy

> **Understand how Linux organizes files, directories, devices, and system information.**

The Linux filesystem is organized as a tree. Its starting point is the **root directory**, written as `/`. Every file and directory is located somewhere beneath this root.

This guide describes common directories found on many Linux distributions. The exact layout can vary: some directories may be absent, additional directories may exist, and some paths may be symbolic links.

---

## Contents

1. [Root and user directories](#1-root-and-user-directories)
2. [System configuration and programs](#2-system-configuration-and-programs)
3. [Libraries](#3-libraries)
4. [Variable and temporary data](#4-variable-and-temporary-data)
5. [Devices, processes, and kernel interfaces](#5-devices-processes-and-kernel-interfaces)
6. [Boot and mounted filesystems](#6-boot-and-mounted-filesystems)
7. [Service data](#7-service-data)
8. [Distribution-specific directories](#8-distribution-specific-directories)
9. [Important notes](#important-notes)
10. [Quick mental model](#quick-mental-model)

## 1. Root and user directories

| Directory | Purpose |
|---|---|
| `/` | The root of the entire filesystem tree. |
| `/home` | Contains the personal home directories of regular users, such as `/home/alex`. |
| `/root` | The home directory of the system's root (superuser) account. It is different from `/`. |

## 2. System configuration and programs

| Directory | Purpose |
|---|---|
| `/etc` | System-wide configuration files. |
| `/bin` | Essential user commands, such as basic file and shell utilities. On many modern distributions, this is a symbolic link to `/usr/bin`. |
| `/sbin` | Essential system-administration commands. On many modern distributions, this is a symbolic link to `/usr/sbin`. |
| `/usr` | Most user-space programs, utilities, documentation, and shared resources installed by the system's package manager. It is not the same as `/home`. |
| `/usr/local` | Software and files installed locally by the administrator, often outside the distribution's package-managed files. |
| `/opt` | Optional or third-party application software, often installed in its own subdirectory. |

## 3. Libraries

| Directory | Purpose |
|---|---|
| `/lib` | Essential shared libraries and supporting files needed by programs in the early boot process and essential system programs. On many modern distributions, it may be a symbolic link into `/usr`. |
| `/lib64` | A directory used on some architectures and distributions for architecture-specific 64-bit libraries. It may not exist separately on every system. |
| `/usr/lib` | Libraries and supporting files used by programs under `/usr`. |

## 4. Variable and temporary data

| Directory | Purpose |
|---|---|
| `/var` | Data that changes while the system runs, such as logs, caches, queues, and application state. |
| `/var/log` | System and application log files. |
| `/var/cache` | Cached data that programs can usually recreate if needed. |
| `/var/spool` | Queued work waiting to be processed, such as print or mail queues. |
| `/tmp` | Temporary files used by applications and processes. These files may be removed automatically, including during reboot. |
| `/var/tmp` | Temporary files intended to remain available for a longer period than files in `/tmp`. |
| `/run` | Volatile runtime data created since boot, such as process IDs, sockets, and service state. Its contents are normally cleared at reboot. |

## 5. Devices, processes, and kernel interfaces

| Directory | Purpose |
|---|---|
| `/dev` | Device files and other special files through which programs interact with devices and kernel-provided interfaces. |
| `/proc` | A virtual filesystem exposing process and kernel information. Much of its content represents live system state rather than ordinary files stored on disk. |
| `/sys` | A virtual filesystem exposing information about devices, drivers, and parts of the kernel's device model. |

## 6. Boot and mounted filesystems

| Directory | Purpose |
|---|---|
| `/boot` | Files needed by the boot process, commonly including the Linux kernel and initramfs/initrd images, plus bootloader-related files. |
| `/mnt` | A conventional temporary mount point for a filesystem mounted by an administrator. |
| `/media` | A common location for mount points created for removable media, such as USB drives. |
| `/lost+found` | A recovery directory created at the root of some filesystems, especially those using the ext family. Filesystem-check tools may place recovered file fragments there. It is not necessarily present on every Linux system. |

## 7. Service data

| Directory | Purpose |
|---|---|
| `/srv` | Data served by services running on the system, such as web, FTP, or file-sharing services. |

## 8. Distribution-specific directories

Some directories are associated with particular distributions or software ecosystems rather than being universal parts of every Linux installation.

- **`/snap`** — Commonly used by Ubuntu systems for Snap packages and their mounted filesystems. Other distributions may use Snap too, but this path is not a universal requirement.
- Other distributions may add their own directories or organize some software differently.

## Important notes

1. **Linux distributions do not all have identical directory layouts.** The directories present depend on the distribution, architecture, installed software, and system configuration.
2. **Some paths are symbolic links.** On many modern distributions, an approach often called *usr-merge* makes paths such as `/bin`, `/sbin`, and `/lib` point into corresponding locations under `/usr`.
3. **A directory's purpose is more important than whether it physically stores data.** For example, `/proc` and `/sys` expose kernel information through virtual filesystems.
4. **Mount points connect filesystems to the directory tree.** A separate disk or partition can be mounted at a directory such as `/mnt/data`.

## Quick mental model

Think of `/` as the top-level location of a large filing system:

| Directory | Mental model |
|---|---|
| `/home` | Users' personal spaces |
| `/etc` | System configuration |
| `/usr` | Installed programs and shared resources |
| `/var` | Changing records and application data |
| `/tmp` | Short-lived working files |
| `/dev`, `/proc`, and `/sys` | Interfaces to devices and live system information |
| `/boot` | Files used to start the system |

The analogy is only a memory aid; the actual Linux filesystem has specific technical rules about permissions, mounts, virtual filesystems, and symbolic links.

---

<p align="center"><strong>Know the structure. Understand where the system keeps things.</strong></p>
