---
title: "The Frontend Caching Stack"
description: "A mental model of the 4 layers of caching in the frontend—Browser, Service Worker, API Client, and State Management—and how they work together."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*GPzgQjg6X6wnJUtlhYR-6g.png"
date: 2026-03-26
series: "Frontend Caching"
seriesSlug: "frontend-caching"
seriesPart: 2
tags: ["frontend", "caching", "architecture", "performance"]
readingTime: "6 min read"
featured: true
mediumUrl: "https://medium.com/@nithishraina0323/the-frontend-caching-stack-b5034d7ef7af"
---

![The Frontend Caching Stack](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*GPzgQjg6X6wnJUtlhYR-6g.png)

When you reload a modern client-side app, sometimes assets don't download again, and pages feel _instantaneous_. If you open Chrome DevTools, you'll notice requests marked as **(disk cache)**, **(memory cache)**, or even **(service worker)**. If you navigate inside the app, you might see API calls happen once, but not again when revisiting the same page — because the data is already in memory or stored in state.

There are **many layers of caching happening on the client side**:

1.  Browser HTTP caching
2.  Service worker caching
3.  API client libraries caching (React Query, Apollo, SWR…)
4.  State management caching (Redux, Zustand…)

**But this blog is not a deep dive** into each configuration (e.g., HTTP caching headers, Service Worker lifecycle). Each of those deserves its own dedicated blog. Instead, the goal here is to give you a mental model of these **4 layers of caching**, how they behave, and how together they create the "instant" feeling.

## 1. Browser HTTP Caching (Disk vs Memory Cache)

The browser caches static resources (HTML, CSS, JS, images, fonts) based on server headers. But it actually has two different places:

- **Disk Cache:** Persistent, survives across tabs & sessions.
- **Memory Cache:** Faster, but cleared as soon as the tab is closed.

**Observation experiment (try it yourself with Amazon):**

1.  Open amazon.in
2.  In DevTools → Network tab → filter by `JS`.
    1. On the first load → all JS bundles download from the server.
3.  Close the tab, reopen Amazon, check again:
    1. Now many bundles come from **disk cache**.
4.  Reload the page multiple times without closing the tab:
    1. You'll see some JS bundles served from **memory cache**.
5.  Close the tab, reopen Amazon:
    1. Memory cache is gone, so they're served again from **disk cache**.

This explains why reloads inside a tab feel faster than reopening a tab.

**Benefit:** Faster reloads, less network bandwidth usage.

**When to use:** Always leverage browser caching for **static resources** like JS bundles, CSS, images, fonts. It's your first layer of optimization and requires almost no app code.

## 2. Service Worker Caching (Offline Capable)

A **service worker** is like a programmable proxy in the browser. It intercepts network requests and can serve cached responses, making apps work even offline.

Let's build a simple offline demo:

**`serviceWorkerDemo.html`**

```html
<!DOCTYPE html>
<html>
  <head>
    <title>SW Cache Demo</title>
    <link rel="stylesheet" href="style.css" />
  </head>
  <body>
    <h1>Hello Service Worker!</h1>
    <script>
      if ("serviceWorker" in navigator) {
        navigator.serviceWorker.register("serviceWorker.js");
      }
    </script>
  </body>
</html>
```

**`style.css`**

```css
body {
  font-family: sans-serif;
  background: #f0f0f0;
  text-align: center;
  padding: 50px;
}
```

**`serviceWorker.js`**

```javascript
const CACHE_NAME = "demo-cache-v1";
const urlsToCache = ["/", "/serviceWorkerDemo.html", "/style.css"];

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => cache.addAll(urlsToCache)),
  );
});

self.addEventListener("fetch", (event) => {
  if (event.request.mode === "navigate") {
    // Always serve serviceWorkerDemo.html for navigation (SPA pattern)
    event.respondWith(
      caches
        .match("/serviceWorkerDemo.html")
        .then((resp) => resp || fetch(event.request)),
    );
  } else {
    event.respondWith(
      caches.match(event.request).then((resp) => resp || fetch(event.request)),
    );
  }
});
```

**Observation experiment:**

1.  Open `serviceWorkerDemo.html` in your browser.
2.  In DevTools → Application → Service Workers → confirm it's installed.
3.  Now go to DevTools → Network → switch to **Offline**.
4.  Reload the page → You'll still see `serviceWorkerDemo.html` and `style.css` load successfully.

That's the magic of service worker caching.

**Benefit:** Offline-ready experiences.

**When to use:** Use service worker caching when building Progressive Web Apps, apps that need **offline mode**.

## 3. API Client Libraries Caching (React Query Example)

Libraries like **React Query** or **Apollo Client** cache server data fetched via API calls. They make sure if you navigate away and back, you don't re-fetch unnecessarily.

Let's build a small demo React app with 3 routes:

**`App.js`**

```jsx
import { BrowserRouter, Routes, Route, Link } from "react-router-dom";
import { QueryClient, QueryClientProvider } from "react-query";
import Home from "./Home";
import Products from "./Products";
import AboutUs from "./AboutUs";

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <BrowserRouter>
        <nav>
          <Link to="/">Home</Link>
          <Link to="/products">Products</Link>
          <Link to="/about">About Us</Link>
        </nav>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/products" element={<Products />} />
          <Route path="/about" element={<AboutUs />} />
        </Routes>
      </BrowserRouter>
    </QueryClientProvider>
  );
}
export default App;
```

