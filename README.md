# CFReDS Deleted File Recovery — Cross-Tool Validation (Autopsy + FTK Imager)

A small digital forensics project demonstrating recovery of a deliberately deleted file from a NIST CFReDS test disk image, analyzed independently with two industry-standard tools — **Autopsy** (open source, macOS) and **AccessData/Exterro FTK Imager** (Windows) — to show that both tools agree on the same deleted-file artifact.

## Objective

Given a disk image with one or more deleted files, identify and recover a deleted file, and confirm the finding is reproducible across two separate forensic tools rather than an artifact of one tool's parsing logic.

## Dataset

- **Source:** [NIST Computer Forensic Reference Data Sets (CFReDS)](https://cfreds.nist.gov/) — "Deleted Files Recovery" test image set
- **Image analyzed:** `dfr-01-ntfs.dd` (DFR-01-NTFS), an NTFS-formatted raw disk image, 1,073,742,336 bytes (1.00 GB)
- **Ground truth:** the NIST test set documents expected deleted files in this image, including `Bunda.txt`, `Arcturus.txt`, and `Castor.txt`

## Environment

| Tool | Platform |
|---|---|
| Autopsy 4.23.1 | macOS (Apple Silicon), installed via Homebrew |
| FTK Imager 8.3.1.6 | Windows 11 ARM64, running in a UTM virtual machine on the same Apple Silicon Mac |

Running FTK Imager (Windows-only) inside a UTM VM on the Mac, alongside Autopsy natively on macOS, allowed both tools to analyze the identical evidence file without needing two physical machines.

## Methodology

1. Downloaded the CFReDS `dfr-01-ntfs.dd` image and verified it against the published reference SHA-256 hash.
2. **Autopsy (macOS):** created a new case, added the image as a data source, and browsed the resulting NTFS volume (`vol2`). Used the *Deleted Files* view and the file listing to locate `Bunda.txt`, which Autopsy flags as deleted (unallocated file name and metadata) alongside `Castor.txt`. Reviewed the extracted text and file metadata panels to confirm file name, path, size, and timestamps.
3. **FTK Imager (Windows VM):** copied the same evidence image into the VM via a UTM shared folder (WebDAV). The default ~50 MB Windows WebClient file-size limit initially blocked copying the 1 GB image; this was resolved by raising `HKLM:\SYSTEM\CurrentControlSet\Services\WebClient\Parameters\FileSizeLimitInBytes` in an elevated PowerShell session and re-copying the file with `Copy-Item`. Verified the copied image's SHA-256 hash against the original before proceeding, to confirm the unconventional copy path introduced no corruption (see `evidence/hashes.md`).
4. Loaded the verified local copy into FTK Imager as an **Image File** evidence source, expanded the NTFS volume's `[root]` directory, and located `Bunda.txt` — shown with FTK Imager's red "X" deleted-file marker, 4,296 bytes, matching the file found in Autopsy.
5. Exported the recovered `Bunda.txt` from FTK Imager and computed its SHA-256 hash for the record.

## Findings

Both tools independently identified the same deleted file in the same location:

| Attribute | Autopsy | FTK Imager |
|---|---|---|
| File name | `Bunda.txt` | `Bunda.txt` |
| Path | `vol2 / root` | `Partition 1 / ntfs / [root]` |
| Size | 4,296 bytes | 4,296 bytes |
| Status | Unallocated (File Name Allocation: Unallocated, Metadata Allocation: Unallocated) | Deleted (red "X" marker) |
| Created | 2012-02-03 10:10:01 EST | 2/3/2012 3:10:01 PM |

This agreement across two independently-developed forensic tools, operating on independently-copied instances of the same hash-verified evidence file, demonstrates that the deleted-file finding is a genuine artifact of the NTFS file system structure on the disk image rather than a quirk of either tool.

## Screenshots

- `screenshots/autopsy/01-vol2-filelist-bunda-deleted.jpg` — NTFS volume file listing showing `Bunda.txt` flagged deleted
- `screenshots/autopsy/02-bunda-extracted-text.jpg` — Extracted text content of `Bunda.txt`
- `screenshots/autopsy/03-bunda-file-metadata.jpg` — File metadata panel (size, MIME type, allocation status, timestamps)
- `screenshots/ftk-imager/01-evidence-loaded.jpg` — Evidence image successfully loaded in FTK Imager
- `screenshots/ftk-imager/02-root-filelist-bunda-deleted.jpg` — Root directory listing showing `Bunda.txt` marked deleted
- `screenshots/ftk-imager/03-bunda-carved-content.jpg` — Carved file content for `Bunda.txt`
- `screenshots/ftk-imager/04-export-success.jpg` — Successful export of the recovered file
- `screenshots/ftk-imager/05-bunda-sha256-and-image-hash-verify.jpg` — SHA-256 hash verification (both the evidence image copy and the recovered file)

## Evidence integrity

Full chain-of-custody hash log, including the image-copy verification and the recovered file's hash, is in [`evidence/hashes.md`](evidence/hashes.md).

## Notes / limitations

- This is a deliberately small, reproducible demonstration project (one dataset, one recovered file) intended to show tool-agnostic methodology for a portfolio, not a full forensic examination of the image.
- Autopsy's File Metadata panel reports MD5/SHA-256 as "Not calculated" for this unallocated file entry by default (Autopsy only hashes files on request); FTK Imager's exported-file hash is documented in `evidence/hashes.md` along with a note on why a direct hash-to-hash comparison between the two tools' outputs isn't meaningful (different extraction/export semantics for unallocated NTFS entries).
