# Subdomains_gathering (find them subs)

1.securitytrails.com
ex :
hacker1: *.exodus.io      search in securitytrails: exodus.io

                                         **gather all
2.subdomainfinder.c99.nl
3.shrewdeye.app  (github check)
DNSDumpster

4.subfinder on linux: **# subfinder -d exodus.io    or   subfinder -d exodus.io -all   // subfinder -d exodus.io -all --recursive
.//edit its conf file: nano /root/.config/subfinder/provider-config.yaml ,, cd ~/.config/subfinder/
.//Add api example: securitytrails: [4gxjIwZlpGwVYTzhVhFqEPmkE3yGQN8K]
cens api: [REDACTED_API_KEY]

```bash
git api: [REDACTED_GITHUB_TOKEN]
```

5.assetfinder on linux : *echo "exodus.io" | assetfinder -subs-only

```python
Use excel + Notepad++ to filter everything
```
