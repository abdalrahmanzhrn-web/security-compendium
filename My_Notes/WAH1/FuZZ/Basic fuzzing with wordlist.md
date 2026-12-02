# Basic fuzzing with wordlist

```bash
ffuf -u http://154.57.164.76:30442/webfuzzing_hidden_path/FUZZ -w SecLists/Discovery/Web-Content/raft-medium-directories.txt
```

or: -w /home/kali/SecLists/Discovery/Web-Content/common.txt

```bash
ffuf -u http://154.57.164.76:30442/webfuzzing_hidden_path/flag/FUZZ -w /home/kali/SecLists/Discovery/Web-Content/common.txt -e .txt,.php,.html -fc 403
```

---

to see shit inside ::

```bash
curl http://154.57.164.76:30442/webfuzzing_hidden_path/flag/flag.html
```

wordlists :

* *git clone --depth 1 https://github.com/danielmiessler/SecLists.git

https://wordlists.assetnote.io/
