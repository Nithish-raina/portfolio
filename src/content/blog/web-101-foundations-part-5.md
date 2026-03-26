---
title: "Web 101 — Part 5 — Why Hydration & Streaming Change the SSR Game"
description: "Boost UX & speed: How Streaming HTML and Selective Hydration make SSR feel instant."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*ZGge5sDtQz7f_FmSMX4R3w.png"
date: 2026-03-26
series: "Web 101 Fundamentals"
seriesSlug: "web-101"
seriesPart: 5
tags: ["web", "hydration", "streaming", "ssr", "fundamentals"]
readingTime: "4 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/web-101-part-5-why-hydration-streaming-change-the-ssr-game-575682f9e9da"
---

![Hydration and Streaming](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*ZGge5sDtQz7f_FmSMX4R3w.png)

In the previous parts of this series, we explored **Web servers vs App servers**, **CSR vs SSR vs SSG**, and even **React Server Components**. Now, it's time to dive deeper into **what happens after the server sends HTML to the browser.**

Let's discuss some of the core problems in traditional SSR:

1.  **Blocking Data Fetching** — The server waits for _all_ API calls before sending any HTML. This adds latency and delays the first paint for users.
2.  **All-or-Nothing Hydration** — Once HTML arrives, React hydrates the _entire page in one pass_. Until that finishes, the UI is non-interactive, which can make the app feel sluggish.

**Solution:** Streaming HTML + Selective Hydration

Let's use a sample **E-commerce homepage** with three sections:

1.  **Banner** (rotating ads, promotions, sales, discounts)
2.  **Product List** (grid of products)
3.  **Recommendations** (personalized suggestions)

## The Problem 1: Blocking Data Fetching

When you render this homepage with **classic SSR**, here's what happens:

The server calls three APIs:

- `/banner`
- `/products`
- `/recommendations`

- Only when **all three finish** does the server send the HTML.
- The user waits during that entire time (even if `banner` was ready instantly).

**The result:** a slower _First Contentful Paint (FCP)_ and blocked rendering.

## Enter Streaming SSR

With **React 18 + Next.js App Router**, we can stream HTML in **chunks**, allowing the browser to paint sections as soon as they're ready.

### Example: Streaming in Next.js

```jsx
// HomePage
import Banner from "./Banner";
import ProductList from "./ProductList";
import Recommendations from "./Recommendations";
import { Suspense } from "react";

export default async function HomePage() {
  const banner = await getBannerData(); // fast
  const products = getProductsData(); // slower
  const recs = getRecommendationsData(); // even slower

  return (
    <main>
      <Banner data={banner} />
      <Suspense fallback={<p>Loading products...</p>}>
        <ProductList promise={products} />
      </Suspense>
      <Suspense fallback={<p>Loading recommendations...</p>}>
        <Recommendations promise={recs} />
      </Suspense>
    </main>
  );
}
```

With `Suspense`:

- The `Banner` loads instantly.
- The server can **flush HTML for Banner first**.
- `ProductList` and `Recommendations` are sent as separate HTML chunks whenever their data resolves.

### User Experience

- Instead of a blank screen → users see Banner immediately.
- Products pop in when ready.
- Recommendations appear last.

## The Problem 2: All-or-Nothing Hydration

Even after the HTML is sent to the browser, it's not interactive right away. React needs to **hydrate** the entire page in one go — attaching event listeners and making components interactive.

For example, if the homepage has a product **"Add to Cart"** button, the user will see it rendered but clicking won't work until hydration finishes. If the page has heavy JavaScript or many components, this delay becomes noticeable.

The result: Users experience a page that "looks ready" but feels unresponsive for a moment.

## Hydration: Making the Page Interactive

Hydration is the process where React attaches event listeners and makes the static HTML interactive. React 18 can hydrate parts of the page **out of order**, as soon as their JS is available.

Combined with Streaming + `Suspense`, this is automatic in Next.js App Router.

`ProductList` becomes interactive as soon as its code and data are ready, even if `Recommendations` isn't yet.

**React begins hydration as soon as possible, focusing first on the most critical parts of the screen. It also adapts hydration based on user interaction.**

For example, on the e-commerce homepage:

- React may start by hydrating the **banner** section (since it's visible at the top).
- If the user immediately scrolls down to the **products list** and clicks on the **Add to Cart** button, React can pause banner hydration and prioritize hydrating the product cards and their **Add to Cart** buttons first.
- This way, the parts the user cares about become interactive sooner, while less urgent sections (like recommendations at the bottom) hydrate later in the background.

## The Big Picture

- **Streaming** → sends HTML chunks as soon as possible.
- **Hydration** → control _when and how_ interactivity kicks in.

For our E-commerce homepage:

- Users see **Banner instantly**.
- Products hydrate **as soon as JS arrives**.
- Recommendations hydrate **later**.

## Closing Thoughts

Streaming + Hydration strategies are powerful tools to build **modern, performant web apps**.
