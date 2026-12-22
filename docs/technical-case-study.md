# Technical case study — Windows endpoint protection

## Context and scope

The preceding SSD failure exposed a difference between file synchronization and system recovery. This personal laptop project adds an encrypted whole-disk image to an independently tested selected-file recovery layer. The primary goal was to preserve the Windows installation and maintain a recovery asset, not to perform a destructive restore.

## Environment

| Item | Role |
|---|---|
| Dell laptop | Windows endpoint |
| 512 GB ADATA SM2P41C3 NVMe (~476.9 GiB) | Whole-disk source, observed as `nvme0n1` |
| 1 TB Toshiba external disk | Image media, large NTFS DELL-IMAGES partition and smaller CLONEZILLA boot partition |
| Original SanDisk | Kept disconnected during imaging |
| Clonezilla Live | Whole-disk savedisk capture, gocryptfs encryption, image verification |
| Existing VeraCrypt recovery layer | Independently validated selected-file restores |

Device paths are historical examples, not instructions to select a disk by name alone. The same physical disk hosted boot and image partitions; the To RAM boot choice was requested but the exact selected boot mode is not established by the retained records.

![Source partition layout](../assets/partition-layout.png)

## Capture and verification

Use a whole-disk image to capture the GPT structure and its six partitions. The Windows partition was BitLocker-protected and imaged as raw data; there was no attempt to decrypt the original Windows volume or repair its filesystems. The completed image also used gocryptfs encryption for the stored image directory. Parallel compression was selected in the recorded workflow (`-z9p`); the final result should not be extrapolated to a performance benchmark.

The first incomplete attempts were not retained as valid backups. One interrupted attempt occupied about 298 GiB; an earlier partial directory was about 8.9 GiB. These observations came from directory size inspection and are not a total image-size measurement. The owner requested replacement rather than an uncertain resume. A fresh capture completed; the owner returned to the existing Windows desktop.

## Troubleshooting and personal contribution

| Symptom | Investigation | Decision |
|---|---|---|
| Laptop powered off during imaging | Directory size and image artifacts inspected | Treat interrupted capture as incomplete and replace it |
| Directory exists but checker finds no image | Inspect device labels and repository mount | Mount correct destination partition as image root |
| Encrypted directory cannot be mounted as an ordinary subdirectory | Use Clonezilla's image-selection and decryption workflow | Enter passphrase privately, run image check |
| Raw partition filesystem integrity not available | Read the checker summary for each partition | Record image-level evidence, not full filesystem validation |

Historically the owner used the Clonezilla shell and `sudo ocs-chkimg`; the correctly identified external repository was made available at `/home/partimag`. Do not reuse a historical partition path without identifying it again. Clonezilla reported the successful decryption and all six images restorable. The verification photograph records this, including the explicit limitations for raw partitions p2 and p3.

## Engineering tradeoffs

- Raw encrypted source partitions can consume substantially more imaging time/space than filesystem-aware used-block copying.
- Image encryption protects the backup at rest when locked; successful decryption verifies access with the passphrase, not OS bootability.
- Whole-disk image verification is useful evidence, but replacement-drive compatibility, bootloader, TPM/BitLocker recovery, application operation and recovered data remain untested through a bare-metal restore.
- The evidence supports hands-on execution with AI-assisted guidance and observed checks, not independent enterprise disaster recovery certification.

See the [validation record](validation-record.md) and [recovery runbook](recovery-runbook.md).
