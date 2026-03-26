---
title: "Web Security 101: Part 5 - Clickjacking & UI Redress"
description: "Learn how clickjacking (UI Redress Attack) works and how to protect your website by preventing framing using X-Frame-Options and CSP."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*WKMfHNm39nWbiS_Bp3VsTA.png"
date: 2026-03-26
series: "Web Security 101"
seriesSlug: "web-security-101"
seriesPart: 5
tags: ["web", "security", "clickjacking", "iframe", "csp"]
readingTime: "3 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/web-security-101-part-5-clickjacking-ui-redress-6dc954c0d00a"
---

![Clickjacking & UI Redress](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*WKMfHNm39nWbiS_Bp3VsTA.png)

## The Pain Point

A user sends you a furious email: _“I was browsing a site to win a free iPhone. I clicked ‘Claim Prize’, and suddenly I got an email saying I deleted my account on YOUR website!”_

You check the logs.

- The request to `/delete-account` came from the user's browser.
- The user was logged in.
- The user did click the mouse.

But the user swears they were looking at `win-iphone.com`, not `yoursite.com`. How can a user click on one site but trigger an action on another?

## 1. What Is Clickjacking?

Clickjacking (UI Redress Attack) is like a two-way mirror. The attacker loads your website inside an `<iframe>` on their malicious site. They then make your website 100% transparent (invisible) and place it on top of a fake button.

**The Visual Lie:**

- **Bottom Layer (Visible):** A button that says “WIN FREE IPHONE”.
- **Top Layer (Invisible):** Your website’s “DELETE ACCOUNT” button, loaded in an iframe.

When the user happily clicks “WIN IPHONE,” they are actually clicking the invisible “DELETE ACCOUNT” button floating right on top of it.

## 2. Why Browsers Allow This

By default, the web is “composable.” Browsers allow any site to embed any other site. This was designed for things like YouTube embeds or Facebook “Like” buttons. The browser has no way of knowing that the user thinks they are clicking a prize button. It only knows the mouse clicked on coordinates (x,y), which happened to be inside the iframe of your site.

## 3. The Fix: “Don’t Frame Me”

You need to tell the browser: **“Do not allow my website to be displayed inside a frame.”**

**The Old Way (Still common):**

```http
X-Frame-Options: DENY
```

or

```http
X-Frame-Options: SAMEORIGIN
```

(Only allow framing if the parent is the same site).

**The Modern Way (CSP):**

```http
Content-Security-Policy: frame-ancestors 'none';
```

This tells the browser: “If `evil.com` tries to put me in an iframe, refuse to load." The attacker's iframe will be blank, and the user will just click on the harmless "Win iPhone" button (and get nothing).

## The Mystery Solved: The Phantom Click

Remember the user who deleted their account while trying to win an iPhone?

**How this knowledge saves you:** The attack relied entirely on visual deception. The user did click the button, but they were tricked into doing so. If you had set `Content-Security-Policy: frame-ancestors 'none'`, the browser would have refused to render your "Delete Account" page inside the attacker's iframe. The attacker's site would have loaded a blank box. The user would have clicked "Win iPhone," nothing would have happened, and their account would be safe.
