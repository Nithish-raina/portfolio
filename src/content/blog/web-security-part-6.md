---
title: "Web Security 101: Part 6 - CSRF (Cross-Site Request Forgery)"
description: "Learn how Cross-Site Request Forgery (CSRF) exploits browser cookies and how to defend against it using CSRF tokens and SameSite cookies."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*ExydCg8NEwkdMerL2Uk8Ew.png"
date: 2026-03-26
series: "Web Security 101"
seriesSlug: "web-security-101"
seriesPart: 6
tags: ["web", "security", "csrf", "cookies"]
readingTime: "4 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/web-security-101-part-6-csrf-cross-site-request-forgery-722616f585f5"
---

![CSRF (Cross-Site Request Forgery)](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*ExydCg8NEwkdMerL2Uk8Ew.png)

## The Pain Point: “The Drive-By Transfer”

A user logs into their bank account (`bank.com`) in Tab A. They open a new tab (Tab B) to browse a forum. They open a thread titled "Funny Cat Pictures." Suddenly, their phone buzzes: "You have transferred $1,000 to Attacker Joe."

They never entered a password. They never clicked a “Transfer” button. They just looked at a cat picture. How did the forum tab authorize a transaction on the bank tab?

## 1. The Root Cause

This happens because browsers are helpful. When you log in to `bank.com`, the server gives your browser a Session Cookie. Whenever your browser sends a request to `bank.com`, it automatically attaches that cookie so you don't have to login for every single click.

**The flaw:** The browser attaches that cookie regardless of where the request started. If `evil-forum.com` forces your browser to send a request to `bank.com`, the browser dutifully says: "Oh, a request for Bank.com? I have a cookie for that! Here you go!"

## 2. How the Attack Works

The “Funny Cat Picture” wasn’t a picture. It was this HTML hidden in the forum post:

```html
<form action="https://bank.com/transfer" method="POST">
  <input type="hidden" name="to" value="AttackerJoe" />
  <input type="hidden" name="amount" value="1000" />
</form>
<script>
  // Submit the form automatically as soon as the page loads
  document.forms[0].submit();
</script>
```

Your browser executes this. It sends a `POST` to your bank. It sees `bank.com` and attaches your session cookie. The bank sees a valid request with a valid cookie and transfers the money.

## 3. The Defense: CSRF Tokens (The Secret Handshake)

To stop this, we need a way to prove that the request came from the bank’s real website, not a hidden form on `evil-forum.com`.

**The Solution:** When your server renders the transfer form, it includes a random, secret code (a CSRF Token) in a hidden field.

```html
<form action="/transfer" method="POST">
  <input type="hidden" name="csrf_token" value="R4nd0m_S3cr3t_K3y" />
  ...
</form>
```

When the user submits, the server checks: _“Does the token in the form match the one I have in my database?”_

**Why this stops the attacker:**

The attacker can forge the request, but they cannot read the hidden token because of the Same-Origin Policy (Part 1). They can’t see your screen to copy the code. So, their forged request sends the cookie, but misses the token. The server rejects it.

## 4. Defense Layer 2: SameSite Cookies

Modern browsers (and developers) have a new superpower: `SameSite` cookie attributes.

```http
Set-Cookie: session_id=abc123; SameSite=Strict;
```

This tells the browser: “Only attach this cookie if the user is currently ON my site. If the request comes from an external link (like a forum), DO NOT send the cookie.”

## The Mystery Solved: The Drive-By Transfer

Remember the user who lost $1,000 looking at cat pictures?

**How this knowledge saves you:** The attack worked because the server relied only on the Cookie to verify identity. If you had implemented CSRF Tokens, the attacker’s request would have failed because they couldn’t guess the secret code. If you had set SameSite=Strict, the browser would have refused to send the cookie because the request originated from the forum, not the bank. The transfer would be blocked, and the money would stay safe.
