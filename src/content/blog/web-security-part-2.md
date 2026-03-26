---
title: "Web Security 101: Part 2 - Input Is the Root of All Attacks"
description: "Learn why input validation is critical and how to properly handle user data through whitelisting and sanitization."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*FynsV-RMAQJ99TMCRhR9rQ.png"
date: 2026-03-26
series: "Web Security 101"
seriesSlug: "web-security-101"
seriesPart: 2
tags: ["web", "security", "validation", "sanitization"]
readingTime: "5 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/web-security-101-part-2-input-is-the-root-of-all-attacks-7d4e1f0b6634"
---

![Input Is the Root of All Attacks](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*FynsV-RMAQJ99TMCRhR9rQ.png)

In the previous post, we've covered how the web works from a security standpoint, let's dive into the practical side of things. We will discuss about how to handle user data through **validation** and **sanitization.**

## The Pain Point: The Pop-Up

You create a signup form asking for a `username`. A user enters `<script>alert('pwned')</script>`. Your backend saves it to the database. Later, when an admin views the user list, a JavaScript alert pops up on their screen.

This is the fundamental law of web security: If you accept input, you accept risk.

## 1. Whitelist vs. Blacklist

This is where 90% of validation logic fails.

### The Blacklist Approach (Bad)

The Blacklist Approach where you try to block "bad characters."

```javascript
function isValid(input) {
  // "I'll just block the script tag!"
  if (input.includes("<script>")) {
    return false;
  }
  return true;
}
```

_Why it fails:_ Attackers are creative. They won't use `<script>`. They will use:

- `<img src=x onerror=alert(1)>` (No script tag!)
- `<a href="javascript:alert(1)">Click me</a>`

### The Whitelist Approach (Good)

Instead of looking for what is wrong, define exactly what is right and reject everything else.

```javascript
function isValid(input) {
  // Allow ONLY alphanumeric characters, 3-20 chars long
  const strictRegex = /^[a-zA-Z0-9]{3,20}$/;
  return strictRegex.test(input);
}
```

If the input contains a single `<` or space, it fails immediately. You don't need to know every attack vector; you just need to know what a valid username looks like.

## 2. Validate Data Types

JavaScript is loosely typed, which is dangerous. If your API expects a `product_id` (number), an attacker might send a MongoDB query object instead.

**Vulnerable:**

```javascript
// Express.js example
app.post("/delete", (req, res) => {
  // If req.body.id is { $ne: null }, it might delete everything!
  db.products.deleteOne({ id: req.body.id });
});
```

**Secure:**

```javascript
app.post("/delete", (req, res) => {
  const id = req.body.id;

  // Explicit type check
  if (typeof id !== "number") {
    return res.status(400).send("Invalid ID format");
  }

  db.products.deleteOne({ id: id });
});
```

## 3. Length & Size Limits (The Silent Killer)

Validating content isn't enough; you must validate volume. If you allow unlimited string length, an attacker can send a username that is 100MB of text.

```javascript
const maliciousInput = "A".repeat(10000000); // 10MB string
```

If your server tries to Regex match this or hash it for a password, the CPU spikes to 100%, causing a Denial of Service (DoS).

**Fix:** Always check `.length` before doing any processing.

## 4. Validation vs. Sanitization

- **Validation:** Checking if data is valid before accepting it (e.g., "Is this an email?").
- **Sanitization:** Cleaning data before using it (e.g., "Turn `<` into `&lt;` so it doesn't execute as code").

Validate on input, sanitize on output.

## The Mystery Solved: The Admin Pop-Up

Remember the admin who opened the user list and got hit with a JavaScript alert?

That happened because your application treated the "Username" field as a **container for anything**, rather than a **strict data type**. You accepted `<script>alert('pwned')</script>` as a valid name.

**How this knowledge saves you:** If you had applied **Step 2 (Whitelisting)**, this never would have entered your database. You would have had a regex like `/^[a-zA-Z0-9]+$/`. As soon as the attacker typed the first `<` bracket, your validation logic would have said: _"This character is not on the allowed list. Rejected."_

The attack would have died instantly at the front door, and your admin would be safe.
