# Dom invader t001

1. open browser in burp
2. go to extentions and pin the Dom invader
3. turn On & reload
4. turn on all options
5. paste target address
6. wait
7. right click to inspect and go to dom invader

---

### WHEN TO USE DOM INVADER

|Scenario|Use|
|---|---|
|Single‑page apps (React, Angular, Vue)|Always – most DOM logic is client‑side.|
|Pages with hash (`#`) or URL parameters|Always – they are common sources.|
|PostMessage listeners|Enable Message monitoring.|
|Custom JavaScript with `eval`, `innerHTML`|Augmented DOM catches these.|
|Prototype pollution|Enable detection – it's often missed.|
