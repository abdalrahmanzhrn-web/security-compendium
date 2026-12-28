# Automated Discovery

```text
zahranSatosh@htb[/htb]$ git clone https://github.com/s0md3v/XSStrike.git
zahranSatosh@htb[/htb]$ cd XSStrike
zahranSatosh@htb[/htb]$ pip install -r requirements.txt
zahranSatosh@htb[/htb]$ python xsstrike.py

XSStrike v3.1.4
...SNIP...
```

We can then run the script and provide it a URL with a parameter using `-u`. Let's try using it with our `Reflected XSS` example from the earlier section:

`zahranSatosh@htb[/htb]$ python xsstrike.py -u "http://SERVER_IP:PORT/index.php?task=test"`
