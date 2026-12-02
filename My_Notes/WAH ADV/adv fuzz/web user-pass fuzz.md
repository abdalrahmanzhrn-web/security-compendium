# web user-pass fuzz

```bash
sudo apt install tor
```

nano /etc/tor/torrc

Add new line

SocksPort 9050

SocksPolicy accept *

---
check your ip:

```bash
curl --socks5-hostname localhost:9050 https://api.ipify.org/
```

**now you have just 2 ips to solve this:**

```bash
sudo apt install tmux
```

tmux new -s tor
while true; do pkill -HUP tor; sleep 1; done  [and leave it working in a different tab]

tmux new -s tor-rotate
Inside the tmux window, paste this loop:
while true; do pkill -HUP tor; echo "[+] Tor Circuit Rotated"; sleep 10; done

---
default: ffuf -you "http://13.36.87.97/FUZZ" -w /home/kali/SecLists/Discovery/Web-Content/api/api-endpoints-res.txt -mc 200,201,301,302,401,403 -t 10 -rate 25 -c

api-seen-in-wild.txt
api-endpoints.txt

---

**analyze request in repearter**:
POST /rest/user/login HTTP/1.1
Host: 192.168.20.120:3000
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:123.0) Gecko/20100101 Firefox/123.0
Accept: application/json, text/plain, */*
Content-Type: application/json
Content-Length: 46
Cookie: language=en; welcomebanner_status=dismiss; cookieconsent_status=dismiss; continueCode=a

{"email":"**USER**","password":"**PASS**"}

**how to ffuf works now**:

```bash
ffuf -request fuzzing_login.txt -request-proto http -w passwords.txt:PASS -x socks5://127.0.0.1:9050

ffuf -w hfuzz.txt -u https://hackerone.com/FUZZ -x socks5://127.0.0.1:9050 -t 5 -rate 5 -H "User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:109.0) Gecko/20100101 Firefox/113.0"
```

*tip*: Adding **filter flags** (like `-fc 200` or `-fs 42`) to easily spot successful login attempts in the terminal output

***for nuclei too***: nuclei -you https://hackerone.com -p socks5://127.0.0.1:9050

**refr**: https://infosecwriteups.com/bypass-rate-limit-request-fuzzing-etc-with-tor-3a285f3980d2

---

Approach 2: Tor + ffuf (The Large IP Pool)

Using `ffuf` (a Go-based fuzzer) directly through a single Tor proxy doesn't work well because Tor keeps the same "exit node" (IP) for several minutes. To make it rotate per request, you have to build a load-balanced proxy chain (e.g., spinning up 10-20 Tor instances on different ports using `tmux`, and balancing them with `HAProxy`).

- **Why it's better:** It bypasses standard data-center IP blocks since Tor exit nodes are run by residential and independent volunteers.
- **The Catch:** Tor is notoriously slow. If you attempt high-concurrency brute-forcing (`ffuf -t 50`), the Tor circuits will bottleneck, drop packets, and return HTTP 504 gateway errors, corrupting your test results.

---

🛠️ Strategic Summary: Which should you use?

1. **Use AWS IP Rotate if:** The target application is a standard web app without strict enterprise-grade WAF blocklists against AWS, and you need to finish the brute-force test quickly.
2. **Use Tor + ffuf if:** The target blocks AWS entirely, and you have the patience to run a slower, highly throttled brute-force attack over a longer period of time.

---

The Defensive Perspective (What to watch out for)

During a professional assessment, a mature target will often defeat **both** methods. Modern rate limiting does not rely solely on IPs. Effective defenses track:

- **Session Cookies / Bearer Tokens**: Even if the IP changes, the session identifier remains identical.
- **JA3/JA4 Fingerprints**: The cryptographic fingerprint of Burp's or ffuf's TLS handshake stays constant across all IPs.
- **Behavioral Anomalies**: Requesting the login endpoint 50 times per second from 50 different countries triggers immediate global threshold alerts.

**Vip golden setup**: Residential Proxies

Provider TierExamplesAverage Price (Pay-As-You-Go)Notes**Budget / Value**DataImpulse, IPRoyal**$1.00 – $2.00 per GB**Great for beginners, small bug bounty hunters, and testing.**Mid-Tier**Decodo/Smartproxy, Webshare**$3.00 – $5.00 per GB**Highly reliable IP pools with easy dashboard setups.**Premium Enterprise**Bright Data, Oxylabs**$4.00 – $8.00 per GB**Massively scalable, used by corporations, very hard for WAFs to detect.

Webshare's Free Tier

---

plan Z :

**Playwright Stealth**, **Undetected-Chromedriver**

```text
[Nodriver](https://github.com/ultrafunkamsterdam/nodriver) is currently one of the strongest tools for this because it communicates with Chrome directly via the debugging protocol, leaving almost zero automated signatures for DataDome to catch.

A simple automation script reads your list line-by-line, uses a real browser context to see if the file actually loads, and saves the successful ones to a file that `nuclei` can use. Because it operates inside a genuine Chrome instance, DataDome allows the traffic through without triggering a block.

Using a stealth browser framework like `Nodriver` or `Playwright + Stealth` is **the strongest possible method against all modern WAFs**, not just DataDome

work: write a **Python script utilizing Nodriver** that handles this exact stealth filtering process to filter statuses and Outputs etc

A standard headless Chrome tab running a stealth payload uses roughly 150 MB to 250 MB of RAM. Running 10 tabs at once will consume around **2 GB to 2.5 GB of RAM** : **Recommended Concurrency:** You can safely set **`CONCURRENT_TABS = 8`** to **`10`** inside the Python script

We are using **Nodriver**

Modern firewalls look for a specific browser variable called `navigator.webdriver`. If that variable is present, the WAF immediately knows a script is running and blocks it
```
Step 1: Update System Packages

bash
```

sudo apt update && sudo apt upgrade -y

```
Use code with caution.

Step 2: Ensure Google Chrome is Installed

Nodriver requires an actual copy of Google Chrome to launch its stealth tabs. If you only have Firefox, install Chrome using these lines:

bash
```

wget https://google.com
sudo apt install ./google-chrome-stable_current_amd64.deb -y

```
Use code with caution.

Step 3: Set Up a Python Virtual Environment

Creating a virtual environment ensures your dependencies stay separated and clean.

bash
```

sudo apt install python3-venv python3-pip -y
python3 -m venv target_filter_env
source target_filter_env/bin/activate

```
Use code with caution.

Step 4: Install Nodriver

With your virtual environment active, install the framework directly:

bash
```

pip install nodriver

```
Use code with caution.

Once installed, you can save the multi-tab Python script provided in the previous message into a file named `filter.py`, place your URLs into `raw_urls.txt`, and execute it by running:

bash
```

python3 filter.py

- Safe stealth limit for a single IP against DataDome
- A lock to ensure only one tab writes to the text file at a time
- Open a dedicated tab for this URL
- Allow WAF challenge to settle
- WAF and 404 identification
- Clean up the tab to free memory
- Schedule all target checks across the tab pool

```
import asyncio
import nodriver as uc

INPUT_FILE = "raw_urls.txt"
CLEAN_OUTPUT = "cleaned_for_nuclei.txt"
CONCURRENT_TABS = 4

write_lock = asyncio.Lock()

async def check_url(browser, url, semaphore):
    async with semaphore:
        page = None
        try:

            page = await browser.create_tab()
            print(f"[?] Probing: {url}")

            await page.goto(url, timeout=12)
            await asyncio.sleep(3)

            content = await page.get_content()
            title = await page.evaluate("document.title")

            waf_signatures = ["datadome", "captcha", "cloudflare", "checking your browser", "access denied"]
            if any(sig in content.lower() or sig in title.lower() for sig in waf_signatures):
                print(f"[-] WAF DETECTED: {url}")
                return

            if "404" in title or "not found" in content.lower()[:200]:
                print(f"[-] DEAD (404): {url}")
                return

            if len(content) > 100:
                print(f"[+] ALIVE: {url}")
                async with write_lock:
                    with open(CLEAN_OUTPUT, "a") as out:
                        out.write(url + "\n")

        except Exception as e:
            print(f"[-] TIMEOUT / ERROR: {url}")
        finally:
            if page:
                try:
                    await page.close()
                except Exception:
                    pass

async def main():
    browser = await uc.start()

    with open(INPUT_FILE, "r") as f:
        urls = [line.strip() for line in f if line.strip()]

    semaphore = asyncio.Semaphore(CONCURRENT_TABS)

    tasks = [check_url(browser, url, semaphore) for url in urls]
    await asyncio.gather(*tasks)

    print(f"\n[!] Complete! Clean entries ready for Nuclei in {CLEAN_OUTPUT}")
    await browser.stop()

if __name__ == "__main__":
    asyncio.run(main())
