---
title: "Part -1 (React2Shell): Understanding a Critical React Server Components Vulnerability"
description: "A step-by-step breakdown of the React2Shell vulnerability, understanding how React Server Components and the Flight protocol were exploited for Remote Code Execution."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*b4YH9WIF7pTHi4CTZc67Ag.png"
date: 2026-03-26
series: "Web Security 101"
seriesSlug: "web-security-101"
seriesPart: 10 # Temporarily 10 to keep it sequentially after 9, adjust if you want a sub-series
tags: ["web", "security", "react", "rsc", "vulnerability"]
readingTime: "7 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/part-1-react2shell-understanding-a-critical-react-server-components-vulnerability-9f087d8e2c19"
---

![React2Shell Vulnerability](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*b4YH9WIF7pTHi4CTZc67Ag.png)

In this article, we’ll first break down the React2Shell vulnerability step by step to understand how the bug worked, and in the second part, we’ll dive into how React fixed the issue and why those fixes actually prevent such attacks.

## What Happened and Why It Matters

A critical vulnerability named **React2Shell** was discovered in **React Server Components (RSC)**. This vulnerability allowed **remote code execution (RCE)** on the server. In simple terms, this meant:

> _An attacker could send a specially crafted request and make the server run their own JavaScript code._

This was serious because React is one of the most widely used frontend libraries, and React Server Components are increasingly used in modern frameworks like Next.js App Router.

The issue was not about developers writing bad application code. It was about how React internally processed incoming data while reconstructing server-rendered components.

This article explains React2Shell from the ground up, assuming you are new to:

- Web requests
- React internals
- Serialization and deserialization
- React Server Components and Flight protocol

We will move slowly, explain every concept with examples, and then walk step-by-step through how the exploit works.

## Prerequisite: Core Concepts You Must Understand

Before we talk about the vulnerability, we must understand some fundamental ideas.

### Client, Server, and HTTP Requests

When you open a website:

1.  Your browser (client) sends an **HTTP request** to a server
2.  The server processes the request
3.  The server sends back a response

Example:

```http
Browser ──GET /page──▶ Server
Browser ◀──HTML/JSON── Server
```

In modern web apps, the response may not be full HTML. It can be structured data that the browser uses to build the UI.

### JavaScript on the Server

JavaScript does not only run in browsers. With **Node.js**, JavaScript also runs on servers.

This means:

- JavaScript code can read environment variables
- It can access files
- It can execute system commands

So, if an attacker manages to run JavaScript on your server, the impact is severe.

### Serialization and Deserialization

Serialization means converting data into a format that can be sent over the network.

Example:

```javascript
const user = { name: "Alice", age: 30 };
const serialized = JSON.stringify(user);
```

The result is a string:

```json
"{\"name\":\"Alice\",\"age\":30}"
```

Deserialization means converting that string back into data.

```javascript
const parsed = JSON.parse(serialized);
```

This process is dangerous if:

- The input is untrusted
- The code assumes the data is safe

React2Shell is fundamentally a deserialization vulnerability.

### Functions and the `Function` Constructor

In JavaScript, code can be created and executed dynamically.

Example:

```javascript
const fn = new Function("console.log(42)");
fn();
```

This runs `console.log(42)`.

If an attacker controls the string passed into `Function`, they control what code runs.

### Promises and Thenables

Before understanding the exploit, we must be very clear about how JavaScript decides something is a Promise.

A Promise is an object representing a future value.

Example of a real Promise:

```javascript
const p = new Promise((resolve) => {
  resolve(10);
});
p.then((value) => console.log(value)); // prints 10
```

JavaScript engines and libraries do not check whether something was created using `new Promise`.

In JavaScript, any object with a `then` method is treated like a Promise.

Example:

```javascript
const fakePromise = {
  then(resolve) {
    resolve("Hello");
  },
};
```

This is called a **thenable**.

What matters is only the presence of a `.then` property.

Example:

```javascript
const fakePromise = {
  then(resolve) {
    resolve("I am not a real promise");
  },
};
Promise.resolve(fakePromise).then(console.log);
// Output: "I am not a real promise"
```

Even though `fakePromise` is just a plain object, JavaScript treats it like a Promise.

