# 28. Home folders as Btrfs subvolumes

Date: 2026-12-19

## Status

Accepted. Changes ADR 0004 (homed stays; its storage changes) and extends ADR 0025.

## Context

Each home was a LUKS image file that systemd-homed shrinks and grows. A shrink cut off at shutdown left a small file
system inside a large image, which read as "low disk space". Sizing images at all is the problem.

## Decision

On an encrypted system disk, a home is a systemd-homed `subvolume`. Homes stay LUKS where the disk is not encrypted.

- **New accounts:** Initial Setup asks for `subvolume`; `oculus-home-default-storage` sets homed's default the same way.
- **Existing homes** are moved in place at their next sign-in at the login screen, with a progress screen
  (`pam_oculus_home_migrate`, `oculus-home-migrate`). Files are copied in batches and removed from the image as they
  go, so little extra space is needed. A journal resumes after a power cut; a half-moved home cannot be signed into.
  The account keeps its UID, password, groups and recovery key (`homectl unregister` and `adopt`).
- It waits for mains power and 2 GiB free, and says so; the person can sign in without migrating until it starts.
- **Unencrypted computers** are offered in-place encryption before the login screen's user list. Skipping is final;
  Settings, Disks still does it. With a TPM and Secure Boot it can unlock without a passphrase: the recovery key is
  shown first and sealed to the TPM on `/boot`. The
  initramfs step stays in charge until then, so a power cut resumes. The sealed copy is kept until the computer has
  started with the new unlock settings, so no start asks for the key unless the TPM cannot open the disk.
- **Who agrees:** an administrator, chosen from a list on the login screen. On a child's computer that is a parent's
  `parent-<name>` account, typed at the computer; this signs nobody in. There the recovery key is shown only after the
  parent's password, and only a parent can dismiss the offer for good.
- **Recovery keys** are 20 English words from the EFF long list (258 bits), marked with a LUKS token
  `oculus-recovery`. Existing letter keys can be exchanged (login screen once, or Disks). The old key is removed only
  after the new one has been typed back and tested.
- **Self-encrypting drives** are preferred for new installs, falling back to software encryption if the drive refuses.
  Existing system volumes cannot be switched in place. The drive's admin password is the recovery key (or the
  passphrase); exchanging the recovery key later does not change it.

## Consequences

- All accounts share the disk key. With TPM unlock, a whole stolen computer is no longer protected by each user's
  password (ADR 0025: `/boot` and the initramfs are not signed).
- Lock no longer evicts a per-home key, because there is none.
- A migration cannot be cancelled once files have moved.
