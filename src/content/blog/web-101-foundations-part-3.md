---
title: "Web 101 — Part 3 — Beyond CSR and SSR: React Server Components"
description: "How React Server Components solve CSR and SSR issues, performance wins, and when to use Client versus Server Components."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*3se-khUwmIcXH2zMA3C5rw.png"
date: 2025-08-15
series: "Web 101 Fundamentals"
seriesSlug: "web-101"
seriesPart: 3
tags: ["web", "react", "server-components", "fundamentals"]
readingTime: "3 min read"
featured: true
mediumUrl: "https://medium.com/@nithishraina0323/web-101-part-3-beyond-csr-and-ssr-react-server-components-01df4d988dcb"
---

![React Server Components](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*3se-khUwmIcXH2zMA3C5rw.png)

## The Problem We've Been Wrestling With

- With traditional **Client-Side Rendering (CSR)**, a blank page or a loader loads first while the entire app logic (JS Bundle) downloads and runs — often resulting in a poor user experience as the user waits to see anything meaningful
- **Server-Side Rendering (SSR)** improved things by rendering HTML on the server, giving users visible content faster. But hydrating that HTML still requires downloading all JavaScript even for those non-interactive components, this increases the hydration time and TTI (Time to Interactive)

As apps grow, components grow so does the JavaScript payload. For users on resource-constrained devices, this leads to slow load times and sluggish interaction.

## React Server Components (RSC)

React Server Components offer a new paradigm: you can now write components that run entirely on the server, never sent to the client.

## How RSC Solve the Core Issues

1.  **Drastically reduced client JavaScript bundle**
    Since server components run only on the server, their code isn't sent to the client. That means less download size and faster interactivity. So the JS bundle would only have code for interactive components.
2.  **Server-side rendering and data-fetching in one place**
    Fetch data and render UI within the same component — no more using `getServerSideProps()` for data fetching at the route level, using RSC we could do data fetching in the component level.

## What Cannot Be Done in Server Components

RSCs can't use hooks like `useState` or `useEffect`, since they don't hydrate or re-render.

## Client Components: When You Still Need Them

In the RSC paradigm, everything is assumed to be a **Server Component** by default. To include interactivity — like state, effects, or event handlers — you mark a component with `"use client"` at the top, turning it into a Client Component.

## The Big Advantages

- **Performance win**: Pages load faster, and interactivity begins sooner.
- **Less client code, more server logic**: Leverage powerful server resources for complex tasks or computations, reduces overload on the client side.

## When to Use RSC

- Use **Server Components** for:
  - Data-heavy UI
  - Static or infrequently changing content
  - UI that doesn't require client-side interactivity
- Use **Client Components** for:
  - Stateful interactions (forms, user input, animations)
  - Features relying on lifecycle events for client-side storage access, effects, or hooks

The goal is to strike the right balance — push things to the server based on the business use case and type of computation, keep interactive pieces lean and focused on the client side.
