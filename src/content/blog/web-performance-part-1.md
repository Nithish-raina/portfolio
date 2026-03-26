---
title: "Web Performance Metrics Every Developer Should Understand — Part 1"
description: "Understanding the loading experience on the web: TTFB, FCP, LCP, and how to debug and fix them."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*CbtY_8VZ5CTtnsrfRKZYRw.png"
date: 2026-03-26
series: "Web Performance 101"
seriesSlug: "web-performance-101"
seriesPart: 1
tags: ["web", "performance", "metrics", "frontend"]
readingTime: "4 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/web-performance-metrics-every-developer-should-understand-part-1-2dc964af27e6"
---

![Web Performance](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*CbtY_8VZ5CTtnsrfRKZYRw.png)

## Understanding the Loading Experience

Ever launched a new feature, tested it on your super-fast desktop, and thought,
_"Wow, feels instant!"_

…only to open your phone and suddenly it gets slower to load.

Users/Customers start messaging:

> _"Why is your site slow on mobile?"_

Welcome to the **desktop vs. mobile performance gap** — where everything that feels smooth on a high-end machine becomes delayed, or broken on a mobile device.

Mobile users deal with:

- Slower CPUs
- Limited memory
- Weak networks
- High latency

In **Part 1**, we focus on everything that happens **before** your user even sees something on the screen:
**TTFB → FCP → LCP**

## Metric 1: Time to First Byte (TTFB)

TTFB measures the time from when you request a page to when the very first byte of the HTML response arrives. It's the "server handshake" and processing time.

On mobile, this delay might feel worse because of higher latency. If TTFB is slow, _everything else shifts right on the timeline_.

### Reason — Slow Server Logic / Database Queries

If your server is doing heavy work, your TTFB will naturally suffer.

#### Simulation: Slow DB Call in SSR

```javascript
app.get("/", async (req, res) => {
  // Pretend DB call takes 1.5 seconds
  const data = await new Promise((resolve) =>
    setTimeout(() => resolve({ title: "Slow Page" }), 1500),
  );
  const app = ReactDOMServer.renderToString(<App data={data} />);
  res.send(html);
});
```

### Identify

In Chrome DevTools **Network** tab, inspect the main document request. The **Timings** tab will show a long green bar for **Waiting for server response (TTFB).**

### Fix

The solution lies on your backend. Use application performance monitoring (APM) tools (like New Relic, Datadog) to profile your server code. Optimize slow database queries (e.g., add indexes), and introduce a caching layer (like Redis) for frequently accessed data to avoid hitting the database altogether.

## Metric 2: First Contentful Paint (FCP)

FCP marks the moment the first piece of content (text, image, canvas) is rendered on the screen. It's the user's first visual confirmation that the page is working. A slow FCP results in a frustrating blank white screen.

### Reason 1 — Render-Blocking CSS & JS

By default, `<link rel="stylesheet">` and `<script>` tags in the `<head>` of your HTML are "render-blocking." The browser will not paint any pixels until it has downloaded, parsed, and executed these files. This is especially slow on mobile networks.

#### Simulation

```html
<link href="/assets/monolithic-styles.css" rel="stylesheet" />
```

A 500KB CSS file? Your user will stare at a blank screen until it's done.

### Identify

In a **Performance** recording in DevTools, you'll see a long gap between the start and the **FCP** marker in the Timings track. The **Network** tab will show the CSS file downloading before any rendering happens. Lighthouse will flag "Eliminate render-blocking resources".

### Fix

Implement the **critical CSS** pattern. Identify the minimal CSS required for the above-the-fold content and inline it directly in a `<style>` tag in the `<head>`. Load the rest of the styles asynchronously using `<link rel="preload" ... as="style">` and an `onload` handler. Ensure non-critical scripts use the `defer` or `async` attributes.

### Reason 2 — Slow Web Font Loading (FOIT)

Custom fonts are often large files. If your `font-display` strategy isn't set correctly, the browser may hide your text until the font file has fully downloaded, delaying FCP if the first contentful element is text.

#### Simulation

```css
@font-face {
  font-family: "Custom";
  src: url("/fonts/custom.woff2");
}
```

### Identify

You'll see the text "pop in" after a delay. The **Network** tab will show the font file delaying the rendering pipeline. Lighthouse will warn you to "Ensure text remains visible during webfont load."

### Fix

The solution is simple and powerful. Add `font-display: swap;` to your `@font-face` rule. This tells the browser to immediately render the text with a fallback system font, and then "swap" in the custom font once it has loaded. This dramatically improves FCP.

```css
@font-face {
  font-family: "Custom";
  src: url("/fonts/custom.woff2");
  font-display: swap;
}
```

## Metric 3: Largest Contentful Paint (LCP)

LCP is a Core Web Vital that measures when the largest element (typically a hero image or a large block of text) becomes visible in the viewport. It signals to the user that the main content of the page has loaded.

### Reason 1 — Huge LCP Image

High-resolution JPEG served to a small mobile screen is a waste of bandwidth and time, severely delaying LCP.

#### Simulation

```html
<img src="/images/hero-2500px.jpg" />
```

Mobile users downloading 2MB for no reason = slow LCP.

### Identify

The DevTools **Performance** tab will have an **LCP** marker late in the timeline, and clicking it will identify the image. The **Network** tab will show the image file as very large and slow to download.

### Fix

- **Compress:** Run your images through a compression tool.
- **Use Modern Formats:** Convert images to more efficient formats like WebP or AVIF.
- **Use Responsive Images:** Implement the `srcset` and `sizes` attributes on your `<img>` tag to allow the browser to download an appropriately sized image for its viewport.

### Reason 2 — Client-Side Rendered LCP Element

In many Single Page Applications (SPAs), the main content is rendered on the client after a data fetch. This means the browser has to download HTML, then CSS, then JavaScript, then execute the JavaScript, then make an API request, and _only then_ can it finally render the LCP element. This sequence is a major cause of slow LCP on mobile.

#### Simulation

```javascript
useEffect(() => {
  setTimeout(() => {
    setArticle({ title: "...", content: "..." });
  }, 2000);
}, []);
```

Your main content → delayed until API finishes.

### Identify

In the **Performance** timeline, you will see the **LCP** marker appear very late, only after a network request in the waterfall (e.g., to `/api/article`) has completed.

### Fix

- The goal is to get the LCP content to the user without waiting for client-side JavaScript execution.
- **Best Solution:** Use a framework with **Server-Side Rendering (SSR)** or **Static Site Generation (SSG)** like Next.js or Remix. This sends the LCP content as part of the initial HTML document, making it dramatically faster.
- **Alternative:** If you can't use SSR, show a **skeleton placeholder** that reserves the exact space for the content. This won't improve the LCP metric itself, but it will prevent a layout shift (CLS) and improve the _perceived_ performance.

Now that we've covered the **loading journey**, next we'll fix what happens _after_ the page appears:

- **TBT** (Total Blocking Time)
- **INP** (Interaction to Next Paint)
- **CLS** (Layout Shifts)
