# Isopxl downloads

Official Windows installer downloads for [Isopxl](https://isopxl.app).

## Download

Get the Windows x64 MSI installer from [the latest release](https://github.com/shaynekasai/isopxl-downloads/releases/latest). Requires Windows 11 22H2 or later on an x64 PC. The installer includes the required runtimes and adds Isopxl to the Start menu. The Microsoft Store is not required.

The direct-download installer is currently unsigned, so Windows may display an unknown-publisher or download-reputation warning. Each release states its signing status. Microsoft Defender scans the final application payload and installer before release. Antivirus scans cannot guarantee that a file is free of malware or that every security product will accept it.

Releases include the MSI installer, `SHA256SUMS.txt`, and `release.json`. SHA-256 checksums let you verify that a downloaded file matches the released file exactly. They do not replace code signing or antivirus scans.

## Verify a download

In PowerShell, run `Get-FileHash -Algorithm SHA256` followed by the path to the downloaded MSI. Compare the hash with the entry in `SHA256SUMS.txt` from the same release.

This repository contains download assets and release notes only. Isopxl application source is private. Public availability of an installer does not make the application open source; use remains subject to the application's license terms.

[Windows documentation](https://isopxl.app/documentation#windows) | [Support](https://isopxl.app/support)
