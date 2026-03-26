---
title: "Networking 101 — Part 1: Foundations Every Developer Should Know Before We Begin"
description: "A crash course on sockets, ports, system calls, and what the kernel is really doing before we dive into how servers work."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*NpRNjaRDVs46WLPttI9vMw.png"
date: 2026-03-26
series: "Backend Engineering"
seriesSlug: "backend-engineering"
seriesPart: 1
tags: ["backend", "networking", "fundamentals", "linux"]
readingTime: "4 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/networking-101-part-1-foundations-every-developer-should-know-before-we-begin-6880a1a22787"
---

![Networking 101](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*NpRNjaRDVs46WLPttI9vMw.png)

When you're working on a backend server, everything feels fine… until little surprises pop up:

- **Your server is accessible from everywhere.**
  You just ran `app.listen(3000)`, but now it's open to the world. Why? Because you didn't bind it to a specific IP.
- **Random connection errors appear under load.**
  Clients get "connection refused," even when your server is fine. Why? The kernel's backlog or SYN queue filled up.
- **Errors like `ECONNRESET` show up in logs.**
  Connections drop mid-flight, leaving you scratching your head. Why? That's TCP telling you the stream broke.
- **Docs talk about `bind()`, `accept()`, `read()` — none of which you've written.**
  But your app still depends on them. Why? Node.js is just wrapping these system calls.

If you know the foundations — **sockets, ports, system calls, and what the kernel is really doing** — you're not guessing, you're debugging with confidence.

By the end of this **2-part blog series**, you'll finally have a clear picture of what all these questions mean — starting from the basics in Part 1, and then walking step by step through what really happens when you call `app.listen(3000)` in Part 2.

## Sockets — The Conversation Channel

- **What they are (tech):** A socket is an endpoint for communication between two machines. It's like a file descriptor, but instead of pointing to a file on disk, it points to a communication stream.
- **Analogy:** Imagine two people talking on the phone. Each person's phone is a socket — both phones must be connected on the same line (IP + port) for the conversation to happen.

## IP Address & Port — The "Building + Door"

- **IP Address (tech):** Identifies which machine on the network.
- **Port (tech):** Identifies which application/service on that machine.
- **Analogy:** Think of the IP as the apartment building, and the port as the specific apartment door. To deliver a message, you need both: building + door.

## System Calls — Talking to the Kernel

- **What they are (tech):** Functions like `socket()`, `bind()`, `listen()`, `accept()`, `read()`, `write()`. These aren't normal JS functions — they're gateways from user programs (like Node.js) into the operating system kernel.
- **Why needed:** User-space apps (like Node.js) don't directly fiddle with hardware/network cards. They ask the kernel to do it on their behalf through system calls.
- **Analogy:** You don't manage the airport's radar when flying. Instead, you ask air traffic control (kernel) to guide you.

## Kernel — The Middleman That Does the Heavy Lifting

- **What it is (tech):** The core part of the operating system that directly talks to hardware (CPU, memory, network cards).
- **Why needed:** It manages queues, buffers, and makes sure packets arrive safely and in order.
- **Analogy:** Think of the kernel as the backstage crew of a theater. The actors (apps) just perform on stage, but the crew makes sure the lights, sounds, and props all work at the right time.

## The Big Four System Calls in Networking

1.  `socket()` → Create an empty communication endpoint. (Open a new phone line.)
2.  `bind(address, port)` → Attach it to a specific IP + port. (Assign a phone number to the line.)
3.  `listen()` → Tell the kernel you're ready to accept incoming calls. (Switch the phone to "ring mode.")
4.  `accept()` → When a call comes, accept it and get a new line for that client. (Pick up the call.)
5.  `read()` / `write()` → Exchange actual data. (Talk on the phone.)

## Why This Matters

With these basics clear, the rest of the series will make much more sense. Otherwise, halfway through when you see terms like _bind()_ or _accept()_, you'll be scratching your head. Think of this section as your crash course in the hidden plumbing that makes a simple `server.listen(3000)` possible.

In **Part 2**, we'll go deeper and follow the full journey of a request:

- The **TCP handshake** and why it exists
- How the kernel manages **connection queues**
- How Node.js **parses raw TCP streams into HTTP req/res objects**
- And finally, how your simple `app.listen(3000)` turns into real network magic.
