== zpool create ==

Creating a pool for use with Windows, it is recommended to use '''casesensitivity=insensitive''' and '''normalization=formD''' as it has better compatibility.

The ZFS commands need to be run as '''Administrator''' so start your favourite shell, be it ''bash'' or ''CMD.exe'' and start it with "Run as Administrator".

For example:
```
 # Powershell
 Get-WmiObject Win32_DiskDrive
```

```
 # List Disks available - wmic is being removed, find alternative.
 wmic diskdrive list brief   
```

``` 
 # Create pool on disk 1 named tank.
 zpool.exe create -O casesensitivity=insensitive -O normalization=formD -O compression=lz4 -O atime=off -o ashift=12 tank PHYSICALDRIVE1
```

