# gospider cmd

inside the working foler:

```text
mkdir -p track1_gospider && gospider -S targets.txt -d 3 --js --sitemap --robots -t 10 -c 5 -o track1_gospider
```

inside working too:

```bash
grep -hroE "https?://[^ ]+" ./track1_gospider | sort -u > pristine_urls.txt
```

```bash
grep -hroE "https?://[^ ]+" ./single_gospider | sort -u > pristinesingle_urls.txt
```
