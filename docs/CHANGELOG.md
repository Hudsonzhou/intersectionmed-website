# Changelog

## 2026-12-03 - Email-only contact channels

- Remove WhatsApp links, QR section, metadata references and click handler across
  all 32 generated pages. Replace shared contact CTAs with the company email.
- Remove unused QR styling and asset; archive the asset outside the website repo.
- Preserve the existing inquiry form, email fallback, map and response-time copy.
- Remove the entire QR sidebar section so remaining sections flow without a gap.
- Update the generator and add a regression check against retired contact links.
- Static site validation, JavaScript syntax and analytics tests passed. No real
  inquiry sent, no production deployment, and no claim of email delivery testing.

## 2026-10-27 - Contact source hotfix

- Add FormSubmit's documented `_url` fallback with the fixed canonical Contact
  URL. The detached-tab request has no Referer even from an HTTP source; this
  missing-source case was not covered by the initial simulated provider tests.
- Reject JavaScript-enhanced submissions from `file:` previews, show an online
  Contact link, and retain fields without transferring them in URLs.
- Bump shared asset version so the corrected script is not hidden by an old cache.
- Keep CAPTCHA and the unverified-success boundary. After separate owner approval,
  one synthetic request was submitted from the production Contact page with a
  browser-only `_url` addition. FormSubmit displayed its success confirmation;
  the owner confirmed the test email arrived. No deploy or automatic retry.

## 2026-10-27 - P0 local implementation

- Clarify homepage coordination scope, improve first-screen inquiry/WhatsApp CTAs,
  retain visit imagery and add concise support/why-us sections and FAQ.
- Add persistent mobile header inquiry access without a floating chat widget.
- Preserve native FormSubmit CAPTCHA while adding local validation, pending status,
  duplicate handoff protection, offline/tab errors and explicit same-tab recovery.
- Adopt requested channel/attempt/error event names. Do not emit an unverifiable
  `contact_form_success`; owner approved this remaining integration gap.
- Centralize the existing GA4 ID without duplicate loaders; suppress loading on
  previews and under DNT/GPC, and sanitize configured URL/referrer values.
- Strengthen static SEO/asset/analytics checks and add offline analytics unit tests.
- Keep 32 page URLs, contact details, map, QR, country search and provider CAPTCHA.
- Add SITE_AUDIT and implementation handover. No deploy, push, DNS/hosting changes,
  real form submission, invented medical proof, prices or partnerships.
