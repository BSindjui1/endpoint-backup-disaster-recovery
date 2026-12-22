# Validation record

## Observed results

| Test | Result | Boundary |
| --- | --- | --- |
| VeraCrypt selected file restoration (preceding project, two sets) | 50 selected entries restored; recorded SHA-256 comparisons matched | Samples include overlap; not 50 unique files or full system |
| Controlled synthetic same-size change | Hash mismatch detected | Integrity detection test, not a malware test |
| Clonezilla encryption | The final checker explicitly reported successful image decryption | Passphrase entered privately; key loss not tested |
| GPT and partition images | p1–p6 each reported restorable by Clonezilla | Image-level result only |
| Raw images p2/p3 | Reported restorable; checker did not assess filesystem integrity | No claim of Windows filesystem consistency from this check |
| Original Windows installation | Owner reported returning to normal Windows desktop | Not a restored image boot |
| Actual spare-disk restore and boot | Not performed | Required for stronger disaster recovery proof |

The original verification photograph records a successful decrypted check with six partition image results. The accompanying [public evidence summary](../assets/verification-summary.png) is an editorial reconstruction of reported outcomes, not a screenshot.

The file-level validation uses the prior project record: 39 selected entries in one set and 11 in another, totaling 241,736 bytes across the recorded sets. The reported count is not the number of distinct files. A read-only re-audit after reconnect and controlled integrity-change test were also recorded.

## Next validation

Test the image on independent spare hardware only after explicit approval; log UEFI boot, Windows and BitLocker recovery behavior, representative file hashes, application checks, timing and unexpected deviations. Evaluate offline/off-site copies and backup frequency separately.

## Evidence handling

Private originals and historical records are retained in the review package, not the proposed repository. Public summaries avoid serials, personally identifying directories and raw logs. The case study uses source/destination capacities and model names solely to explain the imaging exercise.
