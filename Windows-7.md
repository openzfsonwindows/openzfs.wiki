# Windows 7 (experimental)

OpenZFS on Windows can run on Windows 7 SP1 x64. This is a **test build**,
not a regular release, and it needs more setup than Windows 10 and 11. If you
try it, please report what works and what does not, on the
[issue tracker](https://github.com/openzfsonwindows/openzfs/issues) (see #680).

## What you need

- Windows 7 **SP1, 64-bit** (x64 only, no ARM64, no 32-bit).
- The updates, installed in this order, with a reboot after:
  1. **KB2999226** - Universal C Runtime, needed to start `zpool.exe`,
     `zfs.exe` and the other programs.
  2. **KB4490628** - servicing stack update.
  3. **KB4474419** - SHA-2 code signing support.
- The Visual C++ 2015-2022 **x64 redistributable** (the last version that
  still supports Windows 7).
- Administrator rights.

## Why test signing

Windows 7 x64 only loads kernel drivers signed with a certificate chain it
trusts. The normal release drivers are signed with an EV (ECC) certificate and
by Microsoft attestation, and Windows 7 refuses both. Windows shows
"Windows requires a digitally signed driver" at the end of the install.

The Windows 7 build is instead signed with a self made RSA test certificate
(SHA-1 and SHA-256), and the machine must be told to trust it and to allow test
signed drivers. While test signing is on, the desktop shows a "Test Mode"
watermark.

Only trust a certificate you received from someone you trust. Anything signed
with it will then be loaded by your kernel. Do not trust the certificate in
`contrib/windows/TestCert`: it is expired, and its private key is public.

## Installing

You are given the installer, and a `win7` folder that holds
`OpenZFS-Win7-Test.cer` and `win7-prepare.cmd`.

1. Install the updates above.
2. Run `win7-prepare.cmd` as administrator. It reports missing updates, adds
   the certificate to *Trusted Root Certification Authorities* and *Trusted
   Publishers*, and runs `bcdedit /set testsigning on`.
3. Reboot.
4. Run the OpenZFS installer. Windows asks "Install this driver software
   anyway?" for each driver: choose install.

Afterwards the tray icon is running and `zpool` and `zfs` are in the install
folder. Create and import pools as on [[Windows-pool|Windows pool]].
Disk and VHD pools can also be created, exported and imported from the tray.

## Building it yourself

After compiling `x64-Release` (the SHA-2 and BufferOverflowK library changes
are in the tree), run, instead of `contrib/windows/attestation.sh`:

```
contrib/windows/win7sign.sh x64 Release
```

It re-signs `OpenZFS.sys/.cat` and `OpenZVOL.sys/.cat` in place with a test
certificate it creates in your Current User certificate store, and writes
`out/build/x64-Release/win7/` with the public certificate and
`win7-prepare.cmd`. Then run Inno Setup as normal and hand out the installer
and the `win7` folder. Set `OPENZFS_WIN7_SHA1` to use your own RSA code
signing certificate. Do not run attestation afterwards: it replaces the drivers.

## What had to change in the driver

For the curious, Windows 7 differs from newer Windows in these ways:

- The EV and attestation signatures are not accepted (above).
- The driver is linked with `BufferOverflowK.lib`, not the fast-fail variant,
  since `int 29h` is a breakpoint bugcheck (0x7E) on Windows 7.
- `KeSaveExtendedProcessorState` bugchecks (0x131) on Windows 7 if the mask
  includes x87 or SSE, so only the AVX bits are requested there.
- `CcSetAdditionalCacheAttributesEx`, `PsUpdateDiskCounters` and
  `IoSetDeviceInterfacePropertyData` do not exist in Windows 7 and are looked
  up at run time.
- The mount manager's device name query only reads the needed length when
  the status is `STATUS_BUFFER_OVERFLOW`; with the usual `BUFFER_TOO_SMALL`
  the volume never got a drive letter.

## Known problems

- `fc.exe` and `more` fail to open files on a ZFS volume. Other programs
  (`dir`, `type`, `copy`, Explorer) work.
- `zpool import -d <folder>` does not find an exported file-backed pool.
  Disk and VHD pools import fine, including from the tray.
- The driver cannot be unloaded: reboot after uninstalling or upgrading.
- Windows 7 is long out of support. Not every feature has been tried.
