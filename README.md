# Maily 1.3.14

Maily is an AI writing assistant for classic Outlook on Windows. Summarize an email and supported attachments, then review a draft reply before applying it. Maily never sends mail automatically.

**[Download Maily 1.3.14 for Windows](https://github.com/madmike30/maily-releases/releases/latest/download/MailyOutlookAddin-1.3.14.0.msi)** · [Release files and checksum](https://github.com/madmike30/maily-releases/releases/latest)

## What's new

- Check action items in Summary to draft a reply focused on those items and any draft you already wrote.
- Automatic summaries better recognize English reports with dense headings and metrics. Maily retries once when it detects a clear mismatch with the expected language.
- The MSI upgrades a compatible existing installation and preserves your settings. Settings can continue to choose a model automatically, with GPT-6 Luna recommended when available.

[Release notes](docs/RELEASE_NOTES_1.3.14.md) · [Verification](docs/VERIFICATION.md)

## Install or upgrade

Use Windows x64, classic Outlook, internet access and a compatible, signed-in ChatGPT desktop app with Codex features. The single per-user MSI includes Maily's runtime and relies on the standard Windows .NET Framework 4.8 component.

1. Save Outlook drafts and finish inline replies.
2. Open the MSI, review the responsibility notice and choose Install. Allow setup to close Outlook normally.
3. Use the connection guide if needed. Handle any Windows trust or Microsoft account prompts yourself.
4. Open Maily in Outlook. The Settings pane includes a quick tour.

If you're moving from 1.3.9 or earlier, download and run the MSI manually. From 1.3.10 onward, update through Maily after reviewing and confirming the available version. [Full install, repair and removal guide](docs/INSTALLER.md)

The installer is unsigned. Verify the published checksum and review generated content before use. Use only data you are authorized to process. [Responsibility disclaimer](docs/DISCLAIMER.md) · [Privacy](PRIVACY.md) · [Security](SECURITY.md)

Maily is distributed under the MIT license. Bundled third-party components retain their own licenses and notices.
