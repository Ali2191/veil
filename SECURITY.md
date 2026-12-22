# Security policy

## Reporting a vulnerability

Please do not post the details of a vulnerability in a public issue.

If this repository's **Security** tab shows **Report a vulnerability**, use that: the report reaches only the maintainer. If it does not, open an issue that says you have a security report for VEIL, without any details, and the maintainer will arrange a private way to send it.

A useful report says what you found, what an attacker gains, the commit you tested and the steps to reproduce it. VEIL is kept by one person, so replies are best effort.

## Supported versions

The latest version on the `main` branch.

## What counts

- a private value that reaches an AI site although VEIL showed it as protected
- a web page that can read the vault or the real values VEIL holds
- any network request made by the extension

The README lists known limits. A name that detection misses is a normal bug: open an issue with invented details.
