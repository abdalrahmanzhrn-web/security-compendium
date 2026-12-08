# IP rotate

needs AWS access_key & secret_key and **it works automatically with every request**

 If you want to test all combinations of two values

---

cloudflare bypass blogs:

https://www.browserless.io/blog/bypass-cloudflare-with-puppeteer

https://decodo.com/blog/how-to-bypass-cloudflare#gref

https://medium.com/@shahwarshah/bypassing-rate-limits-all-known-techniques-fffda37a7fa7

- **Wireshark:** To capture the raw network traffic and see exactly what bytes are sent when a login fails or succeeds.
- **Burp Suite Extensions:** Plugins like _NoPE Proxy_ (Non-HTTP Proxy Extension) or _Mitmproxy_ configured for raw TCP streams allow Burp to intercept and manipulate non-web traffic.

2. How the Protocol is Brute-Forced (Python/Custom Scripts)

Attackers rarely open the official software and manually click "Login" over and over. Instead, they write or use custom automated scripts (often in Python or Go) that mimic the software.

1. **Protocol Analysis:** A developer looks at how SmartPSS talks to the DVR. They reverse-engineer the "handshake" (the exact format of data required to say "Hello, I want to log in").
2. **Scripting the Request:** The script opens a direct raw TCP socket to the IP on port 37777 and sends the login packet containing a username and password guess.
3. **Reading the Response:** The script waits for the DVR's binary response (e.g., a specific byte sequence meaning `Login Failed` vs. `Login Successful`).
4. **Automation:** If you ignore the lockout limitations, the script loops through a text file of passwords, opening a new connection (or rotating IPs) for each guess.
