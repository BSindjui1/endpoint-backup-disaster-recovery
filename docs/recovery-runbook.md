# Recovery runbook — decision gates

> Proposed operating procedure. File restore testing and Clonezilla image verification were performed; the whole-disk restore path below is untested. No command here is authorization to overwrite a drive.

![Recovery decision flow](../assets/recovery-flow.png)

## 1. Triage and preserve

Identify the failure: deleted or corrupted individual files, unusable operating system, failed disk, or suspected compromise. Stop writes to a failing or suspect disk. Preserve original media and identify a separate recovery target. Locate the protected backup and independently accessible credentials/recovery keys without exposing them. If media, backup, key or target identity is unclear, stop.

## 2. Individual-file recovery

1. Attach the verified file-level backup repository, unlock privately and identify the desired snapshot.
2. Restore selected files to a different location, not over the only original.
3. Compare against trusted hashes where available; inspect representative contents and confirm coverage.
4. Retain the source and record chosen entries, results and any mismatch.

The companion VeraCrypt exercise verified 50 selected entries across two sets, including overlap. It did not demonstrate a complete endpoint rebuild.

## 3. Whole-disk recovery planning

1. Acquire an appropriate spare or replacement drive and ensure compatibility; record its identity and size.
2. Keep the known-good original disconnected from the restore environment if practicable.
3. Boot trusted recovery media. Identify the backup repository, unlock the image privately, and check restorability before any write. If disk identity, image status, encryption, verification, keys or capacity is uncertain, stop.
4. Obtain explicit authorization to overwrite the independently identified target. Select the whole-disk restore workflow only at that point; recheck the source image and target identity at every confirmation. Do not choose repair or format on the original.
5. On the spare/replacement drive, test UEFI boot, Windows login, BitLocker unlock/recovery, partition visibility, application launches and representative data integrity. Record elapsed times and discrepancies.
6. Retain the prior image and original media; validate a secondary copy before retiring any backup.

## 4. Capture a new image safely

When making a new image (not restoring), keep power connected; identify the internal NVMe as source and the Toshiba large image partition as destination. Use Clonezilla's menus, select `savedisk`, enable encryption and image checking, and stop if options differ or a repair/format prompt appears. If booting and writing to partitions on the same external disk, use a suitable Clonezilla To RAM boot mode if offered. Never choose by a stale device-letter mapping. Record decryption and partition check outcomes; leave the original SanDisk disconnected.

## 5. Close the recovery event

Document the exact outcome, failed checks and next owner decision. Avoid promises about recovery time or point until measured. A completed image check is not a replacement for a measured restore rehearsal.
