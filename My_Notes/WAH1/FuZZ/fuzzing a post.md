# fuzzing a post

```bash
ffuf -u http://154.57.164.70:30167/post.php -X POST -H "Content-Type: application/x-www-form-urlencoded" -d "y=FUZZ" -w /home/kali/SecLists/Discovery/Web-Content/common.txt  -mc 200 -v
```

---

```bash
curl -X POST http://154.57.164.70:30167/post.php -d "y=SUNWmc"
```

HTB{chito}

---
---
**Unknow param name ::**

```bash
ffuf -u http://154.57.164.70:30167/post.php -X POST -H "Content-Type: application/x-www-form-urlencoded" -d "FUZZ=test" -w /home/kali/SecLists/Discovery/Web-Content/burp-parameter-names.txt -fs [baseline_size]
```

**You use a specific wordlist** like `burp-parameter-names.txt`(which contains thousands of common variable names like `id`, `username`, `debug`, `cmd`, `y`, `action`)

**FFUF Command:** You must change the `Content-Type`header to `application/json`, or the server will ignore you.
