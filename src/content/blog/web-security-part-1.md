---
title: "Web Security 101: Part 1 - How the Web Works (The Security Perspective)"
description: "Understand the basics of web security, from the client-server separation to HTTP anatomy and the Same-Origin Policy."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*9ZwnR2S02_AT2MfIo5wadQ.png"
date: 2026-03-26
series: "Web Security 101"
seriesSlug: "web-security-101"
seriesPart: 1
tags: ["web", "security", "http", "fundamentals"]
readingTime: "4 min read"
featured: false
mediumUrl: "https://medium.com/system-weakness/web-security-101-part-1-how-the-web-works-the-security-perspective-1cf7e8202753"
---

![Web Security Basics](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*9ZwnR2S02_AT2MfIo5wadQ.png)

## The Pain Point

Imagine you've built a sleek profile update form. A user logs in, changes their bio, and hits "Save." It works perfectly in development.

Then, a user reports: _"I never touched my settings, but my bio changed to 'HACKED'!"_

You check the logs. You see a legitimate `POST` request to `/update-profile`. The session cookie was valid. The data looked correct. **So, how did the server process a request the user claims they never made?**

To solve this mystery, we have to stop looking at the web as "screens and buttons" and start looking at it as "messages."

## 1. Who Is Talking to Whom?

In web security, we ignore the UI. There are only two actors:

1.  **The Client (Browser):** This is untrusted territory. It is controlled by the user, but it can also be controlled by an attacker or a script running on the user's machine.
2.  **The Server:** This is your castle. It is the only place you have control.

**The Golden Rule:**

> **_"Your UI is not a security boundary."_**

Many developers assume that if they hide a button, the user can't click it. This is false. An attacker doesn't use your React or Vue frontend; they use tools like curl, Postman, or Python scripts to send raw HTTP messages directly to your server, bypassing your UI entirely.

## 2. Anatomy of an HTTP Request

When you click "Save," the browser sends a text message to the server. A real request looks like this:

```http
POST /update-profile HTTP/1.1
Host: api.example.com
Cookie: session_id=abc123_secret_token
Content-Type: application/json

{
  "username": "alice",
  "role": "admin"
}
```

**The Danger Zones:**

- **The URL (`/update-profile`):** Tells the server _what_ we want to do.
- **The Headers (`Cookie`):** This is the VIP pass. If an attacker steals this string (`abc123_secret_token`), they **become** the user. The server cannot tell the difference between the real Alice and a thief holding Alice's ID card.
- **The Body (`{ "role": "admin" }`):** This is where Mass Assignment vulnerabilities happen. If your code blindly accepts everything in the body, a user might add `"role": "admin"` to the JSON, even if your UI didn't provide a field for it.

## 3. The Same-Origin Policy (SOP)

Browsers have a built-in security guard called the Same-Origin Policy. It says: **"A website on `example.com` cannot READ data received from `bank.com`."**

If you visit a malicious site, that site _can_ try to fetch data from your bank. The browser will send the request, and the bank will reply. **However**, the browser sees that the malicious site is not `bank.com` and **blocks the malicious code from reading the response.**

**Crucial Nuance:** SOP prevents reading, but it often does not prevent _sending_. This is why CSRF (Cross-Site Request Forgery) exists which we'll discuss in the upcoming part. As of now understand that an attacker can force your browser to send a request (like "transfer money") blindly, even if they can't see the receipt.

## Developer Takeaway

When writing backend code, never assume:

- "The user came from my login page."
- "The data structure is valid because my frontend validates it."

Assume every request was hand-crafted by a hacker who knows your API better than you do.

## The Mystery Solved

Remember the user who claimed, _"I never clicked that button,"_ even though your logs showed a valid request?

Now that we understand the **Client-Server separation** and **HTTP anatomy**, we know exactly what happened. The logs weren't lying — the request _did_ happen. But because **the UI is not a security boundary**, the user didn't need to click the button for the request to be sent.

**The likely reality:** An attacker likely tricked the user's browser into sending that `POST /update-profile` request in the background (a Cross-Site Request Forgery or CSRF attack), or they stole the session cookie and sent the request themselves using a script.

**How this knowledge saves you:** If you (the developer) didn't understand HTTP, you would have told the user, _"You must have clicked it by mistake."_ But because you know **the server blindly obeys any request with a valid cookie**, you realize you are missing a security mechanism (like a CSRF token or Re-authentication) to prove the _intent_ of the user, not just their identity.
