MyClip 0.1.1 is an early preview of local clipboard history for macOS, Linux
and Windows.

## Changes since 0.1.0

- Windows x86-64 packages with bundled SQLite, clipboard capture, tray
  controls and local OCR.
- Edit and rename clips. Mark a clip as a snippet to expand date, time,
  clipboard or UUID placeholders when pasting it.
- Set regular-expression rules to pin or expire matches.
- Export and import history and settings together as a JSON backup.
- Updated Go and MyGo dependencies and Windows dependency notices.

## Downloads

| Platform | Packages |
| --- | --- |
| macOS, Apple Silicon or Intel | Universal DMG and ZIP |
| Linux, x86-64 or ARM64 | DEB and portable tar.gz for each architecture |
| Windows, x86-64 | Per-user setup EXE and portable ZIP |

See the [installation guide](https://github.com/L92-Labs/myclip/blob/v0.1.1/README.md#download-and-install)
for platform steps. All packages include SQLite and can run offline.
Verify downloads against `SHA256SUMS` or verify build provenance with
`gh attestation verify <download> --repo L92-Labs/myclip`.

macOS packages are ad-hoc signed and unnotarized. Windows packages are
unsigned. Linux desktop smoke tests run on x86-64 under Xvfb and Openbox.
Linux ARM64 packages are cross-built. Native Wayland, real Mac permission
and paste behavior, and Windows clipboard, paste and tray behavior still
need hands-on testing.
