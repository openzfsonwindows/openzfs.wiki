
# Silent install / uninstall

`OpenZFSOnWindows-*.exe` is built with [Inno Setup](https://jrsoftware.org/isinfo.php), which already
supports fully unattended install and uninstall - useful for mass deployment via SCCM, Intune, GPO
startup scripts, PsExec, etc. No extra switches or code are needed, just the standard Inno ones below.

## Install

```
OpenZFSOnWindows-2.4.4.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /LOG="C:\Logs\openzfs-install.log"
```

- `/VERYSILENT` - no UI at all, not even a progress bar.
- `/SUPPRESSMSGBOXES` - auto-answers any message box with its default button. Only takes effect
  together with `/SILENT` or `/VERYSILENT`.
- `/NORESTART` - don't reboot automatically even if Setup thinks one is needed.
- `/LOG="path"` - write an install log to a fixed path, for scripted pickup.

Before touching any files, the installer runs an internal preflight check
(`zfsinstaller.exe preflight`): if any pool is still imported, install is refused rather than risking
it. Under `/SUPPRESSMSGBOXES` this just fails silently instead of popping a dialog, so make your
deployment script `zpool export -a` first, and check the exit code.

Full switch reference: [Inno Setup command line parameters](https://jrsoftware.org/ishelp/topic_setupcmdline.htm).

### Exit codes

`Setup.exe` returns one of [Inno's documented exit codes](https://jrsoftware.org/ishelp/topic_setupexitcodes.htm).
The ones you'll actually see from this installer:

| Code | Meaning |
|---|---|
| 0 | Installed OK. |
| 7 | Preflight failed - a pool is still imported. `zpool export -a` and retry. |
| 1, 3, 4 | Something else went wrong during Setup/install itself. |

## Uninstall

The generated uninstaller lives at `{installdir}\unins000.exe`:

```
"C:\Program Files\OpenZFS On Windows\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /LOG="C:\Logs\openzfs-uninstall.log"
```

Same idea - uninstall also runs a preflight check first (pools must be exported), and under
`/SUPPRESSMSGBOXES` a failed preflight just aborts quietly rather than prompting, so check the exit
code.

Full switch reference: [Inno Setup uninstaller command line parameters](https://jrsoftware.org/ishelp/topic_uninstcmdline.htm).

## Driver trust / code signing

This only matters if you're building your own driver from source. The official release binaries are
already signed through Microsoft's attestation signing process (see [[Code-sign]]), so a normal
secure-boot Windows 11 machine installs them with no extra steps - no test-signing mode, no
"Disable driver signature enforcement" needed.
