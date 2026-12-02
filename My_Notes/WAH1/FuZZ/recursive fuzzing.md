# recursive fuzzing

```bash
ffuf -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -ic -v -u http://IP:PORT/FUZZ -e .html -recursion

ffuf -w /usr/share/seclists/Discovery/Web-Content/directory-list-2.3-medium.txt -ic -u http://IP:PORT/FUZZ -e .html -recursion -recursion-depth 2 -rate 500
```

http://154.57.164.81:31794/recursive_fuzz/

```bash
ffuf -w /home/kali/SecLists/Discovery/Web-Content/directory-list-2.3-medium.txt -ic -v -u http://154.57.164.81:31794/recursive_fuzz/FUZZ -e .html -recursion
```
