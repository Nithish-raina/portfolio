---
title: "Web 101 - Part 2 - Beyond the Basics: Choosing the Right Rendering Method for Your App"
description: "Web rendering is simply the process of converting your website's code into a visible web page that you can interact with. Learn about CSR, SSR, and SSG."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*-ARoSo4bvwXgZGxp2FyAzA.png"
date: 2026-03-26
series: "Web 101 Fundamentals"
seriesSlug: "web-101"
seriesPart: 2
tags: ["web", "rendering", "CSR", "SSR", "SSG"]
readingTime: "4 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/web-101-part-2-beyond-the-basics-choosing-the-right-rendering-method-for-your-app-13fa0e4786bd"
---

![Rendering Methods](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*-ARoSo4bvwXgZGxp2FyAzA.png)

Web rendering is simply the process of converting your website's code into a visible web page that you can interact with.

During web rendering, your browser performs a series of steps to turn code into a visible web page:

### 1. Parsing the Code

First, the browser reads and interprets the raw **HTML, CSS, and JavaScript** files it receives. It uses this code to build two key data structures in memory.

- **Building the DOM (Document Object Model)**: The parsed HTML is used to create a **DOM tree**, which is a logical tree-like representation of the page's structure and content.
- **Building the CSSOM (CSS Object Model)**: The CSS code is parsed to create the **CSSOM tree**, which holds all the styling rules for the elements in the DOM.

### 2. Rendering the Tree

The browser then combines the **DOM tree** and the **CSSOM tree** to form a **render tree**. This tree contains only the elements that will be visible on the page, along with their final styles.

### 3. Layout

The browser calculates the precise size and position of every visible element on the page.

### 4. Painting

Finally, the browser takes the render tree and the layout information to actually **"paint"** the pixels onto the screen. This is the process of drawing the visual elements like text, colors, borders, and images in their correct positions.

Once painting is complete, the page becomes visible and interactive to the user. Choosing the right rendering strategy is a crucial business decision, as a slow-loading page can cause users to leave, resulting in lost customers.

Let's discuss these strategies to understand which is best for different use cases.

## Client side rendering (CSR)

Client-Side Rendering is a rendering strategy where the bulk of the page content is generated directly in the user's browser using JavaScript. When a user requests a page, the server sends a minimal HTML file that acts as a container, along with a JavaScript bundle. It is the JavaScript's job to fetch the data and build the final page structure in the browser.

### The Request-Response Flow

1.  **Request**: The client (your browser) requests the webpage.
2.  **Initial Server Response**: The server sends a basic `index.html` file, which is often nearly empty. Crucially, it also sends a large **JavaScript bundle** for the framework (like React).
3.  **Loading Screen**: At this point, the browser has an empty HTML file and starts downloading and parsing the JavaScript. To avoid a blank screen, a loader or spinner often appears to inform the user that something is happening and this would be the First Contentful Paint (FCP).
4.  **React Takes Control**: Once the JavaScript bundle is fully loaded and executed, the React framework takes control. It begins to fetch the necessary data from the server via API calls.
5.  **Final Rendering**: Using the fetched data, React builds the complete user interface and inserts it into the empty HTML container. The loader disappears, and the user can now see and interact with the full content of the page.

### Advantages

**How do pages feel faster after the initial load?** After the first page load, subsequent navigation is lightning-fast. Frameworks like React use an external library like `react-router` which leverages the browser's native **History API**. This API allows the application to change the URL without a full server request. React then simply fetches new data and updates the page, creating a seamless single-page application (SPA) experience.

### Disadvantages

- **How does it negatively impact SEO?** Search engine crawlers initially see a mostly empty HTML page. This can make it difficult for them to index your content, potentially hurting your search engine ranking.
- **How does it lead to a long initial load time?** The initial load can be slow because the browser has to download a large JavaScript bundle before it can even begin to show any content. This can lead to a poor user experience.

## Server-Side Rendering (SSR)

Server-Side Rendering is a rendering strategy where the server generates the full, ready-to-display HTML page for each user request. Instead of sending an empty HTML container, the server compiles all the necessary data and a complete page structure and sends it to the browser. The browser can immediately display this content while the JavaScript downloads and takes over to make the page interactive.

### The Request-Response Flow

1.  **Request**: The client requests a webpage.
2.  **Server Processing**: The server immediately fetches all required data (e.g., from a database), executes the application code and compiles a complete HTML page with all the content already in place.
3.  **Initial Server Response**: The server sends a fully-formed HTML file. At this stage, the page is immediately visible to the user.
4.  **JavaScript Takeover (Hydration)**: The browser downloads the JavaScript bundle. Once the JavaScript is fully loaded and executed, it attaches event listeners and makes the page interactive. This process of the JavaScript "taking over" the static HTML is known as **hydration**.

### Advantages

- **How does it improve SEO?** Search engine crawlers receive a fully rendered HTML page with all the content already present.
- **How does it lead to a fast First Contentful Paint (FCP)?** The user sees content almost instantly. Because the server sends a complete HTML page, the browser doesn't have to wait for JavaScript to download and execute before displaying content.

### Disadvantages

- **How does it increase server load?** It must generate a new, complete HTML page each time, which can put a heavy load on your server, especially with a high volume of traffic.
- **How does it lead to a less fluid user experience?** With SSR, every time a user navigates to a new page, the browser has to make a full request to the server, resulting in a complete page reload. This can feel slow and disrupt the user experience.

## Static Site Generation (SSG)

Static Site Generation is a rendering strategy where your website's pages are pre-built into static HTML, CSS, and JavaScript files at build time. This happens long before a user ever requests the page. The server's only job is to serve these pre-built, static files when requested. There's no server-side processing at the time of the request.

### The Request-Response Flow

1.  **Build Time**: When you deploy your application, a Static Site Generator (like Next.js or Gatsby) fetches all the necessary data and pre-renders every page of your site into a complete, static HTML file.
2.  **Request**: A client requests a webpage.
3.  **Server Response**: The server, which is typically a Content Delivery Network (CDN) or a hosting provider's server, simply delivers the pre-built HTML, CSS, and JavaScript files to the browser.
4.  **Final Rendering**: The browser receives a fully-formed page and displays it instantly.

### Advantages

- **How does it provide unparalleled speed?** Because all pages are pre-built and served as static files, there is no server-side processing or database querying at runtime. This results in incredibly fast load times and a near-instant user experience.
- **How is it great for SEO?** Just like SSR, search engine crawlers are served a fully-formed HTML page with all content immediately available, leading to excellent SEO performance.

### Disadvantages

- **How is it not suitable for dynamic content?** SSG is not a good fit for content that changes frequently. If you have an application that requires real-time data or user-specific content (e.g., a dashboard or a stock tracker), you would need to rebuild and redeploy the entire site every time the data changes.
- **How does it increase build time with a lot of pages?** The time it takes to build your entire site can become very long if you have thousands of pages. This can slow down your development workflow and deployment process.

## Final Thoughts: Choosing the Right Rendering Strategy

**Client-Side Rendering (CSR)** — **Interactive web applications** like dashboards, social media feeds, or single-page apps where a fast initial load is less critical than a fluid user experience after the first page.

**Server-Side Rendering (SSR)** — **Content-heavy websites** like blogs, news sites, or e-commerce stores where SEO is a top priority and content needs to be immediately visible to users and search engines.

**Static Site Generation (SSG)** — **Marketing pages, documentation, or portfolios** where content is mostly static and rarely changes. This offers the best possible performance and security.
