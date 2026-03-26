---
title: "Web Performance Metrics Every Developer Should Understand — Part 2"
description: "Understanding the post-loading experience: Total Blocking Time (TBT), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS)."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*V_b8J3aGS5KTnmIlVxaX0Q.png"
date: 2026-03-26
series: "Web Performance 101"
seriesSlug: "web-performance-101"
seriesPart: 2
tags: ["web", "performance", "metrics", "frontend", "core-web-vitals"]
readingTime: "5 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/web-performance-metrics-every-developer-should-understand-part-2-307df02584e6"
---

![Performance Metrics Part 2](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*V_b8J3aGS5KTnmIlVxaX0Q.png)

In the first part, we talked about how fast a page _loads_. That's super important, but what really makes a page feel "good" is how it behaves **after** it's done loading.

In this part, we'll cover **three key metrics** that affect how smooth and responsive your page feels:

1.  **Total Blocking Time (TBT)**
2.  **Interaction to Next Paint (INP)**
3.  **Cumulative Layout Shift (CLS)**

## 1. Total Blocking Time (TBT)

**What is TBT?**
TBT measures how much time (between the first content appearing and the point when the page becomes "interactive") the main thread is **blocked** by long tasks. In other words: how much time your page looks ready, but doesn't actually respond to clicks or taps.

**Why does TBT go up?**

### Heavy JavaScript work during hydration

If you're using Server-Side Rendering (SSR) or Static-Site Generation (SSG), the HTML arrives quickly and you see content. But before the page becomes interactive, React (or another framework) has to "hydrate" — attach event listeners, build its component tree, etc. If your components are doing _heavy, synchronous work_ (for example, large calculations in `useEffect` or `useMemo`), this blocks the main thread and hurts interactivity.

```javascript
// DashboardWidget.js
import { useMemo } from "react";

const DashboardWidget = ({ complexData }) => {
  // This synchronous, heavy calculation runs during hydration, blocking the main thread.
  const processedData = useMemo(() => {
    console.log("Blocking main thread with heavy calculation...");
    let sum = 0;
    for (let i = 0; i < 100000000; i++) {
      sum += Math.sqrt(i);
    }
    return complexData.map((d) => ({ ...d, calculated: sum * Math.random() }));
  }, [complexData]);

  return <div>{/* Render some data */}</div>;
};
```

### Big, unoptimized third-party scripts

Analytics, ads, A/B testing scripts can be real performance hogs. Often, you don't control their internal code, but they may block the main thread as they load.

```html
<!-- index.html -->
<body>
  <div id="root"></div>
  <!-- This script could be doing anything, blocking the main thread for 300ms.
       The user can't interact with your app until it's done. -->
  <script src="https://some-analytics-provider.com/tracker.js"></script>
</body>
```

**How to spot TBT issues:**
Use Chrome DevTools → Performance tab (preferably with CPU throttling) and look for long "Tasks" right after the first content appears. These long tasks contribute a lot to TBT.

**How to fix high TBT:**

- **Defer non-critical work:** Don't run heavy calculations before the user can actually interact.
- **Use Web Workers:** Offload heavy, synchronous tasks so they don't block the main thread.
- **Code-split:** Use `React.lazy()` (or similar) to lazy-load components that are heavy or not immediately visible.

## 2. Interaction to Next Paint (INP)

**What is INP?**
INP is a Core Web Vital that measures how **responsive** your application feels. It looks at how long it takes from when a user interacts (clicks, taps, types) to when the next frame is painted (i.e., when the browser shows something in response). The higher the INP, the more your app feels _sluggish_.

**Why INP can be bad:**

### Long-running event handlers

If a click handler or keypress listener does a heavy, synchronous job, the UI can lock up for a long time. The user clicks, but nothing happens for a while — and that's a bad experience.

