# Security

## Reporting a problem

If you find a security problem in Syllune, please report it privately, not in a public issue:

- use **Report a vulnerability** on this repository's [Security tab](https://github.com/syllune-app/syllune/security/advisories/new), or
- write to hello@syllune.app with "Security" in the subject.

Please include the Syllune version (Settings → About), what you found and the steps to reproduce it. We reply within a week, keep you posted while we fix it, and credit you in the release notes if you like.

## Supported versions

Security fixes go into the newest release. Update to it from [Releases](https://github.com/syllune-app/syllune/releases) or [syllune.app/download](https://syllune.app/download).

## Checking a download

Each release lists the SHA-256 checksum of its installer. Compare it with:

```powershell
Get-FileHash .\Syllune-Setup-<version>-x64.exe
```

Only download Syllune from [syllune.app](https://syllune.app) or this repository's Releases.
