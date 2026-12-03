# Security policy

Squirrel handles people's screenshots, so we take security reports seriously.

## Reporting a vulnerability

Please **don't open a public issue**. Report it privately instead, using GitHub's private vulnerability reporting for the affected repository:

- App: [report a vulnerability in squirrel](https://github.com/SquirrelScreenshot/squirrel/security/advisories/new)
- Server: [report a vulnerability in squirrel-server](https://github.com/SquirrelScreenshot/squirrel-server/security/advisories/new)
- Website: [report a vulnerability in website](https://github.com/SquirrelScreenshot/website/security/advisories/new)

Include what an attacker could do, the steps to reproduce it, and the version you tested. We'll acknowledge your report, keep you updated while we fix it, and credit you in the advisory if you'd like.

## Supported versions

Only the latest release of the app and the latest server image get security fixes.

## Especially interesting to us

- Reading, guessing or deleting someone else's upload without its link or delete token
- Getting the server to store or serve anything other than a cleaned PNG
- Anything that makes the app send a screenshot somewhere the user didn't configure, or without HTTPS
