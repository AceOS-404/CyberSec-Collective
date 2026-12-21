# Kali Linux — Local account recovery (encrypted physical installation)

**Date:** 21 December 2026 | **Status:** Completed — login restored (contributor-reported)

## Incident and scope
Forgotten local account credentials prevented access to a personally owned Kali Linux laptop. The disk encryption passphrase was still known and successfully accepted. The objective was to recover the username and reset the local password without reinstalling or formatting the system. This is an owner-authorised recovery, not a method for bypassing disk encryption or accessing anyone else's device.

## Troubleshooting and recovery
1. Checked the login screen and attempted remembered account details. These attempts were unsuccessful.
2. Restarted into GRUB, selected Advanced options, and tried the newer kernel's recovery mode. The encrypted disk was unlocked successfully, but this route returned to the normal login screen.
3. Restarted again, highlighted the normal Kali GNU/Linux entry, and pressed E to open its temporary GRUB boot editor.
4. Found the kernel line beginning with `linux` and replaced the ending `ro quiet splash` with the following temporary boot parameters:

   ```text
   rw init=/bin/bash
   ```

   `rw` requests read-write mounting; `init=/bin/bash` starts a Bash shell in place of the usual init process. No permanent GRUB configuration was changed.
5. Pressed Ctrl+X to boot, then unlocked the encrypted disk with the existing passphrase. A root shell appeared; normal initialization had not run.
6. Listed home directories to identify the account:

   ```bash
   ls /home
   ```

   The contributor confirmed the actual account name was all lowercase. The real name is omitted from this public report. Home-directory names are a useful clue but are not universally identical to login names.
7. Reset the identified local account password using `passwd` with the account name (placeholder below):

   ```bash
   passwd <username>
   ```

   Replace the placeholder with the actual account name; enter and confirm the new password privately. Password input is not echoed. The system returned a successful password-update message.
8. Flushed pending filesystem writes and restarted from the temporary shell:

   ```bash
   sync
   reboot -f
   ```

   These are the commands used in this incident. A forced reboot skips the normal orderly service shutdown and should not be a routine reboot method. Normal boot settings returned on the next startup.
9. Unlocked the encrypted disk again and logged in using the recovered username and new password.

## Result
The contributor confirmed successful login and returned to the course. No reinstall, formatting, or disk-encryption bypass was performed. File integrity was not independently audited; no data loss was reported. Screenshots were not supplied for this recovery.

## Lessons learned
- Linux account names are case-sensitive.
- Full-disk encryption and local login authentication protect different layers. Knowing the disk passphrase enabled access to the encrypted installation; resetting the account password did not recover or change the encryption passphrase.
- Temporary boot parameters can be valuable for owner-authorised recovery, and physical access plus an unlocked disk is a significant security consideration.
- Store separate, strong credentials and recovery material securely; maintain tested backups. A lost disk-encryption passphrase may make the data unrecoverable unless another valid recovery key exists.
- A local password reset may not unlock separately encrypted files or keyrings protected by the old password.

**Privacy:** Actual usernames, passwords, encryption keys and personal device identifiers are deliberately excluded.

Reference: [Kali Linux installation documentation — user accounts and encrypted LVM](https://www.kali.org/docs/installation/hard-disk-install/).
