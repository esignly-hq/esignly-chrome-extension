# eSignly Chrome Extension (`v1.1.2`)

Official Manifest V3 Chrome extension for [eSignly](https://www.esignly.com).

## Install
- **Chrome Web Store (1-Click Install — Live):** [Install eSignly — Sign PDFs, Track Agreements & Check Contract Risks](https://chromewebstore.google.com/detail/cnochmnfbjeonledfmimlfbgmkijngpg) (`ID: cnochmnfbjeonledfmimlfbgmkijngpg`)
- **Enterprise / QA Sideload (.zip):** `esignly-chrome-extension-v1.1.2.zip`

## Features (`v1.1.2`)
1. **Auto-Session Live Agreements, Request Details & Zero-Polling Badge:** Automatically syncs on-demand when you open the popup using your logged-in `acc.esignly.com` session, opens an inline **Details** panel for each signing request (live recipient statuses, edit recipient email, cancel, delete for non-completed requests, and completed PDF download), and updates the toolbar badge from live account counts.
2. **Dynamic Multi-Role Quick-Send Reusable Template & API Key Management:** Loads your saved templates and signer roles from `acc.esignly.com`, supports multi-recipient templates + optional sequential signing, sends `Idempotency-Key` headers with structured error reporting, and lets you view, update, or remove your saved API key anytime.
3. **Gmail Inline Attachment Actions (`mail.google.com`):** Adds subtle **Request Signature** and **Sign Free** buttons on PDF/DOCX attachments inside Gmail.
4. **Browser PDF Quick-Sign Banner:** Detects active `.pdf` tabs and offers 1-click **Sign Privately (Free, No Upload)** or **Request Signatures**.
5. **14-Point Local Contract Risk Scanner:** Right-click any highlighted contract text (`Check Contract Risks with eSignly`) or paste in the popup for an instant client-side risk score, plus 1-click upgrade to **AI Contract Intelligence**.
6. **Built-In Plan & Credits Upgrade Hub:** Live plan pill, remaining monthly credit counter, and direct 1-click links to Stripe Checkout upgrades (`?pane=pricing`), AI Contract Intelligence (`?pane=contract-intelligence`), and Billing & Auto Top-Up (`?pane=transactions`).

## Packages
- `esignly-chrome-extension-v1.1.2.zip` — Adds inline **Details** panel on every signing request (status, recipients, edit recipient email, cancel, delete for non-completed requests, completed PDF download) and **API Key Management** (status badge, show/hide, update, and remove) (`ID: cnochmnfbjeonledfmimlfbgmkijngpg`, [Chrome Web Store listing](https://chromewebstore.google.com/detail/cnochmnfbjeonledfmimlfbgmkijngpg)).
- `esignly-chrome-extension-v1.1.1.zip` — Previous Chrome Web Store package.
- `esignly-chrome-extension-v1.1.0.zip` — Initial Chrome Web Store live release.

## Verify
```bash
node --test test/extension.test.mjs
```
