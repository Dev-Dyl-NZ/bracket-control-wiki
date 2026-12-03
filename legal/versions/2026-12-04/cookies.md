---
sitemap: false
layout: default
title: Cookie Notice
description: "Understand Bracket Control sign-in cookies, browser storage, optional analytics choices, withdrawal and optional consent-gated measurement."
permalink: /legal/versions/2026-12-04/cookies/
---
# Cookie Notice

**Effective date 4 December 2026** · Version 2026-12-04

Bracket Control is operated by Dev Dyl NZ, a New Zealand sole trader (NZBN 9429054041851). We use browser cookies and session storage for Discord sign-in, account security and tournament navigation.

## Essential application cookies

| Cookie | Purpose | Typical expiry |
| --- | --- | --- |
| `bc_session` | Keeps an authenticated session active after Discord sign-in. | Up to **24 hours** |
| `bc_oauth_state` | Protects and links an OAuth sign-in attempt to the correct browser. | Up to **10 minutes** |

In the reviewed application source both cookies are `HttpOnly` and `SameSite=Lax`, with the `Secure` attribute when running in production mode. The session cookie has path `/`; the OAuth state cookie has path `/api/auth` and is cleared on callback. Signing out ends the application session.

These cookies are for **authentication and security**, not advertising. Preventing them from working can stop Discord login or protected tournament features.

## Other browser storage

The app uses an in-memory CSRF token for signed-in requests. Browser session storage can remember selected server/tournament or interface choices.

The website legal dialog uses `bracket-control.legal.v1` in local storage for an anonymous document-set choice, and session storage for dismissal linked to the current account/anonymous context and document hash. Anonymous browser memory is not proof of identity or a later signed-in account’s acceptance. Clearing site data removes browser memory but does not erase a separately recorded authenticated receipt.

## Optional analytics

Bracket Control uses direct Google Analytics (G-L7N1KSXK79) on the application. It is off until you choose Allow analytics. The app sends page-view events for eligible read-only pages using generalised route labels and a filtered referrer. Account, organiser, registration and other private workspaces are excluded from these events. Browser identifiers may be used and Google may process measurement information outside New Zealand.

Open Analytics preferences to allow, decline or stop future optional collection. Your browser remembers the choice in local storage under `bracket-control.analytics`. Turning analytics off does not recall information already transmitted.

## Discord and hosting providers

Opening Discord sign-in invokes Discord’s own cookie and privacy practices. Cloudflare delivery, security and performance services and Google Fonts operate separately from optional Google Analytics. Provider-generated security and performance storage varies with the browser, configuration and security checks.

Provider-generated security, delivery and performance technologies can vary with configuration and challenges. Browser controls allow inspection/removal of stored data.

## Your choices and contact

Your browser can show, block or delete cookies and site storage. Blocking essential storage may prevent login. Use **Sign out** to end your session.

For more information contact the Privacy Officer — Dev Dyl NZ at **privacy@devdylnz.com** or read the [Privacy Policy](https://docs.devdylnz.com/legal/privacy/) and [Terms of Service](https://docs.devdylnz.com/legal/terms/).
