# shodaMRyoda

Scada/ICS/OT Hacking Using Shodan Offensive OSINT
Feel Free to Use these SHODAN DORKS to enhance your searches.

```text
ABB AC 800M
ABB RTU560
ABB RTU-Helpdesk
ABB SREA-01
ABB Webmodule
AKCP Embedded Web Server
A440 Wireless Modem
A850 Telemetry Gateway
addUPI Server
addVANTAGE
title:adcon
IPC@CHIP
Cimetrics Eplus Web Server
ISC SCADA Service HTTPserv:00001
Webvisu
Visu Remote Login
port:2455 operating system
3S-Smart Software Solutions
DELTA enteliTOUCH
i.LON
CIMPLICITY WebView
CIMPLICITY-HttpSvr
ProficyPortal
port:18245,18246 product:"general electric"
port:502
port:20000 source address
port:47808
port:44818
port:5094 hart-ip
GoAhead-Webs InitialPage.asp
Modbus Bridge
ModbusGW
PLC type
PLC name
Powerlink
SCADA
webSCADA
HMS AnyBus-S WebServer
eiPortal
EnergyICT RTU
port:20547 PLC
lantronix
lantronix port:9999
port:30718 lantronix
port:5006,5007 product:mitsubishi
Moscad ACE
MovWebClientX
ioLogik Web Server
port:4800 'Moxa Nport'
title:'NPort web console'
MoxaHttp
port:4800 'OnCell'

uni :: shodan.io/host/81.26.0.125

https://www.shodan.io/host/81.26.27.114

isp:"Kielce University of Technology"

isp:"Kielce University of Technology" os:"Linux"

isp:"Kielce University of Technology" product:"Hikvision IP Camera"

isp:"Kielce University of Technology" camera
build 181112

tst cam: 94.196.114.162
82.208.129.98

testing xp online: 89.22.208.234:1433

Server: Hikvision-Webs Last-Modified: 2019 port:80

Hikvision build 20 , 21

build 210702

vuln:CVE-2025-23048

isp:"Kielce University of Technology"

port:554

http://81.26.27.114:8080/
https://81.26.30.29/doc/page/login.asp?_1789072548802
http://81.6.179.52:8882/doc/page/login.asp?_1789072380020
http://81.26.27.114:8090/doc/page/login.asp?_1789072377608
http://81.26.27.114:8080/doc/page/login.asp?_1789072254018

How These Challenges Are Handled in Defensive Security Testing

When security analysts audit firmware or web interfaces using challenge-response mechanisms like this, they have to use specialized methods to handle the math:

- **Custom Scripting (The Python Approach):** Analysts typically bypass commercial GUI tools and write a custom python script using modules like `hashlib`. The script handles the entire loop systematically:
    1. It loops through a wordlist text file.
    2. For _every single word_, it sends a `GET` request to the `/capabilities` endpoint to grab the active challenge.
    3. It immediately runs the 100-round SHA-256 loop on the machine to generate the valid hash.
    4. It fires the `POST` request with the correct format. [[1](https://feedly.com/cve/CVE-2020-7057), [2](https://www.freecodecamp.org/news/how-to-perform-secure-hashing-using-pythons-hashlib-module/), [3](https://www.reddit.com/r/Hikvision/comments/1hw3teb/isapi_api_requests_using_token/)]
- **Advanced Burp Suite Extensions:** To use Burp Suite for this, an analyst cannot use the basic interface. They have to use advanced scripting extensions like **Macro Rules** or write a custom **Turbo Intruder** script. This forces Burp Suite to intercept its own requests, calculate the 100-round signature using the extension, and alter the payload on the fly before it hits the network wire.

    [[1](https://portswigger.net/web-security/race-conditions/lab-race-conditions-bypassing-rate-limits), [2](https://portswigger.net/support/using-burp-to-brute-force-a-login-page)]

are you sure it the 100 round sha ??

google AI:   what the hell type of an encoding is this for admin123?
```
