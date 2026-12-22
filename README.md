# Beyond file backups

![Beyond file backups — Endpoint Backup & Disaster Recovery, Brandon Sindjui](assets/cover-a.png)

A failed SSD made me ask a question I hadn't considered carefully enough: **if my entire Windows drive went down again, would I be able to recover more than just my files?**

I built a two-layer endpoint protection strategy on my Dell laptop. The exercise started with encrypted file backups, then expanded into whole-disk imaging, troubleshooting an interrupted backup and independently checking the completed Clonezilla image.

| 512 GB | 50 / 50 | 6 / 6 |
| :--- | :--- | :--- |
| Internal NVMe source | Selected file entries restored and hash-verified across two sets | Partition images reported restorable by Clonezilla |

## 01 — Design for the failure, not just the file

A file restore serves a different purpose from a disk image. I wanted both: a way to recover selected documents and a separate encrypted copy of the disk structure, including Windows and recovery partitions.

![Endpoint recovery architecture showing file-level and disk-level protection](assets/architecture.png)

The file-level layer builds on my [encrypted backup and recovery project](https://github.com/BSindjui1/encrypted-backup-recovery). I tested selected restores and hash comparisons there. Here, I focused on preserving the entire disk without altering the existing installation.

## 02 — Capture the whole system without weakening it

Clonezilla's `savedisk` workflow targeted the internal ADATA NVMe and an external Toshiba drive's large image partition. I kept the original SanDisk disconnected, selected encrypted imaging, and retained the Windows volume's BitLocker protection. No repair or reformat of the source was part of the workflow.

![Four-step imaging workflow](assets/imaging-workflow.png)

[Explore the disk layout and technical case study](docs/technical-case-study.md)

## 03 — When 298 GiB wasn't enough

One imaging attempt was interrupted when the laptop lost power overnight. The incomplete image occupied roughly 298 GiB. A directory full of data looked reassuring, but its size did not prove completeness.

Rather than trust the partial image, I restarted with a new image after clearing the incomplete attempts. I treated completion and verification as separate checkpoints.

The next challenge was less dramatic but just as useful: Clonezilla's image checker initially found no image. The external image partition needed to be mounted as the image repository, not navigated as an ordinary subfolder. Once the repository was available, the encrypted image could be selected and unlocked for validation.

## 04 — Prove what you can, state what you can't

![Evidence summary: six partition images reported restorable](assets/verification-summary.png)

The completed image decrypted successfully and Clonezilla reported all six partition images restorable. The published graphic summarizes the original verification photograph, which is retained privately. The raw reserved partition and BitLocker Windows partition could not receive filesystem-level integrity checks through that image check.

**This is image-level verification, not a demonstrated bare-metal restore.** My original Windows installation remained the working system. A controlled restore to spare hardware is the next test, not a result claimed here.

## 05 — What I learned

- Backup completion, successful decryption, image verification and successful system recovery are distinct evidence gates.
- Device identification and repository mounting matter as much as choosing the correct imaging option.
- A recovery plan should preserve the original system and acknowledge what has not yet been tested.

I performed the hands-on imaging and troubleshooting with AI-assisted guidance, making and documenting decisions at each checkpoint. The strongest lesson was learning to question a seemingly successful backup until I could establish what was actually validated.

## Technical reference

| Read next | Focus |
| --- | --- |
| [Technical case study](docs/technical-case-study.md) | Hardware, workflow, interruption and recovery of the process |
| [Recovery runbook](docs/recovery-runbook.md) | Decision gates and proposed recovery procedure |
| [Security considerations](docs/security-considerations.md) | Encryption, key custody, media handling and remaining risks |
| [Validation record](docs/validation-record.md) | Evidence, test boundaries and outstanding checks |

Tools: Clonezilla Live, gocryptfs, BitLocker, VeraCrypt, Linux storage utilities and SHA-256.

*Personal lab project. No production service, enterprise availability or full-system recovery-time guarantees are claimed.*
