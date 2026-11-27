# Security Policy

## Reporting a vulnerability

Please do not open a public GitHub issue for security reports.

Report vulnerabilities privately through [GitHub Private Vulnerability Reporting](https://github.com/slidetab/slidetab/security/advisories/new) or by emailing denis@slidetab.app. Include a description of the issue, steps to reproduce, and the affected version or URL. You will get an acknowledgement within 72 hours and a status update at least every 14 days until it is resolved.

## Scope

- The SlideTab macOS app (`com.slidetab.macos`), including its license, trial, and update-check code
- The `slidetab://` URL scheme handler
- The activation worker at `https://activate.slidetab.app`
- The website and update manifest at `https://slidetab.app`

Out of scope: Stripe checkout pages, third-party services SlideTab links to, and findings that require physical access to an unlocked Mac.

## Disclosure

Coordinated disclosure with a **90-day** window: we ask that you keep details private for 90 days from the first report, or until a fix ships, whichever comes first. We will credit you in the release notes if you wish.

There is **no bug bounty**; this is a one-person project.

## Supported versions

Only the latest release at https://slidetab.app receives security fixes.
