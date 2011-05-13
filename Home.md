Welcome to the rhevUP wiki!<br>
An Open Source Disaster Recovery and Migration tool for RHEV 2.x series

# About 
rhevUP is a console tool written in C# for Microsoft Windows 2003/2008 which contain the following goals:<br>

* Backup current RHEV environment on Windows<br>
* Restore RHEV environment on Windows<br>
* Migrate RHEV environment from Windows 2003 to Windows 2008

License: GPLv2<br>
Libraries: rhevUP uses the GNU Getopt library (LGPL) for .NET

# Download
[[https://github.com/dougsland/rhevUP/downloads]]

# How can I use it?
```
rhevUP offers the following options:
-n SQL serverName
-s Source directory which contains the backup for restore
-r  Restore RHEV Environment
-b Backup RHEV Environment
-q Quit after backup
-i IIS wwwroot path (Ex.: c:\inetpub\wwwroot)
-p path RHEVM files (Ex.:c:\Program Files\RedHat\RHEVManager)
```

Ex.: (<b>backup)</b>:<br>
``` C:\>rhevUP -b -n "(local)\sqlexpress" -d C:\myBackupDir -i C:\inetpub\wwwroot 
    -p c:\Program Files\RedHat\RHEVManager```

Ex.: (<b>scripting (backup mode)</b>):<br>
```C:\>rhevUP -q -b -n "(local)\sqlexpress" -d C:\myBackupDir -i C:\inetpub\wwwroot -p c:\Program Files\RedHat\RHEVManager```

Ex.: (<b>restore</b>):<br>
```C:\>rhevUP -r -n "(local)\sqlexpress" -s C:\myBackupDir -i C:\inetpub\wwwroot -p c:\Program Files (x86)\RedHat\RHEVManager```

<b>backup mode</b> will backup the following files:

* Certificates
* rhevm and rhevm_history Databases
* .config files
* Service directory
* Turn off all all RHEV Windows Services

After backup complete, the program will ask if you would like to turn
off your computer.

<b>restore mode</b> will restore the configuration

<b>scripting mode</b> this mode will do exactly the same as backup mode but
also will turn on the RHEV Windows Service after the backup.<br>
To schedule a task on Windows, please verify:
[[http://msdn.microsoft.com/en-us/library/bb756979.aspx]]

# Source code
[[https://github.com/dougsland/rhevUP]]

# Developers
If you would like to help the project, below some tips:

* Install Visual Studio 2008
* Download ILMerge.exe  (to merge rhevUP with GNU GetOpt library)<br>
[[http://www.microsoft.com/downloads/en/details.aspx?FamilyID=22914587-b4ad-4eae-87cf-b14ae6a939b0]]

Example:<br>
```ILMerge.exe /t:exe /out:merged-rhevUP.exe rhevUP.exe Gnu.Getopt.dll```

References required to build the project:<br>
```System.ServiceProcess```<br>
```Gnu.Getopt```<br>
```System```<br>
```System.Core```<br>
```System.Data```<br>
```System.Data.DataSetExtensions```<br>
```System.Management```<br>
```System.XML```<br>
```System.XML.Linq```<br>

# Contact
dougsland at redhat dot com