**`Products.js`**

```jsx
import { useQuery } from "react-query";

function fetchProducts() {
  return fetch("https://fakestoreapi.com/products").then((res) => res.json());
}

function Products() {
  const { data, isLoading } = useQuery("products", fetchProducts);

  if (isLoading) return <p>Loading...</p>;

  return (
    <div>
      <h2>Products</h2>
      <ul>
        {data.map((product) => (
          <li key={product.id}>{product.title}</li>
        ))}
      </ul>
    </div>
  );
}
export default Products;
```

**`AboutUs.js`**

```jsx
// AboutUs.js
export default function AboutUs() {
  return (
    <div>
      <h2>About Us</h2>
      <p>We are an e-commerce store</p>
    </div>
  );
}
```

**Walkthrough:**

1.  Start app → you land on **Home page** (no fetch yet).
2.  Navigate to **Products page** → a network call is made to fetch products.
3.  Navigate to **About Us page** → no API call.
4.  Navigate back to **Products page** → **no API call happens** because React Query serves cached data instantly.

This is **API client-level caching** in action.

**Benefit:** Avoids redundant API calls, improves perceived performance.

**When to use:** Use React Query (or Apollo/SWR) when your app depends on **server-fetched data** and you want features like caching, re-fetching, background updates, pagination, infinite scroll — without reinventing the wheel.

## 4. State Management Caching (Redux / Zustand / Context)

Sometimes, data is stored directly in your app's **state management layer** instead of fetching again. Example: Redux holding the current user profile.

**`store.js`**

```javascript
// store.js (using Zustand for simplicity)
import create from "zustand";

export const useUserStore = create((set) => ({
  user: null, // initially empty
  setUser: (user) => set({ user }),
}));
```

**`UserProfile.js`**

```jsx
// UserProfile.js
import { useEffect } from "react";
import { useUserStore } from "./store";

export default function UserProfile() {
  const { user, setUser } = useUserStore();

  useEffect(() => {
    // Fetch only if user is not already cached in state
    if (!user) {
      fetch("https://jsonplaceholder.typicode.com/users/1")
        .then((res) => res.json())
        .then((data) => setUser(data));
    }
  }, [user, setUser]);

  if (!user) return <p>Loading profile...</p>;

  return (
    <div>
      <h3>User Profile</h3>
      <p>
        <b>Name:</b> {user.name}
      </p>
      <p>
        <b>Email:</b> {user.email}
      </p>
    </div>
  );
}
```

**`App.js`**

```jsx
// App.js (integrating UserProfile globally)
import { BrowserRouter as Router, Routes, Route, Link } from "react-router-dom";
import Home from "./Home";
import Products from "./Products";
import AboutUs from "./AboutUs";
import UserProfile from "./UserProfile";

function App() {
  return (
    <Router>
      {/* UserProfile stays global, always using cached state */}
      <UserProfile />
      <nav>
        <Link to="/">Home</Link> | <Link to="/products">Products</Link> |{" "}
        <Link to="/about">About Us</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/products" element={<Products />} />
        <Route path="/about" element={<AboutUs />} />
      </Routes>
    </Router>
  );
}
export default App;
```

When you log in, the **user profile is cached in Redux state**. If you navigate across pages, you don't need to refetch it each time — it's already in memory.

**Benefit:** Instant availability of frequently used app data.

**When to use:** Use state management caching for **global state** that's needed across multiple pages — e.g., logged-in user profile, shopping cart, UI preferences. Avoid using it for volatile server data unless you sync carefully.

## Bringing it all together (E-commerce SPA Example)

Let's tie this together with a real-world story:

Imagine you're building an **E-commerce SPA** (Amazon-like).

1.  **Browser HTTP Cache**: Your CSS, product listing JS bundle, and logo image are cached in the browser. Returning visitors don't redownload these assets → homepage loads faster.
2.  **Service Worker Cache**: You cache the app shell (HTML + CSS + JS + icons). Even if the user goes offline, they can still open the app and see cached UI (with a banner "You're offline").
3.  **API Client Cache (React Query)**: User navigates to **Products page** → fetch call to `/api/products`. They go to **About Us**, then return to **Products** → no network call, data comes instantly from React Query cache.
4.  **State Management Cache (Redux/Zustand)**: When they add items to the cart, the cart state is stored in Redux. Every page (Home, Product, Checkout) instantly shows cart count → no server roundtrip needed.

Together, these layers make the experience buttery smooth:

- The shell loads instantly (thanks to browser + SW cache).
- The cart badge updates immediately (thanks to Redux).
- Navigating back to Products doesn't refetch (thanks to React Query).
- And if the user is offline, the app still works in a limited mode (thanks to the service worker).

This is exactly how big players like **Amazon, Flipkart, and Spotify** achieve that "instant" feeling.

## Takeaway

Caching on the frontend is not just one thing — it's a stack of layers. Each layer solves a different problem:

- Browser cache → static assets
- Service worker → offline & shell
- API client → server data reuse
- State management → global app state

And when combined, they create that magical speed.

**But beware:** Over-caching can lead to **stale data bugs**. Without proper observability, it's hard to pinpoint which caching layer is serving stale data if multi-level caching is applied.
