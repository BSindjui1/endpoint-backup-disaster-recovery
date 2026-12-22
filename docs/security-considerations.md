# Security considerations

## Protection layers

The Windows volume remained BitLocker-protected during raw capture. Clonezilla's gocryptfs image-directory encryption was an additional layer on the external repository. VeraCrypt was used for the separate file-level repository. These layers meet different recovery needs; neither layer guarantees recovery if credentials or media are lost.

## Operational controls

- Identify physical disks before selecting source or destination; preserve the source and disconnect unrelated media.
- Use trusted boot media; avoid unnecessary repairs or formatting, and never test restoration on the only good disk.
- Keep passphrases private and independently protect your BitLocker recovery key. Do not store credentials with an unprotected copy of the image.
- Restrict physical access to external media; disconnect when not in use, and consider a separate offline/off-site encrypted copy.
- Validate backups after creation; test decryption and plan separate restore rehearsals. Refresh backups according to actual change rate and recovery goals.
- Treat incomplete images as unverified; only remove expendable partial images after positive identification and explicit approval.

## Remaining risks

Actual bare-metal restore and boot were not performed. The raw reserved and BitLocker partition images were not filesystem-integrity checked. The project did not establish off-site redundancy, regular backup cadence, measured RPO/RTO, header-restore testing or recovery from a lost passphrase. Media failure, malware, theft, key loss and future hardware compatibility remain relevant. Image checks do not prove every file can be decrypted or that Windows will boot.

## Public documentation

Only purpose-built diagrams and a clearly identified evidence summary are included. Original photographs, disk UUIDs, serials, personal folder contents, temporary passfile paths and private account details stay outside the GitHub candidate. No recovery keys or passwords are included.
