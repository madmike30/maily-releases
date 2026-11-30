# Maily 1.3.14 verification

The release asset is `MailyOutlookAddin-1.3.14.0.msi`, 132,297,004 bytes.

**SHA-256** `AC8AEF50E96E5B0D654D598EE190DB204EAB3354E530748BC6318F7BFA81EDE5`

To verify a download, run `Get-FileHash .\MailyOutlookAddin-1.3.14.0.msi -Algorithm SHA256` in PowerShell and compare its result to the checksum above or the release sidecar. The installer is unsigned. The checksum confirms the downloaded bytes match this artifact.

## Results

- All 79 checks in the full release suite passed. The suite includes the native Windows Installer fixtures for major upgrade, rollback and downgrade rejection.
- The exact MSI passed 14,836 read-only checks. All 771 extracted cabinet files matched the reviewed staged payload.
- The packaged backend passed synthetic Hebrew and English tests for automatic summary language and checked-action-only replies.
- The exact MSI upgraded one existing per-user installation from 1.3.13 to 1.3.14 without a reboot. Windows Installer registered the new version, the settings file and localhost certificate matched their pre-upgrade hashes, and the local manifest and served assets matched the candidate.
- The local model catalogue confirmed that the preserved Automatic setting resolved to GPT-6 Luna on that installation. This check used no model inference.

## Limits

Windows policy blocked WiX ICE validation. Outlook was closed during the physical upgrade. Outlook interactions were covered by mocks and synthetic fixtures. Live Outlook pane activation, fresh Microsoft consent and live model generation were outside this release's physical verification.

[Installation and removal](https://github.com/madmike30/maily-releases/blob/v1.3.14/docs/INSTALLER.md) · [Release notes](https://github.com/madmike30/maily-releases/blob/v1.3.14/docs/RELEASE_NOTES_1.3.14.md)
