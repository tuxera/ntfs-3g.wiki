# Using ntfsusermap to Build a User Mapping File
## Windows version
## Linux version
## No data sharing
If your NTFS volume is to be used on Linux only, with no connection to any Windows system, you can use your favorite random number generator to generate your SID. Just copy the pattern below, replace the digits in **last** by a number above 1000 and t**he three before that one** by a sequence of numbers not greater than 4294967295.

```
::S-1-5-21-3141592653-589793238-462643383-10000
```
This line defines a generic pattern to be used to create SIDs for users and groups. It has void login and group fields, and must be located at the end of the file.

Files declared as readable by anybody will still be readable on any Windows system though the owner and group are not recognized.