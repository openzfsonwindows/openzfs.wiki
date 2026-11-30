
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

## Vectorized implementations

The checksums, encryption and RAIDZ parity each have several implementations
to choose from: plain C, and versions that use the CPU's vector or crypto
instructions. The default value is `fastest`, which picks the quickest one
the CPU can run.

The values live in two subkeys of the `OpenZFS` key:

| Subkey     | Values |
|------------|--------|
| `zfs`      | `zfs_sha256_impl`, `zfs_sha512_impl`, `zfs_blake3_impl`, `zfs_fletcher_4_impl`, `icp_aes_impl`, `icp_gcm_impl` |
| `zfs_vdev` | `zfs_vdev_raidz_impl` |

To disable all assembler implementations, set (all `REG_SZ`):
```
 "zfs_sha256_impl" "generic"
 "zfs_sha512_impl" "generic"
 "icp_aes_impl" "generic"
 "icp_gcm_impl" "generic"
 "zfs_blake3_impl" "generic"
 "zfs_vdev_raidz_impl" "original"
 "zfs_fletcher_4_impl" "scalar"
```

Which would set the implementations to use the standard C versions. Apart
from a name, a value can be `fastest`, or `cycle`, which uses a different
implementation on every call (a test aid; `zfs_fletcher_4_impl` has no
`cycle`).

### Changing it, and reading it back

The driver watches its Registry key, so a change is applied right away. No
restart is needed. It then writes the list of what the CPU supports back
into the value, with the one in use in brackets. Refresh regedit, or use
`reg query`, to see that the change was accepted. On Windows ARM64 the
values read back like this:
```
 zfs_sha256_impl:     cycle [fastest] generic armv7 neon armv8-ce
 zfs_sha512_impl:     cycle [fastest] generic armv7 armv8-ce
 zfs_blake3_impl:     cycle [fastest] generic sse2 sse41
 zfs_fletcher_4_impl: [fastest] scalar superscalar superscalar4 aarch64_neon
 zfs_vdev_raidz_impl: cycle [fastest] original scalar aarch64_neon aarch64_neonx2
 icp_aes_impl:        cycle [fastest] generic
 icp_gcm_impl:        cycle [fastest] generic
```

Only the implementations the CPU can run are listed, so `armv8-ce` is
missing on a CPU without the SHA2 (or SHA512) instructions. On ARM the
BLAKE3 names `sse2` and `sse41` are the vector (NEON) versions. On x64 the
names are the instruction sets instead, such as `sse2`, `ssse3`, `avx2` for
RAIDZ and Fletcher, and `aesni` for AES.

The ARM64 vector implementations were added after 2.4.4. Before that the
ARM64 driver ran the plain C code only.

The value can be set to a name, or to the whole text that was read back;
the name in brackets is the one that is used.

In 2.4.4 and earlier the value was overwritten with that list in a form
that was not understood at the next start, so a choice lasted only until
the system was restarted, and `zfs_vdev_raidz_impl` was never applied at
all. Both are fixed in the builds after 2.4.4.

### Checking that implementations agree

Everything in the pool is verified with the checksum that was used to write
it, so the implementations can be checked against each other: write some
data with one, switch, and scrub. The ARC would answer the reads from
memory, so export and import the pool after switching, before the scrub or
the read, to make sure the data is read from disk and verified. A scrub with
`0` errors means that both implementations calculate the same checksum.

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

### windows_trim_enabled

`REG_QWORD`, default `0`. Allows OpenZFS to ask the disks it uses to TRIM
(discard) freed space. It is off by default. An older bug in the TRIM code
has been fixed, so turning it on is reasonable on SSDs that support TRIM.

### zfs_boot_import

`REG_QWORD`, default `0`. Root-on-ZFS: when Windows asks a driver to mount a
partition that OpenZFS does not already know, probe it for a ZFS root pool
and import it. `0` is off, `1` imports any volume holding a ZFS root pool
(for testing on a system that does not boot from ZFS), and `2` only the
partition the loader booted from.

### zfs_disable_removablemedia

`REG_QWORD`, default `1`. With `1`, mounted datasets are not marked as
removable media, which is what lets the Recycle Bin work. Set to `0` to
mark them removable.

### zfs_cbuf_save

`REG_SZ`. Not a setting but a switch. The driver keeps a circular buffer of
its debug messages in memory. Write `1` to this value and the buffer is
saved to

```
C:\Program Files\OpenZFS On Windows\cbuf.txt
```

after which the value changes to `* Saved ...` (or `* Unable to open ...`).
Write `1` again to save it again.

### zfs_vnop_skip_unlinked_drain

`REG_DWORD`, default `0`. When a dataset is mounted read-write OpenZFS
processes the files that were deleted but still open when it was last
unmounted (or when the system crashed), the "unlinked drain". If one of
those entries is corrupt, that can panic on every mount. Set to `1` to skip
the drain so the dataset mounts and the data can be copied off. Files that
were waiting to be deleted stay allocated until the dataset is mounted
again with this set back to `0`.

### zfs_disable_wincache

`REG_QWORD`, default `0`. Forces all reads and writes to bypass the
Windows file cache. This was a debugging aid from when the cache code was
incorrect. The cache code is now right, and turning this on only makes
things slower, so it should not be used. It will likely be removed.

### zfs_auto_snapshot

`REG_DWORD`, default `1`. Snapshots in the `.zfs\snapshot` directory are
mounted when they are first accessed. Set to `0` to turn that off, and a
snapshot then has to be mounted some other way.

### zfs_expire_snapshot

`REG_DWORD`, default `300`. A snapshot that was mounted automatically is
unmounted again when it has not been accessed for this many seconds. The
check runs about once a minute, so the real time can be a little longer.

### zfs_admin_snapshot

`REG_DWORD`, default `1`. Allows `mkdir` and `rmdir` in the `.zfs\snapshot`
directory to create and destroy snapshots. Set to `0` to refuse them. (On
Linux this is off by default.)