React relies on this same behavior internally.

Many libraries, including React, automatically call `.then()` when they see it.

## React Server Components and the Flight Protocol

Before React Server Components, it is important to understand why JSON alone is not enough.

### What Are React Server Components?

React Server Components allow parts of a React app to:

- Run only on the server
- Never ship JavaScript to the browser
- Fetch data securely

Instead of sending HTML or JavaScript bundles, the server sends structured data describing the UI.

### Why JSON Is Not Sufficient

JSON can only represent:

- Strings
- Numbers
- Booleans
- Arrays
- Plain objects

JSON cannot represent:

- Functions
- Promises
- Class instances
- References between objects

Example:

```javascript
JSON.stringify({ fn: () => 1 });
// Result: "{}"
```

The function is lost.

But React Server Components need to transmit:

- References to components
- Promises that suspend rendering

So React cannot rely on JSON.

### When React Flight Enters the Request–Response Flow

In a traditional app:

`Browser → HTTP Request → Server → HTML/JSON → Browser`

With React Server Components:

1.  Browser sends a request
2.  Server runs React Server Components
3.  React produces **Flight data**, not HTML
4.  Flight data streams back to the browser
5.  Browser reconstructs UI using React

Flight exists only during this server rendering phase.

React Server Components cannot use plain JSON because they need to transmit:

- Component references
- Streaming UI updates

So React uses a custom protocol called Flight.

Flight data:

- Is not JSON
- Uses numeric references
- Reconstructs objects on the server and client

Example (simplified):

```text
0:$1
1:{…}
```

This means:

- Entry `0` points to data at reference `1`

## Attacker’s Goal and Thought Process

At this point, the attacker understands three critical facts:

1.  React Flight data is deserialized into live JavaScript objects
2.  React automatically executes `.then()` when it exists
3.  React sometimes constructs functions internally during reconstruction

This combination is dangerous.

The attacker did not randomly create payloads.

Their thinking was:

1.  React deserializes Flight data into objects
2.  React automatically executes `.then()` if it exists
3.  React internally uses `Function()` during certain object reconstructions

So the attacker’s goal became:

> _“Can I make React call `Function()` using data I control?”_

If yes, they get remote code execution.

## How the React2Shell Payload Works (Step-by-Step)

### Entry Point: Starting the Resolution

The payload starts at reference `0`:

```text
0: "$1"
```

This tells React:

_Start processing reference 1_

### Creating a Fake Promise

Reference `1` looks like this (simplified):

```json
{
  "status": "resolved_model",
  "then": "$2:then"
}
```

React sees `then` and assumes this is a Promise-like object.

React internally does:

```javascript
value.then(resolve, reject);
```

This is the first critical mistake.

### Redirecting Execution Using References

Instead of a real function, `then` points to another reference:

```json
"then": "$2:then"
```

This means:

- Go to reference `2`
- Use its `then` property

The attacker is guiding React step by step.

### Using Arrays to Reach Constructors

Reference `2` points to a wrapped array:

```text
2: "$@3"
3: []
```

Why an array?

Because in JavaScript:

```javascript
[].constructor === Array;
Array.constructor === Function;
```

This allows access to the `Function` constructor without writing it directly.

### Triggering Controlled Function Creation

During Flight processing, React reconstructs Blob-like objects using code similar to:

```javascript
new Function(prefix + data);
```

The attacker controls:

```javascript
_prefix: "console.log(7*7+1)//";
```

This results in:

```javascript
Function("console.log(50)//")();
```

At this moment, attacker-controlled JavaScript executes on the server.

## Full Request → Response Flow (Practical View)

1.  Attacker sends HTTP request with Flight payload
2.  Server hands request to React Server Components
3.  React Flight parser deserializes the payload
4.  React encounters a fake Promise (`then`)
5.  React follows references blindly
6.  React constructs a Function
7.  JavaScript executes on the server

No developer code explicitly runs `eval` or `Function`.

## Why This Happened

The vulnerability existed because:

- React trusted deserialized data too much
- Prototype chains were not sufficiently protected

This is a framework-level bug, not an application bug.

## What’s Next

In the next part, we will see how React fixed the issue and why those fixes actually prevent such attacks.
