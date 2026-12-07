---
name: legal-compliance
description: Use when building, launching or reviewing anything the public can reach (website, web app, mobile app, SaaS, marketing email), especially with sign-ups, forms, payments, subscriptions, cookies, analytics, ads or third-party SDKs, or when asked about a privacy policy, terms of service, refund policy, cookie banner, GDPR, UU PDP, COPPA, accessibility or avoiding being sued. Not for Tailscale-only, localhost or owner-only tools.
---

# Legal compliance

## Gate: read this first

Can people other than the owner reach this over the public internet (public domain, Cloudflare Tunnel, app store, marketing email)?

- **No** (Tailscale-only, localhost, owner-only, or no user-facing change): stop here. None of this applies. Add nothing and do not mention it.
- **Yes**: continue. A private tool being opened to the public counts as yes.
- **A change to a product that is already public**: check only the rows that change touches.

## What applies

Work out each condition from the code, not the brief. Apply a row only when its condition is true.

| Condition | Required |
|---|---|
| Public at all | Contact line, plus legal name and address if selling. Alt text on meaningful images. Text contrast 4.5:1 (3:1 for large text and UI controls). Every action works by keyboard with visible focus. Licence on file for each font and image (no images taken from search results, no character or fan art without the rightsholder's terms). No dark patterns. No fake or self-written reviews. No claim the evidence does not support, including user counts. |
| Collects personal data | Privacy policy. Only fields with a named use. Unticked consent boxes, one per purpose. A way to request data deletion that really deletes. |
| Loads third-party scripts, SDKs or embeds (CDN fonts count) | Audit each: what it collects, where it sends it, whether it is needed. Remove the unneeded and name the rest in the privacy policy. |
| Non-essential cookies or trackers | Cookie policy. Consent banner with reject as easy as accept. Scripts load only after consent. Strictly necessary cookies alone need no banner. |
| Accounts, user content or paid plans | Terms of service. |
| Takes money | Refund policy. Full price with all fees before payment. Auto-renewal and trial terms beside the pay button. Cancelling as easy as signing up. |
| Sends marketing email | Working unsubscribe link in every message. |
| Aimed at children, or they are known to use it | Age gate and parental consent before collecting their data. |

## Writing policies

Policies state what the code really does. List the data, vendors, cookies and retention from the code, not from a template. If a fact is missing (legal name, address, refund terms), ask the owner or flag it in your report. Never invent one. Link the pages from the footer and from sign-up and checkout.

## Reporting

Say which rows applied and what was done, then name the skipped rows with their reason in one line. For jurisdiction rules read `reference.md`. This is a checklist, not legal advice: tell the owner when something needs a lawyer.
