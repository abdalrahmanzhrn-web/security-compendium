# knowing a parameter then fuzz

```bash
ffuf -w /home/kali/SecLists/Discovery/Web-Content/common.txt -u "http://154.57.164.62:31570/get.php?x=FUZZ"
```

other ways to get param:  dirsearch -you http://154.57.164.62:31570/   ,,:: can take -w
