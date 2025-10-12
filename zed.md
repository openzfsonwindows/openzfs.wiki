
# zed

`zed` is a Service executable which listens for events in the kernel, and executes
scripts (`zedlets`) based on the event, and alert level.

The zedlets are in `C:\Program Files\OpenZFS on Windows\zed.d\`

On the Windows platform, the zedlets are written in PowerShell, as opposed to
bash.