```javascript
// DataGrid.js
const DataGrid = ({ data }) => {
  const [items, setItems] = useState(data);

  const handleSort = () => {
    // This synchronous sort on a large array blocks the main thread.
    // The button will feel stuck, and no visual feedback will occur until it's done.
    const sortedItems = [...items].sort((a, b) => a.value - b.value);
    setItems(sortedItems);
  };

  return <button onClick={handleSort}>Sort by Value</button>;
};
```

### Complex component re-renders

Sometimes your handler is fast, but updating state causes a large tree of components to re-render. Even components that don't depend on that state might still re-render — slowing down the interaction feedback.

```javascript
// App.js
const App = () => {
  const [text, setText] = useState("");

  return (
    <div>
      <input value={text} onChange={(e) => setText(e.target.value)} />
      {/* This HeavyChart component re-renders on every single keystroke,
          even though it doesn't use the 'text' state. This can cause input lag. */}
      <HeavyChart />
    </div>
  );
};
```

**How to spot INP problems:**
Record a user interaction (click, tap, typing) in DevTools Performance → Interactions track. Look for "long bars" associated with your click or event — that shows where the lag is happening.

**How to fix bad INP:**

- **Offload heavy tasks:** Use Web Workers to move data-heavy processing off the main thread.
- **Use React's `startTransition`:** In React 18+, `useTransition` / `startTransition` lets you tell React that some updates are "low priority" — so it can keep the UI responsive while working in the background.
- **Prevent unnecessary re-renders:** Use `React.memo()` to skip re-rendering components whose props haven't changed. Use `useCallback()` so function references stay stable across renders.

## 3. Cumulative Layout Shift (CLS)

**What is CLS?**
CLS measures how much elements on the page **visually shift** during load. If things jump around unexpectedly (especially on mobile), it's super jarring for users — they might tap something, and then BOOM, the layout shifts, and they tap the wrong thing.

**Why CLS can be high:**

### Media without fixed dimensions

Images, iframes, or ads that don't have explicit width/height cause the browser to reserve no space initially. When these media finish loading, the browser needs to make space, pushing other content down or around.

```javascript
// Article.js
const Article = () => (
  <div>
    {/* This image has no width/height. Space is not reserved for it. */}
    <img src="/images/article-banner.jpg" alt="Banner" />
    <p>
      This paragraph of text will be happily sitting here, and then BAM! It gets
      shoved down the page as soon as the image above loads, causing a massive
      layout shift.
    </p>
  </div>
);
```

**How to spot CLS issues:**
In Chrome DevTools → Rendering tab, enable **"Layout Shift Regions"**. Reload the page, and any shifting elements will light up in blue — so you can visually identify what's causing layout shifts.

**How to fix layout shifts:**

- **Always reserve space for your media:** Give explicit `width` and `height` attributes on `<img>`, `<video>`, and `<iframe>`.
- **Use modern CSS:** `aspect-ratio` helps preserve a box's proportion so the browser can reserve the right amount of space even before the media loads.

## 4. Real-User Monitoring (RUM) Matters

All the metrics above are super useful **in the lab**, when you're testing on your machine or via DevTools. But real-world performance is rarely the same as lab conditions. Your real users are on different devices, network speeds, and connection types.

That's why **Real-User Monitoring (RUM)** is critical:

- Use a service that collects Core Web Vitals from _actual users_.
- Segment the data by device type, geography, connection quality, etc. For example, you might notice that only 1% of your mobile users are seeing a high LCP. With that insight, you can decide whether it's worth optimizing specifically for that small group or if the overall experience is already good enough.
- That way, you can see how your performance changes in the real world — not just in tests.

## Final Thoughts

- It's not enough for a page to _just load fast_.
- It also needs to feel **responsive**, **smooth, and stable**.
- By measuring and optimizing **TBT**, **INP**, and **CLS**, and then verifying improvements with **RUM**, you can improve both lab and real-user experience.

Once you've applied the fixes, continue tracking these metrics in production — that's how you make a web app that doesn't just _look_ fast, but _feels_ fast too.
