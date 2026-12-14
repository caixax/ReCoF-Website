---
title: Verifying downloads
nav: Verifying downloads
description: Check that a ReCoF download is the file we published, with SHA256SUMS and its PGP signature.
---

The [ReCoF Launcher](/docs/install/) checks everything it downloads by itself: each release has a manifest signed with the launcher's key, and the launcher compares every file against it before it installs anything. This page is for anyone who downloads a zip by hand, or the launcher itself.

## What a release has

Every release of ReCoF, the launcher, ReCoF Server and the autosplitter has two extra files:

- **`SHA256SUMS`**: the SHA-256 hash of each file in the release.
- **`SHA256SUMS.asc`**: a PGP signature of that list, made with the ReCoF release key.

If the signature is good, the list is the one we published, and a file whose hash matches the list is the file we published.

## The release key

- **Name:** `ReCoF releases (caixax)`
- **Type:** Ed25519, signing only
- **Fingerprint:** `AAA8 6952 0011 4022 91AE  6B18 2531 3F84 3590 FF2A`
- **Download:** [recof-release-key.asc](/recof-release-key.asc), also [RELEASE-KEY.asc](https://github.com/caixax/ReCoF/blob/main/RELEASE-KEY.asc) in the ReCoF repository

The key is published in both places so you can check that they match.

## On Linux

Download the release files you want plus `SHA256SUMS` and `SHA256SUMS.asc` into one folder, then:

```
curl -fsSLO https://recof.dev/recof-release-key.asc
gpg --import recof-release-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

You want `Good signature from "ReCoF releases (caixax)"`, then `OK` next to each file you downloaded. gpg also warns that the key "is not certified with a trusted signature". That only means you haven't signed the key yourself, and it's expected.

## On Windows

You need gpg. [Gpg4win](https://www.gpg4win.org/) installs it, and [Git for Windows](https://git-scm.com/download/win) includes it in Git Bash, where the Linux commands above work as they are.

With Gpg4win, in a terminal opened in the download folder:

```
gpg --import recof-release-key.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

Then compare each file's hash with its line in `SHA256SUMS`. In PowerShell:

```
Get-FileHash .\ReCoF-v0.2.5.zip
```

The `Hash` it prints must equal that file's line in `SHA256SUMS` (the case of the letters doesn't matter).

## If something doesn't match

- **`BAD signature`**: the list was changed after it was signed. Don't use the files.
- **`FAILED`** next to a file, or a different hash: that file isn't the one we published, or the download broke. Download it again from the release page on GitHub.

Either way, tell us on the [Discord](https://discord.gg/m63drEUJ4v).

The first releases with these files are ReCoF 0.2.5, the launcher 1.1.1, ReCoF Server 0.1.0 and the autosplitter 0.1.0. Older releases have none; the launcher still checks the ReCoF releases it installs with their signed manifest.
