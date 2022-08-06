## Basics

### Echo
* `echo <something>` - to print out something

**For multiple commands use semicolon to separate them**
* `curl ifconfig.me; echo;` to print public ip, followed by empty newline

## Advanced Package Tool
A collection of tools used to install, update, remove, and otherwise manage software packages on Debian and its derivative operating systems, including Ubuntu and Linux Mint.

### Commands
* `sudo apt-get update` to update all packages in sources [read more](https://linux.die.net/man/8/apt-get)
* `apt list --installed` to get list of installed applications
* `apt list --installed | grep python` to check if python is installed 
* `sudo apt install <package>` 

## IP related
* `sudo apt install net-tools` - contains ifconfig
* `ifconfig` - to view configuration of network interfaces
* `curl ifconfig.me` - to get public ip

