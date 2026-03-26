---
title: "Web Security 101: Part 8 - Server-Side Injection"
description: "Learn about Server-Side Injection (Command/OS Injection and Code Injection) and how to mitigate it using safe functions, least privilege, and sandboxing."
image: "https://miro.medium.com/v2/resize:fit:1400/format:webp/1*IFLFQzuwmEW5h7UcuAJjOA.png"
date: 2026-03-26
series: "Web Security 101"
seriesSlug: "web-security-101"
seriesPart: 8
tags: ["web", "security", "injection", "server"]
readingTime: "4 min read"
featured: false
mediumUrl: "https://medium.com/@nithishraina0323/web-security-101-part-8-server-side-injection-81f5e53bf0cb"
---

![Server-Side Injection](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*IFLFQzuwmEW5h7UcuAJjOA.png)

## The Pain Point

Your app has a feature where admins can ping a website to check its status. Code: `exec("ping -c 1 " + url)`

It works great. Then, one day, your entire database is deleted. The logs show a ping request came in. But instead of a URL like `google.com`, the input was: `google.com; rm -rf /`

You didn’t just run a ping. You ran a ping, then you ran a delete command. How did a simple feature destroy your infrastructure?

## 1. What is Server-Side Injection?

Client-side attacks (XSS) hurt the user. Server-side attacks hurt the company and infrastructure. It happens when your application takes user input and concatenates it directly into a system command or code evaluation.

**The Golden Rule:** Data is not Code. Never mix them.

## 2. The Ways of Injection

**A. Command Injection (OS Injection)** This occurs when you use functions like `exec()`, `system()`, or `spawn()` with unsanitized input.

- **Vulnerable (Node.js):**

```javascript
const { exec } = require('child_process');
// user_input = "test.txt; cat /etc/passwd"
// The shell sees the ';' and executes two commands
exec('cat ' + user_input, (error, stdout) => { ... });
```

- **Result:** The attacker reads your system password file.

**B. Code Injection (Eval)** Using `eval()` is almost always a crime. It treats text as programming instructions.

- **Vulnerable:** `eval("val = " + userInput);`
- **Attack:** `userInput = "require('fs').unlinkSync('server.js')"`
- **Result:** The attacker just deleted your source code file.

## 3. Mitigation: Defense in Depth

You cannot rely on just **“cleaning”** the input.

### Strategy A: Avoid Dangerous Functions (The Code Level)

- **Stop using `exec()`:** This spawns a shell (bash/cmd), which understands dangerous characters like `|`, `;`, `&&`.
- **Use `execFile()` or `spawn()`:** These functions treat arguments as an array of strings, not a command string.

```javascript
// SAFE: Node.js treats 'rm -rf /' as a FILENAME, not a command.
// It tries to find a file literally named "google.com; rm -rf /" and fails.
execFile('ping', ['-c', '1', userInput], ...);
```

- **Kill `eval()`:** There is almost never a reason to use `eval`. If you need dynamic logic, use a safe parser or a predefined switch statement.

### Strategy B: Principle of Least Privilege (The User Level)

If an attacker does manage to inject a command, what can they do?

- **Don’t run as Root:** Never run your Node/Python/Java server as `sudo` or `root`. Create a dedicated user (e.g., `www-data`) with zero permissions.
- **Limit File Access:** That user should only have `read` access to the code and `write` access to `tmp/` logs. It shouldn't be able to delete the database or modify system files.

### Strategy C: Sandboxing (The Architecture Level and the best way)

Sometimes your app needs to run code (e.g., a “LeetCode” clone or a PDF generator). In this case, assume the code is malicious.

- **Use Containers (Docker):** Run the dangerous task inside a throwaway Docker container with no network access.
- **Disallow Network:** Use firewall rules to ensure the script cannot call home or scan your internal network.

## The Mystery Solved: The Deleted Database

Remember the ping tool that nuked the server?

**How this knowledge saves you:** The attack succeeded because you used `exec()`, which opened a shell, and you ran the web server as `root`, which gave the shell permission to delete everything.

**The Fix:**

1.  You switched to `execFile('ping', [url])`. Now, sending `; rm -rf` just returns "Host not found."
2.  You created a user named `app-user` with no permissions. Even if the command ran, it would say: "Permission denied."
