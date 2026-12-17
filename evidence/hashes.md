# Evidence Integrity Log

## Source image

- **Dataset:** NIST CFReDS "Deleted Files Recovery" test image set
- **Image:** `dfr-01-ntfs.dd` (DFR-01-NTFS)
- **Size:** 1,073,742,336 bytes (1.00 GB)
- **Source:** https://cfreds.nist.gov/

## Chain-of-custody hash verification

| Step | Location | SHA-256 |
|---|---|---|
| Reference hash (published with the shared evidence copy) | `working-image.sha256` | `c863ccad01804b840a6dfa623a94996ca876e15ded41c6c0d8ae148620eb6493` |
| Copy used for Autopsy analysis (macOS host) | `dfr-01-ntfs.dd` | `c863ccad01804b840a6dfa623a94996ca876e15ded41c6c0d8ae148620eb6493` |
| Copy used for FTK Imager analysis (Windows 11 ARM VM, `C:\Users\a\Downloads\dfr-01-ntfs.dd`) | `dfr-01-ntfs.dd` | `C863CCAD01804B840A6DFA623A94996CA876E15DED41C6C0D8AE148620EB6493` |

All three hashes match (case-insensitive hex comparison), confirming the evidence image was not altered when it was copied into the Windows VM for cross-tool validation — including after working around a Windows WebClient/WebDAV file-size limit that initially blocked the copy (see **Methodology** in the main README).

## Recovered file: `Bunda.txt`

| Tool | Export path | Size | SHA-256 |
|---|---|---|---|
| FTK Imager 8.3.1.6 | `C:\Users\a\Downloads\Bunda.txt` | 4,296 bytes | `BE9F9A4F99B5CE961D5C2759FFF20543D0FFBEDBD27BE0C5157174BB46BE8B85` |
| Autopsy 4.23.1 | `/img_dfr-01-ntfs.dd/vol_vol2/Bunda.txt` | 4,296 bytes | Not calculated by Autopsy for this unallocated entry (reported as "Not calculated" / Hash Lookup Results: UNKNOWN in the File Metadata panel) |

Note: the FTK Imager hash above is of the exported 4,296-byte unallocated NTFS data unit (the full on-disk content FTK Imager associated with the deleted `$FILE_NAME`/`$DATA` entry for `Bunda.txt`), not a hash published by NIST for the original pre-deletion file content. Both tools agree on file name, path (`root`), file size (4,296 bytes), and unallocated/deleted status, which is the basis for the cross-tool validation claim in this project.
