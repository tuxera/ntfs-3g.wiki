# Using ntfsusermap to Build a User Mapping File
## Windows version
## Linux version
On Linux, **ntfsusermap** is a part of the ntfs-3g package, and it can be started once the package has been installed. There are two other conditions to be met before doing so :

    the designated volume (partition) must not be mounted
    the ntfsusermap command must be started as root

The screens may look similar to those of the Windows version, however, as Linux has no knowledge of Windows accounts, there is no indication of current Windows account and fewer indications of names of owners of files. So the owners have generally to be determined from the file names.

Older versions of the command were called **ntfs-3g.usermap**, with the same options. 

## No data sharing
If your NTFS volume is to be used on Linux only, with no connection to any Windows system, you can use your favorite random number generator to generate your SID. Just copy the pattern below, replace the digits in **last** by a number above 1000 and t**he three before that one** by a sequence of numbers not greater than 4294967295.

```
::S-1-5-21-3141592653-589793238-462643383-10000
```
This line defines a generic pattern to be used to create SIDs for users and groups. It has void login and group fields, and must be located at the end of the file.

Files declared as readable by anybody will still be readable on any Windows system though the owner and group are not recognized.