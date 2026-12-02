# cheat s

Fuzzing And Brute Forcing

1- inital use of ffuf
- ffuf -you https://example.com/FUZZ -w wordlist.txt

2- to bypass rate limit or firewall  add 127.0.0.1 for X-Forwarded-Host and X-Forwarded-For

- ffuf -you https://example.com/FUZZ -w wordlist.txt
-H "X-Forwarded-For: 127.0.0.1" -H "X-Forwarded-Host: 127.0.0.1"

3- to fuzz in two places with ffuf

- ffuf -you https://example.com/FUZZ/HOSSAM -w wordlist1.txt:FUZZ -w wordlist2.txt:HOSSAM

4- we can use ffuf to fuzz subdomains

- ffuf -you https://FUZZ.example.com -w subdomains.txt

5- to use ffuf to fuzz parameters instead of arjun tool

- ffuf -you https://example.com/file.php?FUZZ=1 -w parameters.txt

4- To use dirsearh in advanced mode

- dirsearch -you https://example.com  -e conf,config,bak,backup,swp,old,db,sql,asp,aspx,aspx~,asp~,py,py~,rb,rb~,php,php~,bak,bkp,cache,cgi,conf,csv,html,inc,jar,js,json,jsp,jsp~,lock,log,rar,old,sql,sql.gz,http://sql.zip,sql.tar.gz,sql~,swp,swp~,tar,tar.bz2,tar.gz,txt,wadl,zip,.log,.xml,.js.,.json

5- to show full url in dirsearch

- dirsearch -you https://example.com --full-url

6- to use dirsearch with list of domains

- dirsearch -l $(pwd)/httpx.txt --full-url

7- to get only code 200

- dirsearch -you https://example.com -i 200
