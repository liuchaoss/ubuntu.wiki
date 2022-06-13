https://help.ubuntu.com/community/LinuxFilesystemTreeOverview

### **/bin: terminal commands** 

most commonly used terminal commands, e.g., ls, mount, rm, etc.

### **/boot: system files** 

files to start up the system, e.g, Linux kernel, RAM disk image, bootloader configuration files.

### **/dev: device files** 

all device files, e.g., various hardware devices, hard drives.

### **/etc: configuration files** 

system-global configuration files, affecting the system's behavior for all users.

### **/home: users' directory** 

users' home directories.

### **/lib: dynamic libraries and kernel modules** 

important dynamic libraries and kernel modules.

### **/media: external devices** 

mount point for external devices, e.g., hard drives or removable media (floppies, CD, DVD).

### **/mnt: temporarily mounted devices** 

mount point for temporarily mounted devices, e.g., network filesystem.

### **/opt: additional software** 

store additional software, which is not handled by the package manager.

### **/proc: virtual filesystem for sending info to processes** 

virtual filesystem that provides a mechanism for kernel to send information to processes.

### **/root: superuser's directory** 

the superuser's home directory.

### **/run: temporary files (removed after reboot)** 

temporary file system, where files are removed or truncated at the beginning of the boot process.

### **/sbin: commands for superuser** 

important administrative commands that should generally only be employed by the superuser.

### **/srv: services' data** 

data directories of services, e.g., HTTP or FTP.

### **/sys: info on system** 

virtual filesystem that can be accessed to set or obtain information about the kernel's view of the system.

### **/tmp: temporary file by apps** 

temporary files used by applications.

### **/usr: user utilities and apps** 

majority of user utilities and applications, and partly replicates the root directory structure, e.g., /usr/bin and usr/lib.

### **/var: variable data** 

variable data, e.g., logs (/var/log for system log files), databases, websites.