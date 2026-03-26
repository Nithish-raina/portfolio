---
title: "Networking 101 — Part 2: What Really Happens When You Start a Web Server"
description: "Discover what really happens when your server starts listening — from ports and sockets to handling requests behind the scenes."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*dcrs6zH4t8Qn2GdYCFDHZQ.png"
date: 2026-03-26
series: "Backend Engineering"
seriesSlug: "backend-engineering"
seriesPart: 2
tags: ["backend", "networking", "nodejs", "tcp", "linux"]
readingTime: "4 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/what-really-happens-when-you-start-a-web-server-sockets-kernel-and-connections-explained-b275d4bcc1e9"
---

![Web Server Basics](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*dcrs6zH4t8Qn2GdYCFDHZQ.png)

When you write something simple like:

```javascript
app.listen(3000);
```

The app server magically starts serving requests. But have you ever asked yourself:

- Why do we bind a server to an **address** and a **port**?
- What does the operating system (the kernel) actually do behind the scenes?

We'll start from binding, go through the TCP handshake, and then finally look at how Node.js internally handles the HTTP request.

## Why Bind an Address and Port?

Let's first break down the two pieces:

- **Port** → A "door" into your machine that identifies a service.
- **IP Address** → The "building" (network interface) where that door exists.

Together, **address + port** creates and identifies a unique socket.

Now here's the catch: a server often has **multiple network interfaces**. For example:

- Public internet → `104.239.197.100`
- Private internal LAN → `192.168.1.10`

If you only say _"listen on port 80"_, the server doesn't know whether to open the door on the public building, the private building, or both.

And here's a big **security concern**:

By default, listening on just a port often makes your service accessible on **all available interfaces**. That means your web app, database, or dev server could be exposed to the open internet unintentionally.

Attackers can:

- Port-scan your machine and find the service.
- Attempt brute-force or exploit vulnerabilities from the public side.

That's why binding to a specific address matters.

## The Journey of a Connection

Okay, so a connection is made. Let's walk through step by step and explain **why each step exists**.

### 1. Server Setup

- **App calls `socket()`** → Think of this as opening an empty doorway.
- **App calls `bind(address, port)`** → Attaches that doorway to a specific building and door number. Without this, the kernel wouldn't know where to listen.
- **App calls `listen()`** → Tells the kernel: "I'm ready to receive visitors."

Why `listen()`? Because the kernel needs to prepare queues:

- **Backlog (SYN) queue** → half-finished handshakes.
- **Accept queue** → fully ready connections.

Without these queues, incoming connections would have nowhere to wait until the app is ready to handle them.

### 2. The TCP Handshake (Kernel Side)

Why do we need a handshake at all? Because the internet is unreliable. Packets get lost, duplicated, or delayed. The handshake ensures both sides are ready and synchronized.

Steps:

1.  Client sends **SYN** (knock on the door).
2.  Server kernel replies **SYN-ACK** (yes, I heard you).
3.  Client replies **ACK** (okay, let's go).

Now the kernel knows the client is real, reachable, and not a ghost request.

### 3. Accepting the Connection

- **App calls `accept()`** → Kernel gives back a **new socket** for this client.
- Why new? Because the original listening socket must remain open for new visitors.

Think: The receptionist hands each visitor a unique meeting room key.

### 4. Request–Response Flow

Now comes the real data:

1.  **Client sends HTTP request** (e.g., `GET /profile`).
2.  **Kernel buffers it** → Packets come in, kernel stores them in the socket buffer.
3.  **App reads** → Uses `read()` to pull the request data from that buffer.
4.  **App processes** → Runs logic, queries DB, prepares HTML/JSON.
5.  **App writes response** → Calls `write()` to put response into kernel buffer.
6.  **Kernel sends it back** → Packets fly over the network to the client.

Why buffers? Because the kernel smooths out network speed mismatches — the app reads when ready, not byte by byte as packets arrive.

## Node.js Demo

```javascript
const http = require("http");
const server = http.createServer((req, res) => {
  if (req.url === "/") {
    res.end("Hello Home!");
  } else if (req.url === "/about") {
    res.end("About Us Page");
  } else {
    res.statusCode = 404;
    res.end("Not Found");
  }
});

server.listen(3000, "127.0.0.1", () => {
  console.log("Server running on http://127.0.0.1:3000");
});
```

Now let's walk through what happens when a client connects and requests `/about`:

1.  **Connection Established** → Kernel does all its job (handshake, queues, socket setup).
2.  **Node gets the event** → Node's libuv event loop receives an event: "new data on socket."
3.  **HTTP Parser runs** → Node takes the raw TCP stream and runs it through its built-in HTTP parser (C++ code under the hood).
    - It constructs a `req` **object**: method, headers, URL, etc.
    - It constructs a `res` **object**: writable stream for sending data back.
4.  **Callback Triggered** → The callback you gave to `http.createServer()` is called with `(req, res)`.
5.  **App Logic Runs** → Your if/else route handler decides response.
6.  **Write to Socket** → Calling `res.end()` tells Node to write the response to the kernel's send buffer.
7.  **Kernel Sends Back** → Packets fly back to browser → browser renders result.

So even though you just see:

```javascript
res.end("About Us Page");
```

Behind the scenes it's:

- Node → Kernel → TCP packets → Network → Browser.

## Key Takeaways

- **Port only** → Listens on all interfaces, risky for security.
- **Binding with address** → Restricts exposing all the services running inside our server.
- **Each step exists for a reason** → `listen()` sets queues, handshake ensures reliability, buffers handle speed mismatch.
- **Node.js abstracts complexity** → It parses raw streams into `req`/`res` objects, so you don't need to deal with packets.

So the next time you spin up a Node server, remember: there's a whole dance between your app and the OS kernel to make that one line of code work. There's a lot of abstraction happening behind the scenes for a simple app server, we as developers focus only on writing the business logic.
