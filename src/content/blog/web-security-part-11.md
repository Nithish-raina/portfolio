---
title: "Part-2 (React2Shell): Understanding a Critical React Server Components Vulnerability"
description: "An in-depth look at how React mitigated the React2Shell vulnerability by fixing prototype chain trust, rejecting untrusted thenables, and hardening dynamic function construction."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*b4YH9WIF7pTHi4CTZc67Ag.png"
date: 2026-03-26
series: "Web Security 101"
seriesSlug: "web-security-101"
seriesPart: 11
tags: ["web", "security", "react", "rsc", "vulnerability"]
readingTime: "5 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/part-2-react2shell-understanding-a-critical-react-server-components-vulnerability-4bd94d04ebbb"
---

![React2Shell Vulnerability](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*b4YH9WIF7pTHi4CTZc67Ag.png)

In the [previous part](https://medium.com/@nithishraina0323/part-1-react2shell-understanding-a-critical-react-server-components-vulnerability-9f087d8e2c19), we’ve understood about the vulnerability and it’s impact, now let’s see how React fixed the vulnerability and how it prevented such attack.

## Using `hasOwnProperty` Instead of Trusting the Prototype Chain

### The Problem

In JavaScript, objects inherit properties from their prototype.

Example:

```javascript
const obj = {};
console.log(obj.toString); // exists even though we never defined it
```

Previously, React checked for promise-like behavior like this:

```javascript
if (value.then) {
  value.then(resolve, reject);
}
```

This is dangerous because `then` could come from:

- The object itself
- Its prototype
- A manipulated prototype chain

Attackers exploited this by crafting objects whose prototypes exposed dangerous behavior.

### The Fix

React now checks ownership explicitly:

```javascript
Object.prototype.hasOwnProperty.call(value, "then");
```

This ensures:

- Only properties directly defined on the object are trusted
- Inherited or injected prototype properties are ignored

This blocks prototype-based attacks immediately.

## Rejecting Untrusted Thenables Early

### The Problem

React assumed that any object with a `then` property was a legitimate Promise.

Example:

```javascript
const fakePromise = {
  then(resolve) {
    console.log("Executed during render");
    resolve();
  },
};
```

Even though this is not a real Promise, React would call `then` automatically.

This allowed attackers to inject logic into React’s async rendering flow.

### The Fix

React now:

- Verifies that the value is an internally created Promise-like object
- Rejects arbitrary objects that only _look_ like Promises

This breaks the attacker’s ability to hijack React’s control flow.

## Hardening Blob and Dynamic Function Construction

### The Problem

During Flight deserialization, React reconstructed special objects using dynamic function creation:

```javascript
new Function(codeString);
```

If `codeString` was influenced by deserialized input, attacker-controlled JavaScript could execute.

This was the final step that enabled remote code execution.

### The Fix

React changed this logic to:

- Strictly separate executable logic from serialized data
- Ensure user-controlled values never reach `Function`

Now, deserialized data can no longer turn into executable code.

## Why These Fixes Work Together

React2Shell was not caused by one bug.

It required a chain of unsafe assumptions:

- Trusting prototypes
- Accepting fake Promises
- Executing dynamic code
- Blindly following references

Each fix blocks one link in that chain. Together, they fully eliminate the exploit.

## What Developers Should Learn from React2Shell

### Deserialization Is a Medium Security Boundary

Any time network data becomes live objects, strict validation is required.

### Avoid Dynamic Code Execution

Avoid using:

```javascript
eval();
new Function();
```

Unless absolutely necessary and fully isolated in a sandboxed environment.

### Keep Frameworks Updated

Framework-level vulnerabilities cannot be fixed in application code.

Regular updates are critical.

## Final Takeaway

React2Shell shows how powerful abstractions can amplify small trust mistakes.

Staying informed is as important as writing clean code.
