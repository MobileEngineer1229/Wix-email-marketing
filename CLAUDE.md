# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

A copywriting and email marketing project for **OCC Software (Client: CA)** via PeoplePerHour. Two active email sequences:

| Project | Folder | Audience | Contract |
|---------|--------|----------|----------|
| 3MC B2C Consumer Emails | `3mc-emails/` | UK consumers | £300 — active |
| OCC B2B Solicitor Emails | `occ-b2b-emails/` | UK legal professionals | £300 — prepared |

There is no build system, no tests, and no package manager. All work is static HTML and Markdown files.

---

## Repository Structure

```
Wix/
├── PROJECT-HISTORY-EXPORT.md       ← Full project brief, chat log, contract status
├── 3mc-emails/
│   ├── README.md                   ← 3MC project brief, specs, Wix automation spec
│   ├── 3MC-16-Email-Sequence-DRAFT-v1.md  ← Draft copy (v1)
│   ├── 3MC-PLAIN-TEXT-ALL.md       ← Plain text, copy-paste ready
│   ├── 3MC-HTML-ALL.html           ← Styled HTML templates (V1, 16 emails)
│   ├── 3MC-HTML-V2.html            ← Rewritten HTML templates (V2, psychological escalation)
│   ├── 3MC-WIX-READY-ALL.md        ← Wix copy blocks (Subject / Body / CTA)
│   ├── 3MC-EMAIL-PREVIEW.html      ← Client review page — V1 templates rendered
│   ├── 3MC-EMAIL-PREVIEW-V2.html   ← Client review page — V2 templates rendered
│   └── 3MC-TONE-APPROVAL-EMAILS-1-4.md  ← Tone submission doc for client
└── occ-b2b-emails/
    ├── README.md                   ← OCC B2B brief, T-Model stack, specs
    ├── OCC-B2B-DRAFT-v1.md
    ├── OCC-B2B-PLAIN-TEXT-ALL.md
    ├── OCC-B2B-HTML-ALL.html
    └── OCC-B2B-WIX-READY-ALL.md
```

The `images/` folder contains reference screenshots (1.png–12.png) for visual reference only.

---

## File Roles

**`*-HTML-ALL.html`** — Combined file containing all 16 self-contained email templates, each a full `<!DOCTYPE html>` document, separated by HTML comment section markers. These are copy-pasted individually into Wix's custom HTML email block.

**`*-EMAIL-PREVIEW.html`** — Standalone client review documents. Each email template is stored as a JavaScript template literal and loaded into `<iframe srcdoc>` elements with auto-sizing. Used for client feedback sessions only — not uploaded to Wix.

**`*-WIX-READY-ALL.md`** — Markdown blocks with Subject Line / Body / CTA formatted for direct paste into Wix Email Marketing editor.

---

## 3MC Email Content Rules (apply to every email)

- **Core tagline present in all 16:** `View First. Decide After. No Obligation.`
- **3MC must always be described as:** "a Fintech DIY software platform" — NEVER as a claims company or solicitor firm
- **No em dashes (`—`) or en dashes (`–`)** in V2 copy — replaced with periods, colons, or restructured sentences
- **Word count:** 120–180 words per email
- **One commercial idea per email**; one CTA per email, low pressure

### Compliance footer required on every 3MC email:
```
OCC AI | 3 Minute Claim | www.3minuteclaim.com
3MC is a Fintech DIY software platform. We are not a claims company or solicitor firm.
To unsubscribe from this list, click here: [Unsubscribe]
Sent in compliance with PECR and UK GDPR.
```

### Sender details:
- From name: `OCC AI – 3MC`
- Sender email: `admin@backofficeuk.com`
- CC for testing: `admin@occ-uk.com`

---

## 3MC Key Facts (source: 3minuteclaim.com — use only this source)

| Fact | Value |
|------|-------|
| Platform fee | £10.99 flat, one time, inc. VAT |
| Claims company fee | 30–50% of payout |
| Cost comparison | £2,500 claim: claims co pays £1,600; 3MC keeps £2,489 |
| Product categories | 47 |
| ESP | Estimated Success Percentage — shown before payment |
| EPR | Estimated Payout Range — shown before payment |
| PCP Supreme Court ruling | 1 August 2025 — hidden commissions unlawful |
| FCA PCP redress estimate | £8.2 billion |
| Average PCP payout | ~£700 per agreement |
| FCA complaint pause lifts | 31 May 2026 |
| Total unresolved claims | ~£17 billion/year (FCA 2026 scheme) |
| FOS escalation | One click inside account — direct referral, no paperwork |
| Claim Connect | Consumer auctions claim to competing solicitors — 3MC takes no fee |
| Digital Doorway | Claims >£12k escalated to enterprise solicitor firm — 3MC takes no fee |

