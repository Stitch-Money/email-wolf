# Email Wolf — Privacy Policy

_Last updated: 8 December 2026_

Email Wolf is an internal Chrome extension built and operated by the Stitch
security team for Stitch employees. It helps you decide whether a Gmail message
you are reading is safe, risky, or just noise.

## What Email Wolf does

When you open a message in Gmail, Email Wolf reads that message — including its
raw "Show original" headers — and checks it for phishing and spam signals
(sender authentication such as SPF/DKIM/DMARC, reply-to mismatches, risky or
look-alike links, and invisible-Unicode tricks). It then shows a
**Safe / Danger / Noise** banner above the message and outlines risky links.

The analysis runs on Stitch's internal API (`triage-api.stitchsecurity.net`),
which sits behind Stitch single sign-on.

## What data is processed

- **The message you are viewing.** When you open a Gmail message, its content
  and headers are sent over HTTPS to Stitch's internal analysis API to compute
  the verdict. This happens only for messages you actually open; Email Wolf does
  not read your mailbox in the background and does not access messages you have
  not opened.
- **Local settings.** Your preferences (backend URL), your per-sender ignore
  list, a short-lived cache of recent verdicts, and your signed-in state are
  stored locally in the browser using Chrome storage.
- **"Report issue" feedback (only if you use it).** If you report an incorrect
  verdict, Email Wolf sends a summary of the result — the verdict, your optional
  comment, the sender address, and the extension version — to the Stitch
  security team.

## What Email Wolf does **not** do

- It does **not** sell or share your data with any third party.
- It does **not** use your data for advertising, profiling, tracking, or
  creditworthiness.
- It contains no third-party analytics and runs no remote code — all logic ships
  inside the extension package.
- Message content and reports are only ever sent to Stitch's own infrastructure.

## Who can see the data

Message analysis is transient and used only to produce the on-screen verdict.
"Report issue" submissions are visible to the Stitch security team and are
retained only to improve the detection rules. All Stitch infrastructure
involved runs in Stitch's own cloud environment.

## Contact

Questions about this policy or about Email Wolf: contact the Stitch security
team at security@stitch.money.
