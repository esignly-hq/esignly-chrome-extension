# eSignly Chrome Extension (`v1.1.1`)

Official Manifest V3 Chrome extension for [eSignly](https://www.esignly.com).

## Install
- **Chrome Web Store (1-Click Install — Live):** [Install eSignly — Sign PDFs, Track Agreements & Check Contract Risks](https://chromewebstore.google.com/detail/cnochmnfbjeonledfmimlfbgmkijngpg) (`ID: cnochmnfbjeonledfmimlfbgmkijngpg`)
- **Enterprise / QA Sideload (.zip):** `esignly-chrome-extension-v1.1.1.zip`

## Features (`v1.1.1`)
1. **Auto-Session Live Agreements & Zero-Polling Badge:** Automatically syncs on-demand when you open the popup using your logged-in `acc.esignly.com` session (zero API key required, zero background polling overhead at scale), updates the toolbar badge from live account counts, and offers 1-click **Download Signed PDF**, **Remind / Open**, and **Copy Link**.
2. **Dynamic Multi-Role Quick-Send Reusable Template:** Loads your saved templates and signer roles from `acc.esignly.com`, supports multi-recipient templates + optional sequential signing, sends `Idempotency-Key` headers with structured error reporting, or opens directly in your workspace.
3. **Gmail Inline Attachment Actions (`mail.google.com`):** Adds subtle **Request Signature** and **Sign Free** buttons on PDF/DOCX attachments inside Gmail.
4. **Browser PDF Quick-Sign Banner:** Detects active `.pdf` tabs and offers 1-click **Sign Privately (Free, No Upload)** or **Request Signatures**.
5. **14-Point Local Contract Risk Scanner:** Right-click any highlighted contract text (`Check Contract Risks with eSignly`) or paste in the popup for an instant client-side risk score, plus 1-click upgrade to **AI Contract Intelligence**.
6. **Built-In Plan & Credits Upgrade Hub:** Live plan pill, remaining monthly credit counter, and direct 1-click links to Stripe Checkout upgrades (`?pane=pricing`), AI Contract Intelligence (`?pane=contract-intelligence`), and Billing & Auto Top-Up (`?pane=transactions`).

## Packages
- `esignly-chrome-extension-v1.1.1.zip` — Fixes signed-in `/api/v1/account/signing-requests` (`signing_requests.requests`) & `/api/v1/billing/overview` (`billing_overview`) payload unwrapping, adds dynamic multi-role Quick-Send with `Idempotency-Key` + structured `error.message` parsing (`ID: cnochmnfbjeonledfmimlfbgmkijngpg`, [Chrome Web Store listing](https://chromewebstore.google.com/detail/cnochmnfbjeonledfmimlfbgmkijngpg)).
- `esignly-chrome-extension-v1.1.0.zip` — Previous Chrome Web Store live release.
- `esignly-chrome-extension-v1.0.0.zip` — Superseded initial package.

## Verify
```bash
node --test test/extension.test.mjs
```
