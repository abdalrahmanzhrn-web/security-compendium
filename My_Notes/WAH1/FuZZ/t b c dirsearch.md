# t b c dirsearch

```bash
dirsearch -u http://154.57.164.62:31570/

dirsearch -u http://154.57.164.62:31570/ -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt
```

***post::***

```bash
dirsearch -u http://154.57.164.62:31570/ -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -m POST
```

***if found*** : curl -you .....  -X POST

```bash
dirsearch -l optimized_dirsearch_targets.txt -e php,json,txt,bak,zip -o dirsearch_findings.txt
```

/home/kali/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt

```bash
ffuf -u <list> -w /home/kali/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt
```

-H "X-Forwarded-For: 127.0.0.1" -H "X-Forwarded-Host: 127.0.0.1"

list:
http://pgfhfghfghfghard.mx/FUZZ
http://prgfhfghfghgf.mx/FUZZ
