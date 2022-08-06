## Basics

### Echo
* `echo <something>` - to print out something

**For multiple commands use semicolon to separate them**
* `curl ifconfig.me; echo;` to print public ip, followed by empty newline

### Creating new file and writing
* `touch /path/to/file` for an empty file

* `somecommand > /path/to/file` for a file containing the output of some command.

Example: `echo "This is some text" > randomtext.txt`

* `nano /path/to/file` or `vi /path/to/file` (or any other editor emacs,gedit etc)

It either opens the existing one for editing or creates & opens the empty file to enter, if it doesn't exist



## Advanced Package Tool
A collection of tools used to install, update, remove, and otherwise manage software packages on Debian and its derivative operating systems, including Ubuntu and Linux Mint.

* `sudo apt-get update` to update all packages in sources [read more](https://linux.die.net/man/8/apt-get)
* `apt list --installed` to get list of installed applications
* `apt list --installed | grep python` to check if python is installed 
* `sudo apt install <package>` 


## IP related
* `sudo apt install net-tools` - contains ifconfig
* `ifconfig` - to view configuration of network interfaces
* `curl ifconfig.me` - to get public ip

