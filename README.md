# Youfam PWA

A responsive, installable progressive web app prototype for a creator-community platform.

## Run locally

Youfam is a static PWA. No build step or package manager is required.

```bash
python -m http.server 8000
```

Open http://localhost:8000 in your browser. Service worker installation and offline caching require `localhost` or HTTPS (they do not work from a `file://` URL).

## Deploy / import into GitHub

**Recommended (whole project at once):**
1. Download and extract `youfam-pwa.zip`.
2. Install/open GitHub Desktop and choose **File → Add Local Repository** (or **Add an Existing Repository**).
3. Select the extracted `youfam-pwa` folder. If GitHub Desktop says it is not a repository yet, choose **Create a Repository** and use this folder.
4. Publish repository to GitHub.

**GitHub website:** create a repository, then use **Add file → Upload files** and drag the *contents* of the extracted folder into the upload area. GitHub's browser upload does not unpack a ZIP automatically.

## Deploy as a PWA

Publish the project root to any static HTTPS host, such as GitHub Pages, Netlify or Cloudflare Pages. For GitHub Pages, set the source to the repository branch and root folder. Once served over HTTPS, open the site and use your browser's **Install app / Add to Home Screen** action.

## What's in this prototype

- Discover feed with search, category filters and sample creator spaces
- Space detail pages with host profiles, services, membership tiers, events, updates and curated shop
- Community chat and direct-message mockups
- Superchat, paid DM, gifting and booking interaction placeholders
- Create-space flow
- Native-style sponsored placement mockup (clearly labelled as sponsored)
- Responsive desktop and mobile navigation
- Web app manifest, SVG app icon and service worker/offline shell

## Important: prototype, not a live marketplace

All creators, spaces, prices, messages, products and interactions are demo content. Checkout, recurring billing, payouts, commissions, real-time messaging, live video/audio, notifications, file transfer, moderation, identity/age verification, and ad serving are **not connected**. The current create-space and chat interactions are local preview state and do not persist after a reload.

Before accepting payments or launching publicly, add a secure backend, database, authentication, payment provider, creator payout ledger, moderation/reporting, privacy controls, consent and age-gating, and legal review. Use a real ad network's permitted native-ad format and always disclose sponsored content; don't disguise ads as ordinary community posts. For internet file transfer, implement explicit consent, end-to-end encryption, malware scanning/safety limits, abuse reporting, and clear platform fees. Do not handle payment card details directly.

## Suggested production architecture

- Frontend: this PWA, later migrated to a typed framework if desired
- Auth and data: managed auth + PostgreSQL (for example Supabase)
- Realtime: authenticated channels with per-space membership permissions
- Payments: marketplace-capable payment provider with connected accounts and webhooks
- Media: private object storage with signed URLs and access checks
- Calls: WebRTC with a managed signaling/TURN service
- Ads: consent-aware, clearly disclosed native placements
- Moderation: rate limits, block/report, creator controls, audit trails and trust & safety tooling