---

## V1 vs V2 Emails

**V1** (`3MC-HTML-ALL.html`) — Original sequence. Compliance-focused, informational tone.

**V2** (`3MC-HTML-V2.html`) — Rewritten per client feedback. Psychological escalation sequence:

| # | Theme | Hook |
|---|-------|------|
| 01 | Trust | Ask yourself why the signature comes first |
| 02 | Anger at % Fees | That is £900. Gone. Not to you. |
| 03 | Industry Flaw | The whole industry runs on your ignorance |
| 04 | Multiple Claims | You came here thinking you had one claim |
| 05 | Speed | No call. No rep. No waiting. No contract. |
| 06 | ESP Curiosity | Your Estimated Success Percentage is waiting |
| 07 | EPR Reveal | Before you pay anything, you see a number |
| 08 | PCP Authority | Unlawful. Not open to interpretation. |
| 09 | FCA Urgency | 31 May 2026. Processed in order of submission. |
| 10 | Queue Position | Every day without one is a day further back |
| 11 | Old Agreements | You didn't lose the right when you closed the account |
| 12 | 47 Products | The actual number is 47 |
| 13 | FOS Power | One button. Real authority. |
| 14 | Claim Connect | Solicitors compete for your case |
| 15 | £17 Billion | Your share is in there |
| 16 | Hard Close | The deadline is real. The queue is real. |

---

## HTML Email Template Structure

All email templates use table-based layout (email-safe HTML), inline styles only. The standard structure:

```
Outer table (background: #f2f4f6, full width)
  └── Inner table (max-width: 600px, background: #ffffff, border-radius: 6px)
        ├── Header row (background: #0d1b2a — dark navy)
        │     ├── "OCC AI | 3 Minute Claim" (white, 20px bold)
        │     └── "View First. Decide After. No Obligation." (blue #6b9fca, 12px uppercase)
        ├── Body row (padding: 36px)
        │     └── Paragraphs (color: #1a1a1a, 16px, line-height: 1.7)
        │         Optional: callout boxes, comparison tables, checklists
        │         CTA button (background: #0066cc, border-radius: 4px)
        └── Footer row (background: #f8f9fa, border-top: #e8ecef)
              └── Compliance text (color: #888888, 11px)
```

---

## Preview File Architecture

The `*-EMAIL-PREVIEW.html` files embed all 16 emails for client review without modifying the templates:

- Sticky dark header with version label
- Navigation bar with quick-jump anchor links
- Per-email: label card (badge + theme tag + title + description) + `<iframe>` below
- All 16 email HTML blocks stored as template literals in a JS object: `const emails = { '01': \`...\`, ... }`
- On page load, each iframe receives its email via `frame.srcdoc = emails[num]` and auto-sizes via `contentDocument.documentElement.scrollHeight`

---

## OCC B2B Email Facts (source: occsoftware.com only)

| Fact | Value |
|------|-------|
| Processing speed | 300 seconds per claim (vs 7–10 days manual) |
| T1 Starter | £999/month, 3 users, 8 products |
| T2 Essentials | £1,499/month, 6 users |
| T3 Business | £1,749/month, 8 users |
| T4 Advanced | £1,999/month, 12 users, 33+ products |
| T5 Sovereign Intel | Enterprise, POA, unlimited users |
| Setup fee (all tiers) | £5,995 one-time (includes white-label portal, lifetime upgrades) |
| B2B compliance footer | `OCC AI \| OCC Software \| www.occsoftware.com` + unsubscribe + PECR/UK GDPR |
| B2B sender | From: `OCC AI`, email: `admin@backofficeuk.com` |

---

## Wix Automation Spec (both projects)

- **Entry trigger label:** `Solicitors` (sub-labels: `Solicitors.Aberdeen`, `Solicitors.London`, `Solicitors.Manchester`, all major UK towns)
- **Send schedule:** Sun 8:30am / Mon 7:45am / Wed 12:15pm / Fri 9:00am (UK time, 4 per week)
- **Loop prevention:** "Do not re-enter if contact already active"
- **On completion:** Remove `Solicitors` label, apply completion label (confirm name with client)
- **Suppression:** Standard Wix built-in (unsubscribes, duplicates, bounces)
