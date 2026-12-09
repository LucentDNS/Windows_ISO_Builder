# Windows_ISO_Builder

Build Windows 10 Enterprise LTSC 2021 x64 (zh-CN) installation ISOs with fixed patch-script versions.

## Targets

| Output build | Update | Pinned patch scripts |
|---|---|---|
| 19044.2728 | KB5023696 | `adavak/Win_ISO_Patching_Scripts@v5.2.6` |
| 19044.3208 | KB5028166 | `adavak/Win_ISO_Patching_Scripts@v2023.7b` |

The source ISO is the original `zh-cn_windows_10_enterprise_ltsc_2021_x64_dvd_033b7312.iso` (19044.1288), obtained as split ZIP assets from the upstream `adavak/win_iso_zip` release. The workflow verifies its SHA-256 before patching.

## Run

1. Open **Actions**.
2. Select **Build Windows 10 LTSC 2021 ISO**.
3. Click **Run workflow** and choose `all`, `19044.2728`, or `19044.3208`.
4. The resulting split ZIP archive is published under **Releases** as `*.iso.zip.001`, `*.iso.zip.002`, etc. Download every part into the same folder, then open the `.zip.001` file with 7-Zip to extract the ISO. Each part and the reconstructed ISO have SHA-256 entries in `SHA256SUMS.txt`.

The patch-script tags are pinned; the workflow does not follow the upstream latest tag.
