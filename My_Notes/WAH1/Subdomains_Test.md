# Subdomains_Test

*usage1:*
We will use Virtual host Technique
▪
We will fuzz the ip to know all subdomains hosted
on it and then try to find that hidden sudomain
▪
We will use tool called ffuf
You can install it by
*apt install ffuf
* *git clone --depth 1 https://github.com/danielmiessler/SecLists.git

https://wordlists.assetnote.io/

```bash
ffuf usage:                     ,,
```

```python
ffuf -u https://FUZZ.exodus.com -w /home/kali/SecLists/Discovery/DNS/subdomains-top1million-110000.txt -fc 403
```

---
*vip usage:*                 target: Local sub           tip: filter false positive

```python
ffuf -u https://exodus.com -H "Host: FUZZ.exodus.com" -w /home/kali/SecLists/Discovery/DNS/subdomains-top1million-110000.txt -fs 4509,151
```

*then*

- ping ffuf.me

```python
(root㉿Chico)-[/home/kali]
└─
PING ffuf.me (159.65.212.111)
```

```python
127.0.0.1       localhost
127.0.1.1       Chico.com
159.65.212.111  www.torrent.ffuf.me
```
