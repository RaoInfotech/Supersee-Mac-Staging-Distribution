# SuperSee for macOS (Staging)

This repository publishes SuperSee macOS installers and auto-update packages for the **staging** agent.

It is separate from:

- Windows staging: `RaoInfotech/Supersee-Staging-Distribution`
- Mac production: `RaoInfotech/Supersee-Mac-Distribution`

The staging Mac agent checks this URL:

```text
https://api.github.com/repos/RaoInfotech/Supersee-Mac-Staging-Distribution/releases/latest
```

## Install

1. Open the latest [Releases](https://github.com/RaoInfotech/Supersee-Mac-Staging-Distribution/releases) page.
2. Download `SuperSee-Staging-<version>.dmg`.
3. Open the disk image and drag **SuperSee_Staging** into **Applications**.
4. Launch the staging app and grant Screen Recording, Accessibility, and Camera when macOS asks.

Staging builds can sit next to a production SuperSee install. Do not publish a staging package on the production Mac repo.

## Release assets

Each staging release uses tag `<version>` (example: `5.1.15`) and release name `v<version>`. Do not mark the release as a prerelease, or `/releases/latest` will skip it.

Upload:

| Asset | Purpose |
|---|---|
| `SuperSee-Staging-<version>.dmg` | First install. App plus Applications shortcut. |
| `SuperSee-Staging-<version>.zip` | Signed `SuperSee_Staging.app` for the in-app updater. |
| `SHA256SUMS.txt` | SHA-256 hashes of the DMG and zip. |

## System requirements

- macOS 13 or later
- Apple silicon
- Internet access to the staging SuperSee backend

## Support

This feed is for QA and internal staging only.
