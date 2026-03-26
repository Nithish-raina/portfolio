---
title: "Web 101 — Part 1 Web vs. Application Servers: A Practical Guide for Developers"
description: "A hands-on, step-by-step tutorial covering their core differences, real-world examples."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*170_ERWwzBV-6_87m8lq5A.png"
date: 2025-08-08
series: "Web 101 Fundamentals"
seriesSlug: "web-101"
seriesPart: 1
tags: ["web", "http", "dns", "fundamentals"]
readingTime: "6 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/web-101-part-1-web-vs-application-servers-a-practical-guide-for-developers-050837ee3ce9"
---

![captionless image](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*170_ERWwzBV-6_87m8lq5A.png)

## What is a Web Server?

A **web server** is a hardware or software system that stores, processes, and delivers static files to a client (like your web browser). Its primary purpose is to efficiently serve static content such as **HTML, CSS, JavaScript, and image files**. These servers are lightweight and specifically optimized for delivering these files quickly and efficiently.

## Setting Up a Web Server with Apache2 and Ngrok

Here’s a step-by-step guide to setting up a basic web server on a Debian machine and making it accessible to the internet using ngrok.

**Step 1: Install and Start Apache2**
First, you’ll need to update your package list and install Apache2. The service typically starts automatically.

```
# Update your package list
sudo apt update
# Install Apache2
sudo apt install apache2
# Check the service status (optional)
sudo systemctl status apache2
```

### Step 2: Edit the Default Web Page

Next, navigate to the web root directory and edit the `index.html` file to display your message.

```
# Navigate to the web root directory
cd /var/www/html
# Open and edit the index.html file with nano
sudo nano index.html
# After opening, replace the content with your custom HTML and save.
# To save and exit in nano, press Ctrl+X, then Y, then Enter.
```

### Step 3: Expose Your Web Server to the Internet with Ngrok

Finally, download and configure ngrok to create a public URL for your web server.

```
# Download and install ngrok (this command might vary, check ngrok's official site for the latest)
curl -s https://ngrok-agent.s3.amazonaws.com/ngrok.sh | bash
# Add your authentication token (replace with your actual token)
./ngrok authtoken <YOUR_AUTH_TOKEN>
# Start ngrok to expose your web server on port 80
./ngrok http 80
```

You can also download the compressed ngrok file (a `.tgz` archive) directly from their site. After downloading, you'll need to **extract** its contents to a directory like `/usr/local/bin` to make the command available system-wide.

**Client-Server Flow for a Web Server:**

- **Client:** “Hey server, I need the `home.html` page, `styles.css`, and `main.js`."
- **Web Server:** “Sure, here you go. I’ll grab those files directly from my file system and send them over.”
- **Client:** (Receives the files and renders the page).

## How Web Servers Work in the Real World

In a production environment, the process is similar but with more robust steps. Instead of using ngrok, a domain name is pointed to the server’s public IP address via DNS records.

- **Hosting:** The server would be hosted on a cloud provider like AWS, Google Cloud, or DigitalOcean, or on a dedicated physical machine.
- **Domain & DNS:** A domain name (`yourdomain.com`) is registered, and its **DNS records** are configured to point to the server's public IP address. This is what allows users to access your site using a memorable URL instead of an IP address.
- **Security:** A **firewall** is configured to protect the server, and **SSL/TLS certificates** are installed to enable HTTPS, encrypting communication between the client and server.
- **Request Handling:** When a user types `yourdomain.com`, the DNS system translates this into the server's IP. The request then hits the web server (like Apache2 or Nginx), which locates the requested file (e.g., `/var/www/html/index.html`) and serves it back to the client.

## What is an Application Server?

An **application server** is a powerful software framework that goes beyond serving static files. Its main role is to handle **dynamic content** and execute **server-side logic,** handling **database connections** and executing queries, performing **file system operations** and other heavy computational tasks. **This is where most of the business logic resides**.

Examples of application servers include **Django** or **Flask** for Python, and runtimes like **Node.js**, **Bun**, or **Deno** for JavaScript. These frameworks provide the environment needed for your application’s business logic to run and interact with other services.

**Client-Server Flow for an Application Server:**

- **Client:** “Hey server, I need my profile page, which needs data about me from the database.”
- **Application Server:** “Okay, I’ve received your request. I’ll execute the server-side code to query the database, fetch your profile information, and then generate the HTML page with your data inside it. Here’s the complete, personalized page.”
- **Client:** (Receives the HTML with the data already populated and renders the page).

## Setting Up an Application Server with Node.js and Ngrok

Here is a step-by-step guide to setting up a simple Node.js application server and making it accessible to the internet.

### Step 1: Create a Simple Node.js Application

Next, create a new directory for your project and a simple Node.js file that will act as your application server. This server will listen on a specific port (e.g., 3000) and respond with a message.

```
const http = require('http');
const hostname = '127.0.0.1';
const port = 3000;

const server = http.createServer((req, res) => {
   res.statusCode = 200;
   res.setHeader('Content-Type', 'text/plain');
   res.end('Hello from application server!');
 });

 server.listen(port, hostname, () => {
   console.log(`Server running at http://${hostname}:${port}/`);
 });
```

### Step 2: Run the Application and Expose it with Ngrok

Now, run your Node.js application and use ngrok to expose its port to the internet.

```
# Start your Node.js application
node app.js
# Open a new terminal window or tab and use ngrok to expose port 3000
# (Ensure ngrok is installed and your auth token is added from the previous guide)
./ngrok http 3000
```

Your public ngrok URL will be displayed in the new terminal window. You can now share this URL for others to access your application server.

## How Application Servers Work in the Real World

In a production setting, you would not use ngrok. Your application would be deployed on a cloud platform or a dedicated server. A domain name would point to your server’s public IP address, and a **reverse proxy** (like Nginx or Apache) would sit in front of the Node.js application.

The reverse proxy would manage incoming traffic, handle SSL termination, and forward requests to your application running on its internal port (e.g., 3000). This setup provides better security, performance, and management capabilities, allowing you to run and scale your application more effectively.

## Web Server vs. Application Server

It’s now common for a **web server** to serve dynamic content using plugins or modules, and an **application server** to efficiently serve static files, blurring their traditional roles.

In a modern system, these servers often work together to handle a client’s request efficiently.

1.  A user’s request first reaches the **web server**.
2.  The web server analyzes the request. If it’s for static assets (like images or CSS files), it serves them directly from the file system.
3.  If the request is for dynamic content, the web server forwards it to the **application server**.
4.  The application server processes the business logic, interacts with a database, and generates the dynamic data.
5.  The application server sends this data back to the client, often via the web server.
