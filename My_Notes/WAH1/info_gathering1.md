# info_gathering1

***1.*** Xmind : [app to manage all the big chunk of Info]

*probably no1:*** https://www.osint.industries/

*.* **information about the** ***company and clients , employees, emails, leaks, last updates, ip, domains, CIDR , ASN***

***.* Gather information about employees as their usernamesfromlinkedin,twitter**

**.ex: site:linkedin.com intext:Rockstar Games  ,, site:rockstargames.com

**emails(alts exist cause it is paid)**: https://hunter.io/

**gem**: https://osintframework.com/  ***(covers many stuff)  ,, acquisitions +emails+ more info (free trial(leaks)):*** https://www.crunchbase.com/

exploited: [Zone-H.org - Unrestricted information | Special Defacements archive](https://www.zone-h.org/archive/special=1?hz=1)

eye to the dark ***(free trial(leaks)+ (full info))***: [Dark Web Report - SOCRadar Labs](https://socradar.io/labs/app/dark-web-report/results/31fa1de667494a30aea7a10f18fe351e?domain=exodus.io)

eye ***(cheap but good(leaks))*** : https://app.dehashed.com/search

***IDK but big***: https://aleph.occrp.org/

**Asn**: [A number multi_national corps have that defines all their shit]
"For example:Swisscom ltd has AS3303"  ,, **search for it**: take two interactive asn

```bash
search with AS46555 in : [bgp.he.net]
```

**censys**: host.autonomous_system.asn:202196
**shodan**: asn:AS46555
Another search engines forASN:
▪Fofa.info
▪Netlas.io

lets say you got this range: [104.255.104.0/22] > 32-22 > 2^10 > 1024-2 = range of ips

email:
app.prospeo.io
newapp.anymailfinder.com
app.snov.io **::**
**,,**: Once you gathered theemails ,go to the next step to seeif any of them is leaked before in attacks
Go to
https://haveibeenpwned.com/

***gem telegram search (Po prostu2):*** *30 Resources to Check for Leaked Email Data and Information ⁍     +    write in telegram: database_lookup  +  Osint Losena have everyshit*

**kali**:

```bash
whois swisscom.com
```

**for tech:**

```bash
whatweb booking.com    +    wappalyzer
```

[nslookup booking.com]
*then*
https://viewdns.info/ (to check domains on that ip)

***subdomain vip part (to find more shit from cidr using hakrevdns):***

1. apt update && apt install -y golang-go git
2. go install github.com/hakluke/hakrevdns@latest
3. ls /root/go/bin/
4. apt install prips
5. cp /root/go/bin/hakrevdns /usr/local/bin/
6. prips 104.255.104.0/22 | hakrevdns -r 8.8.8.8 -d
7. [Better:] go install -v github.com/projectdiscovery/mapcidr/cmd/mapcidr@latest
8. (root㉿kali)-[~/go/bin]
└─# mv /root/go/bin/* /usr/local/bin/
9.  [better:] mapcidr -cidr 37.10.30.0/23 | hakrevdns -d -r 8.8.8.8
