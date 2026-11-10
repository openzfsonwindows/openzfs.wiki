
# Registry

Open ZFS uses the Registry for default tunable values which is read in on startup.

```
 \HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Services\OpenZFS
```

## hostid

The Registry key `hostid` is generally handled by OpenZFS internally, ie, generated randomly if it is not set the first time Open ZFS is loaded. 

You can change `hostid` if that is so desired. For example, if you share the pool between multiple Operating Systems on the same Hardware.

## Arc Max

To set the ARC maximum memory usage to 2GB, create an entry;

```
"zfs_arc_max" REG_QWORD "0x80000000"
```

## Vectorized Raidz

There are a few vectorized implementations to chose from.

To disable all assembler implementations, create a registry setting:
```
 "zfs_sha256_impl" REG_SZ "generic"
 "zfs_sha512_impl" REG_SZ "generic"
 "icp_aes_impl" REG_SZ "generic"
 "icp_gcm_impl" REG_SZ "generic"
 "zfs_blake3_impl" REG_SZ "generic"
 "zfs_vdev_raidz_impl" REG_SZ "original"
 "zfs_fletcher_4_impl" REG_SZ "scalar"
```

Which would set the implementations to use the standard C versions. The
default value is `fastest` which picks the highest available. Examples are
```
 zfs_vdev_raidz_impl: [original] scalar sse2 ssse3 
 icp_gcm_impl_get: cycle fastest [generic] 
 icp_aes_impl_get: cycle fastest [generic] x86_64 aesni 
 zfs_fletcher_4_impl_get: fastest [scalar] superscalar superscalar4 sse2 ssse3
```

## Available tunables

As of 2022, the tunables are now written to the Registry when you install OpenZFS, so all
available tunables are visible there.

## Windows specific entries

These tunables only exist in OpenZFS on Windows. Like the others, they are
created in the Registry when the driver first loads, so they can be edited
in regedit. A change takes effect the next time the setting is used, and
for the entries below that is the next time a vdev is opened, so export
and import the pool after changing them.

### vdev_file_win32_flags

How the files that back file based vdevs are opened. It applies to every
vdev of type `file`, on both the data vdevs and the log, as it is used
when the file is opened. Pools made on whole disks or partitions do not
use it.

```
"vdev_file_win32_flags" REG_SZ "writethrough,nobuffering"
```

A list of words, separated by a comma or a space. The default is empty,
which opens the files as before.

| Word           | Windows flag                     | Effect |
|----------------|----------------------------------|--------|
| `writethrough` | `FILE_WRITE_THROUGH`             | A write has reached the storage of the file before it completes. |
| `nobuffering`  | `FILE_NO_INTERMEDIATE_BUFFERING` | The file is not cached by the file system it lives on, so the data is not held in memory twice (ARC, and the Windows cache). I/O has to be in multiples of that file system's sector size. |

This is intended for pools that live in (sparse) files on network storage
such as pNFS or SMB, where the host cache and delayed writes are unwanted.

An unknown word is logged and ignored. If the file system does not accept
a flag the open of the vdev fails, and the path, the flags and the NTSTATUS
are logged. The flags in use are logged each time a vdev is opened.

For `zdb` and other tools that run in user space the same setting can be
given on the command line:

```
zdb -e -p C:\pools -o vdev_file_win32_flags=writethrough,nobuffering -d tank
```
