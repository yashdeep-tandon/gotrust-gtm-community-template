# GoTrust CMP — GTM Community Template

> **Looking for install instructions to give a customer?** See
> [INSTALLATION-GUIDE.md](./INSTALLATION-GUIDE.md) — the complete, client-facing,
> step-by-step walkthrough (mirrors the dashboard's Consent Code step, adapted for GTM).
> This README is the engineering-facing doc: what the template is, why it's built this
> way, and how to build/test/submit it to the gallery.

A Google Tag Manager (GTM) Tag template that (1) sets the Google Consent Mode
default-denied baseline via GTM's dedicated `setDefaultConsentState` template API on the
**Consent Initialization - All Pages** trigger, then (2) loads the existing GoTrust CMP
bundle and mounts the consent banner. This exists specifically to satisfy the Google CMP
Partner Program application requirement: _"If your GTM template is not published on the
community template gallery, we can NOT proceed forward with your application."_

## Why this design

Rather than reimplementing consent logic inside the GTM sandbox, the template is a thin
loader: it sets a safe default baseline immediately (defense-in-depth, in case script
injection is delayed), then defers to the already-built, already-certified-for-TCF GoTrust
bundle (`gotrust-consent-shim.js` + `cookie-banner.bundle.js`) for everything else —
returning-visitor consent restoration, the actual banner UI, TCF/AC-string generation, and
pushing `gtag('consent','update',...)` updates. GTM observes those updates natively because
they land on the same `dataLayer` GTM manages. This mirrors how other certified CMPs
(Cookiebot, OneTrust, etc.) structure their own gallery templates.

## Multi-tenant / on-prem hosting

GoTrust runs both a shared SaaS deployment and per-client on-prem/self-hosted deployments.
That flexibility applies differently to the two base-URL fields, because of a real GTM
constraint discovered while testing this template: the `inject_script` permission requires
a concrete, declared host at template-authoring time — a fully-wildcarded host (e.g.
`https://*/file.js`) is rejected outright by the Template Editor ("must specify both a host
and path pattern"). It is not possible for a permission to say "any host, but only this
filename."

- **`environment`** (GoTrust platform base URL) has no fixed default and is a required
  top-level field, validated only as a well-formed `https://` URL. This field is only ever
  passed as a config string into `CookieBanner.init()` — this template's own sandboxed JS
  never fetches it directly — so it isn't gated by any GTM permission and stays fully
  flexible per on-prem deployment.
- **`bundleUrl`** stays configurable (Advanced group), defaulting to the shared SaaS CDN
  (`https://cdn.gotrust.tech/gotrust-client`). Unlike `environment`, this one **is** gated:
  the `inject_script` permission is scoped to
  `https://cdn.gotrust.tech/gotrust-client/*`. On-prem clients who self-host the JS bundle
  itself (not just the backend API) on a genuinely different domain cannot use this
  gallery-submitted template as-is — that would need either a separately maintained
  (non-gallery) template variant naming their specific domain, or serving the bundle
  through a GoTrust-controlled domain pattern that could be added here as an additional
  wildcarded entry (e.g. a dedicated subdomain-per-tenant convention under a domain GoTrust
  controls).

## Fields

| Field                                                                   | Required                | Default                                   | Notes                                                                                                                                                  |
| ----------------------------------------------------------------------- | ----------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| GoTrust Domain ID (`domainId`)                                          | Yes                     | —                                         | The tenant's `domain_id` / `domain_public_id` from the GoTrust dashboard                                                                               |
| Registered Site URL (`domainUrl`)                                       | Yes                     | —                                         | The site URL registered in GoTrust; validated as `http(s)://`                                                                                          |
| GoTrust Platform Base URL (`environment`)                               | Yes                     | —                                         | No fixed default (see Multi-tenant/on-prem above); validated as `https://`                                                                             |
| Consent Mode Type (`consentModeType`)                                   | No                      | `advanced`                                | Only controls `wait_for_update` timing — does not itself block any tag from firing (see field help text)                                               |
| Debug Mode (`debugMode`)                                                | No                      | off                                       | Verbose console logging. Errors are always reported to `dataLayer` regardless of this setting                                                          |
| Wait For Update (ms) (`waitForUpdateMs`) — _Advanced group_             | No (Advanced mode only) | `500`                                     | Falls back to `500` if blank/invalid                                                                                                                   |
| GoTrust CDN Bundle Base URL (`bundleUrl`) — _Advanced group_            | No                      | `https://cdn.gotrust.tech/gotrust-client` | Only change for self-hosted/on-prem bundle hosting; validated as `https://`                                                                            |
| Banner Mount Selector (`mountSelector`) — _Advanced group_              | No                      | `#gotrust-cookie-banner`                  | If not found on the page, the SDK now falls back to `document.body` automatically (see SDK change below) — no HTML edit required for a default install |
| Restrict Default-Denied State To Regions (`regions`) — _Advanced group_ | No                      | _(empty = all regions)_                   | Comma-separated 2-letter codes. Left empty by design so the template works for Google's international audit reviewers out of the box                   |

## Companion SDK change

`src/bundle-entry/cookie-banner-entry.tsx` was updated so `CookieBanner.init()` falls back
to creating and appending its own container to `document.body` when the configured mount
selector isn't found on the page, instead of failing silently. This removes the previous
"you must add a `<div>`" install requirement for GTM-only installs, while staying backward
compatible (existing embeds that already have the container element are unaffected — the
fallback only triggers when the selector is missing).

## What I could and couldn't verify

I don't have a live GTM account in this environment. The first hand-written version of
this file failed to import — GTM reported `Invalid YAML format for content in section:
___TESTS___`, which revealed that `___TESTS___` is parsed as YAML (a `scenarios:` list of
`name`/`code` entries plus an optional shared `setup:` block), not raw JavaScript like the
Sandboxed JS section. That import attempt also surfaced that `"CONSENT"` isn't a valid
`___INFO___` category value, and that the original `___WEB_PERMISSIONS___` `access_consent`
block used the wrong internal shape.

Rather than guess again, all three were corrected against **two real, published, working
`.tpl` files** fetched directly: Didomi's actual GTM CMP template
(`github.com/didomi/gtm-template`) — a near-exact analog to this one — and Google's own
`firestore-value-template.tpl`
(`github.com/google-marketing-solutions/gps_soteria`). Current confidence:

- Sandboxed JS API calls (`setDefaultConsentState`, `injectScript`, `queryPermission`,
  `callInWindow`, `copyFromWindow`, `setInWindow`, `createQueue`, `getType`) — high
  confidence, matches Google's docs and both reference templates.
- `___TEMPLATE_PARAMETERS___` field JSON — high confidence, unchanged since the field types
  used (TEXT, SELECT, CHECKBOX, GROUP, enabling conditions, REGEX/NON_EMPTY/POSITIVE_NUMBER)
  weren't implicated by the import error.
- `___WEB_PERMISSIONS___` — `access_consent` rewritten to match Didomi's exact structure
  (each consent type as a `{consentType, read, write}` map, including `wait_for_update` as
  its own entry; no separate `accessType` param). `inject_script` and `access_globals` were
  already structurally consistent with Didomi's real file and weren't changed.
- `___TESTS___` — rewritten as YAML (`scenarios:` + `setup:`), verified against real
  reference files and confirmed to parse with `js-yaml`.
- `___INFO___` `categories` — corrected from the invalid `"CONSENT"` to `["PERSONALIZATION",
"TAG_MANAGEMENT"]`, the same two categories Didomi's approved template uses.

Still worth treating as **not fully proven** until it actually imports clean end-to-end:
this file has not yet completed a successful import, so re-verify against whatever error
(if any) comes back next, and let the Template Editor's Permissions-tab auto-detect have
the final word over the hand-written JSON either way.

## Activation runbook (needs your GTM/Google/GitHub accounts — I can't do these steps)

1. Open GTM → Templates → New → paste/import `gotrust-cmp.tpl`.
2. Check the **Permissions** tab — confirm it auto-detected `access_consent`,
   `inject_script`, `access_globals` correctly; adjust if needed. Treat this as replacing
   the hand-written `___WEB_PERMISSIONS___` block, not just double-checking it.
3. Check the **Testing** tab — fix any syntax it flags in `___TESTS___`; the goal is that
   all twelve scenarios described in the test names pass, not that the exact code survives
   unedited.
4. On the **Info** tab, confirm the info fields, then check "Agree to the Community
   Template Gallery Terms of Service".
5. Confirm/update the `environment` and `bundleUrl` default values for production.
6. Create a tag from this template on your test container. **Set its trigger to
   "Consent Initialization - All Pages" with the highest firing priority** — this can't be
   enforced by the template itself and is required for correct behavior.
7. Run GTM **Preview mode** against the real test site and confirm: the banner mounts
   (with and without a pre-existing `#gotrust-cookie-banner` element, to exercise the new
   `document.body` fallback), `dataLayer`/`gtag` consent defaults and updates fire
   correctly, and behavior matches for visitors from multiple regions (not just the EEA).
8. Confirm the `gotrust_template_error` dataLayer event fires as expected by forcing a
   failure (e.g. temporarily wrong `bundleUrl`) and checking the dataLayer in Preview mode.
9. Export the final `.tpl` from the Template Editor (this may differ slightly from the
   version in this repo due to GTM's own formatting) and recompute its SHA-256
   (`shasum -a 256 gotrust-cmp.tpl`), updating `metadata.yaml`.
10. Create a **new, dedicated GitHub repository** containing only `template.tpl` (renamed
    from the exported file), `metadata.yaml`, `LICENSE`, and this `README.md` at the repo
    root — Google allows only one `template.tpl` per repo.
11. Go to `tagmanager.google.com/gallery` → menu → "Submit Template" → provide the repo
    URL. Google states updates typically propagate to the gallery within 2-3 days.
12. Once listed, use the gallery link as the answer to the Google CMP Partner Program
    form's "Link to your GTM template in the community template gallery" question.
