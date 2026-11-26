# HURCO Snapshot

Machine backup and machine report for Hurco WinMax controls, by **AB Nordiska Wemag**.

Run it from a USB drive on the control. It shows a start screen: **Installation** (commissioning, the
machine's baseline), **Service visit** or **Before update**. Press START. A few seconds later the USB drive
holds:

- **report.pdf**: machine, data at a glance (tool change position, spindle orientation, tool setter),
  changes since the previous visit and since installation, measured values, options, network, and what
  the backup contains
- **configuration.zip**: the machine backup with a ready-to-restore folder. Small enough to e-mail
- **machine-documentation.zip**: the manuals installed on that control for that machine, if present
- **part-programs.zip**: customer part programs, only when selected
- **manifest.json**: everything, machine readable

## Download

Always use the latest version: **[Releases → Latest](https://github.com/ENSIR-AB/hurco-snapshot-releases/releases/latest)**.
Copy `HurcoSnapshot_v<version>.exe` to the root of a USB drive. README.txt in the release explains the rest.

## Contact

AB Nordiska Wemag, Gottskärsvägen 150, SE-43994 Onsala, info@nordiskawemag.se

See [LICENSE](LICENSE). HURCO is a trademark of Hurco Companies, Inc. This tool is not made by or affiliated
with Hurco Companies, Inc.
