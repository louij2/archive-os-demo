<p align="center"><img src="logo.svg" width="96" alt="Archive OS logo"></p>

# Archive OS: live demo

**[Open the demo](https://louij2.github.io/archive-os-demo/)**: the Archive OS console with made-up data.
The buttons only show a "demo" note.

Archive OS is a small NixOS that lives on an external archive drive. It boots on any 64-bit PC, loads
itself into RAM, and opens a console for the encrypted ZFS archive on the same drive:

- **Archive**: unlock the pool (read-only by default; write mode needs a deliberate switch), capacity, scrub status
- **Browse**: [copyparty](https://github.com/9001/copyparty) file browser with thumbnails, video and search
- **Copy**: copy folders to a USB disk or any rclone destination, then verify every file
- **Destinations**: SFTP, SMB, S3-compatible storage, Backblaze B2, Google Drive, Proton Drive, Dropbox, WebDAV and more
- **Network / Tailscale**: Wi-Fi from the screen, and a tailnet join by QR code with no stored keys
- **Health**: SMART, ZFS status, memory
- **Tools**: a recovery terminal and toolset (rclone, restic, borg, ddrescue, testdisk and more)

It also runs as a VM or container next to the server that fills the drive ("hosted" mode).

These pages are generated from the real console code with dummy values. Nothing here connects to a real system.
