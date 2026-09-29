# NTFS-3G

The NTFS-3G driver is an open source, freely available read/write NTFS driver for Linux, FreeBSD, macOS, NetBSD, OpenIndiana, QNX and Haiku. It provides safe and fast handling of the Windows NT, Windows 2000, Windows XP, Windows Server 2003, Windows Vista, Windows Server 2008, Windows 7, Windows 8, Windows Server 2012, Windows Server 2016, Windows 10, Windows Server 2019, Windows 11, Windows Server 2022 and Windows Server 2025 NTFS file systems.

The purpose of the project is to develop, quality assurance and support a trustable, featureful and high performance solution for hardware platforms and operating systems whose users need to reliably interoperate with NTFS. Besides this practical goal, the project also aims to explore the limits of the hybrid, kernel/user space filesystem driver approach, performance, reliability and feature richness per invested effort wise.

Besides the common file system features as defined by POSIX, NTFS-3G provides specific support for interoperability with Windows, thus facilitating data sharing with applications running on Windows.

## Features

* Full file and directory access services according to POSIX rules : creating, deleting, reading, writing, updating, etc.
* Special files (symlinks, sockets, fifos, character and block devices) implemented in Interix or WSL mode.
* File ownership and permissions : the [ownership and permissions](File-Ownership-and-Permissions) of files, implemented according to POSIX rules, are interoperable with Windows.
* POSIX ACLs : the ACLs, an extension to [ownership and permissions](File-Ownership-and-Permissions), defined in a POSIX draft, are interoperable with Windows.
* Junction points : the [junction points and symbolic links](Junctions-Points,-Symbolic-Links-and-Reparse-Points) created by Windows are seen as symbolic links.
* Hard links : hard links created by Windows and NTFS-3G are interoperable and appear as regular Unix hard links.
* Access to NTFS Internal data : a few useful internal data are mapped to [extended attributes](Using-Extended-Attributes) for easier access.
* Compression : [creating and updating compressed files](Using-Transparently-Compressed-Files) are supported.
* Access to plugins for processing special file formats, such as the system compression of Windows 10.
* Plugin for reading the deduplicated files stored by Windows servers.
* Tools for managing ownership, permissions and ACLs : [ntfssecaudit](Checking-Ownership-and-Permission-Data-in-an-NTFS-Volume) checks the integrity of ownership, permissions and ACL, [ntfsusermap](Using-ntfsusermap-to-Build-a-User-Mapping-File) gives help to configure ownership.
* Applying unfinished metadata updates by ntfsrecover when a device was unsafely unplugged from Windows.

