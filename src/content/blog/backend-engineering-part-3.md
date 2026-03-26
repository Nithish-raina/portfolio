---
title: "What Your Network Tab Reveals: HTTP/1.1, HTTP/2, and HTTP/3 in Action"
description: "Learn about Head-of-Line (HOL) blocking and how the web evolved from HTTP/1.1 to HTTP/2 and HTTP/3 to fix it."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*yuKZ4-dirK3B8qFh4IcD8w.png"
date: 2026-03-26
series: "Backend Engineering"
seriesSlug: "backend-engineering"
seriesPart: 3
tags: ["backend", "networking", "http", "performance"]
readingTime: "4 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/what-your-network-tab-reveals-http-1-1-http-2-and-http-3-in-action-e6cd64f799f9"
---

![HTTP Protocols](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*yuKZ4-dirK3B8qFh4IcD8w.png)

Have you ever opened **DevTools → Network tab** in your browser and looked at the **Protocol** column? Sometimes you'll see `http/1.1`, sometimes `h2` (HTTP/2), and on modern sites you might even spot `h3`.

Now, if you slide your eyes over to the **Waterfall column**, you'll notice how resources load — some wait for others, some fly in parallel, and sometimes the whole page feels stuck waiting for just one large file.

That pattern you're seeing isn't random. It's actually the story of **Head-of-Line (HOL) blocking** and how the web evolved from **HTTP/1.1 → HTTP/2 → HTTP/3** to fix it.

Next time you open **Chrome DevTools → Network tab**, take a closer look at two columns:

- **Protocol** → shows whether the request went over `http/1.1`, `h2` (HTTP/2), or `h3` (HTTP/3).
- **Connection** → shows the **connection ID** used for that request. All requests sharing the same ID are sent over the same TCP connection.

This isn't just trivia. Understanding it is **crucial for backend engineers**.

Imagine this:

You're running an e-commerce app. Suddenly, users complain that checkout feels sluggish. Your servers aren't overloaded, and your APIs respond quickly. After digging into DevTools, you notice that a **large product image request on HTTP/1.1** is blocking other smaller API requests on the same connection (HOL blocking). Once you enabled HTTP/2 with multiplexing on your load balancer, the issue disappeared.

Knowing the **protocol** and **connection behavior** can mean the difference between hours of blind debugging vs. quickly identifying a protocol-level bottleneck.

Let's take a journey through this problem and its solutions step by step.

## HTTP/1.1: The Old Days and the Problem

Let's take a simple example, imagine you're loading an **e-commerce homepage**. It needs:

- `index.html` (the HTML page)
- `main.css` (to style the page)
- `product_image.jpg` (big banner image, 2 MB)
- `analytics.js` (small JavaScript file, 5 KB)

### What Happens

1.  Browser requests the **HTML file** first.
2.  While parsing it, the browser discovers the CSS, image, and JS.
3.  In HTTP/1.1, the browser opens a limited number of TCP connections (usually **6 per domain**). For simplicity, let's imagine it uses just **1 connection** here.
4.  Requests are queued on this single connection.
5.  The CSS is requested first → must download fully before the next request starts.
6.  Then comes the huge image (2 MB). While this is downloading, **everything else is stuck behind it**.
7.  The small `analytics.js` request is blocked until the large image finishes.

### What It Feels Like to Users

- Page looks **unstyled** until CSS finishes.
- JavaScript-powered features (like cart, search) are delayed.
- A single big resource **blocks the line** for everyone else.

This is **application-level Head-of-Line (HOL) blocking**.

### Analogy

Imagine a supermarket with only **one checkout counter** open.

- Everyone stands in a single line.
- Even if someone has a cart with **just one item**, they must wait behind a person with a full trolley.

That's HTTP/1.1 in action.

## HTTP/2: Multiple Lanes, One Highway

### Key Idea

- One **TCP connection** per domain. You can verify this in the **Connection column** of DevTools — each domain will have its own connection ID.
- Multiple requests share this connection using **streams**.
- Each request has a unique **stream ID**.
- Responses are sent in parallel without waiting for others to finish.

### What Happens

1.  Browser requests HTML → discovers CSS, image, and JS.
2.  Instead of queuing, it **fires all three requests at once**.
    1. Stream 1 → CSS
    2. Stream 2 → product image
    3. Stream 3 → analytics.js
3.  Server starts sending responses in parallel.
    1. CSS and JS (small) can finish quickly.
    2. Big image keeps downloading in the background.
4.  Browser can **render the styled page** and run scripts early while the image trickles in.

### Analogy

Think of a **multi-lane highway** where traffic flows smoothly… but the toll gate at the end insists cars **must pass in order**. If one car breaks down, everyone behind it is delayed — no matter their lane.

### The Problem in TCP

Under the hood, HTTP/2 still runs over **TCP**, which guarantees **ordered delivery**. That means:

- Data is split into **segments**, each with a sequence number.
- If **one segment is lost**, TCP pauses and waits until it's retransmitted.
- Even unrelated streams get stuck behind that missing piece.

### Example

- Segment 1 → part of CSS
- Segment 2 → part of big image
- Segment 3 → part of analytics.js

If **Segment 2 is lost**, the browser may already have Segment 3, but TCP won't deliver it yet. It waits for Segment 2 to arrive → **everything stalls**.

This is **TCP-level HOL blocking**.

So while HTTP/2 fixed the issue at the application layer, TCP itself reintroduces a bottleneck.

## HTTP/3: Independent Lanes Without the Toll

### The Fix

HTTP/3 moves away from TCP entirely. It runs on **QUIC**, a protocol built on **UDP**.

- Streams are **independent**.
- A lost packet affects only its own stream.
- CSS and JS keep flowing even if the big image lags.

### Analogy

Now imagine each highway lane has **its own independent toll gate**.

- If one car breaks down in the image lane, only that lane is affected.
- Cars in the CSS and JS lanes still breeze through.

### User Experience

- Faster rendering.
- Small, critical assets don't get trapped.

## Why Do Some Apps Still Use HTTP/1.1?

For **small, quick API calls**, HTTP/1.1 persistent connections work just fine and sometimes add less overhead than multiplexed streams. In **legacy applications**, the middle-layer servers like **load balancers, proxies, or CDNs** may still only accept HTTP/1.1. This is often because:

- Monitoring tools and logging systems are tightly coupled with 1.1,
- Certain caching behaviors are simpler to manage, or
- Upgrading the entire chain at once is too risky for high-traffic apps.

As a result, clients sometimes **have to use HTTP/1.1** for these requests.
