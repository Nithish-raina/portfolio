---
title: "Web Security 101: Part 4 - Content Security Policy (CSP)"
description: "Learn how Content Security Policy (CSP) acts as a bouncer to protect your web application against unstoppable scripts and XSS using Nonces."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*0Cqp2nT7T1ABohWrKc2wYQ.png"
date: 2026-03-26
series: "Web Security 101"
seriesSlug: "web-security-101"
seriesPart: 4
tags: ["web", "security", "csp", "xss"]
readingTime: "6 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/web-security-101-part-4-content-security-policy-csp-b807c31150bf"
---

![Content Security Policy (CSP)](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*0Cqp2nT7T1ABohWrKc2wYQ.png)

## The Pain Point: “The Unstoppable Script”

You are a careful developer. You read Part 3. You escaped all your user inputs. You sanitized your database. You felt safe.

Then, a security auditor or a security researcher sends you a critical report: _“I was able to execute malicious JavaScript on your site, even though you sanitized the input.”_

**How?** The attacker didn’t inject code directly. They found a legacy feature on your site that allows users to upload “profile themes.” They uploaded a CSS file that imported a script from `hacker-cdn.com`. Or perhaps they found a vulnerability in a third-party analytics library you trust which allowed the attacker to inject a script onto your site.

The browser saw a request to load a script and, being a helpful assistant, said: _“Oh, a script? I love scripts! I’ll run it immediately.”_ The problem isn’t just bad input; it’s that your browser trusts too much.

## 1. Why Browsers Are Too Trusting

By default, the web is built to be open. If your HTML says `<script src="...">`, the browser downloads and runs it. It doesn't care if that source is `google.com` or `evil-hacker.xyz`. It assumes if the code is on your page, you put it there.

This “Default Allow” policy is what makes XSS so devastating. Once the attacker gets the script tag inside our site, the game is over.

## 2. Enter CSP: The Bouncer

**Content Security Policy (CSP)** is an HTTP response header that acts like a bouncer at a club. It flips the model from “Default Allow” to **“Default Deny.”**

You tell the browser: _“I only trust scripts from **MyDomain.com** and **Stripe.com**. If you see a script from anywhere else — even if it looks valid — kill it.”_

**A Simple Policy:**

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://js.stripe.com
```

**What happens now?**

- `<script src="https://mydomain.com/app.js">` (Hosted on your site) → ALLOWED
- `<script src="https://js.stripe.com/v3/">` (Whitelisted) → ALLOWED
- `<script src="https://evil.com/hack.js">` (Attacker injection) → BLOCKED

The browser sees the evil script, checks its list, sees it’s not on the list, and refuses to execute it. The attack fails, even though the injection succeeded.

## 3. The `Nonce`: Handling Inline Scripts

Sometimes you need to write inline JavaScript (code directly inside `<script>...</script>` tags) for performance or initialization. But CSP hates inline scripts because it can't distinguish between your inline script and an attacker's inline script.

**The Solution: A Cryptographic Ticket (Nonce)** A “nonce” is a “number used once.”

1.  **Server:** Generates a random string (e.g., `abc123_secret`) for every single page load.
2.  **Header:** Sends it in the CSP: `script-src 'nonce-abc123_secret'`
3.  **HTML:** Attaches it to the valid tag: `<script nonce="abc123_secret">doWork()</script>`

**The Attacker’s Problem:** The attacker can inject `<script>alert(1)</script>`, but they cannot guess the random nonce. The browser sees the script, notices the missing or incorrect nonce, and blocks it.

## Deep Dive: The Lifecycle of a Nonce (Request/Response Flow)

To understand why a `nonce` works, we have to look at a single page load in slow motion.

**The Problem:** You want to run this safe inline script: `<script>initMyAnalytics();</script>`

But an attacker wants to run this malicious inline script: `<script>stealCookies();</script>`

To the browser, both look identical: just code inside `<script>` tags.

**The Solution:** The server signs the valid script with a secret handshake (the nonce) that changes every single time you load the page.

### Step 1: The Browser Requests the Page

The user clicks a link to your dashboard.

```http
GET /dashboard HTTP/1.1
Host: bank.com
```

### Step 2: The Server Generates the “Ticket”

Before sending any HTML back, your server (Node, Python, PHP, etc.) generates a cryptographically strong random string.

- **Nonce generated:** `R4nd0m_S3cr3t_K3y_99`
- **Note:** This string MUST be different for every single request. Never reuse it.

### Step 3: The Server Constructs the Response

The server does two things with this nonce:

1.  It puts the nonce in the CSP Header (The Rulebook).
2.  It stamps the nonce onto valid `<script>` tags in the HTML.

**The HTTP Response:**

```html
HTTP/1.1 200 OK Content-Security-Policy: script-src 'nonce-R4nd0m_S3cr3t_K3y_99'

<html>
  <body>
    <script nonce="R4nd0m_S3cr3t_K3y_99">
      initMyAnalytics();
    </script>
    <script>
      stealCookies();
    </script>
  </body>
</html>
```

### Step 4: The Browser Enforces the Law

The browser receives the HTML and the Header. It starts reading from top to bottom.

**Line 1 (The Header):** _“Okay, the `script-src` policy says I can ONLY execute scripts if they have the attribute `nonce` equal to `R4nd0m_S3cr3t_K3y_99`.”_

**Line 5 (Your Script):** _“I see a script tag. Does it have a nonce? Yes. Does it match the header? Yes (`R4nd0m...99`). Okay, **EXECUTE**.”_

**Line 10 (Attacker’s Script):** _“I see another script tag. Does it have a nonce? No. BLOCK.”_ (Console Error: Refused to execute inline script because it violates the following Content Security Policy directive…)

## Why Can’t the Attacker Just Add the Nonce?

You might wonder: _“If the attacker injects `<script>`, why don't they just inject `<script nonce="...">`?”_

Because they can’t predict the future.

1.  The attacker submits their malicious comment/payload to your database days or minutes ago.
2.  The nonce `R4nd0m_S3cr3t_K3y_99` didn't exist back then.
3.  When the victim loads the page now, the server generates a brand new nonce just for this specific second.
4.  The attacker’s stored script is hardcoded. It cannot update itself to match the new random string the server just created.

**Result:** The attacker is always holding an expired ticket.

## Code Example (Node.js/Express)

Here is how this looks in a simplified backend code with templating engine used:

```javascript
const crypto = require("crypto");
app.get("/dashboard", (req, res) => {
  // 1. Generate a random nonce for this request only
  const nonce = crypto.randomBytes(16).toString("base64");
  // 2. Set the Response header
  res.setHeader(
    "Content-Security-Policy",
    `script-src 'self' 'nonce-${nonce}'`,
  );
  // 3. Render the HTML
  // We pass the 'nonce' variable to our template engine (like EJS or Pug)
  res.render("dashboard", { nonce: nonce });
});
```

## The Mystery Solved

Remember the “Unstoppable Script” that ran even after you sanitized inputs?

**How this knowledge saves you:** If you had implemented a strict CSP, the browser would have looked at that external script from `hacker-cdn.com` and said: _"This domain is not on the Guest List."_ It would have blocked the request entirely. The vulnerability might still exist in your code, but the exploit becomes impossible.
