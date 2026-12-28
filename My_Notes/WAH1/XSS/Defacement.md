# Defacement

## Changing Background

Let's go back to our `Stored XSS` exercise and use it as a basis for our attack. You can go back to the `Stored XSS` section to spawn the server and follow the next steps.

To change a web page's background, we can choose a certain color or use an image. We will use a color as our background since most defacing attacks use a dark color for the background. To do so, we can use the following payload:

        html
`<script>document.body.style.background = "#141d2b"</script>`

---

Another option would be to set an image to the background using the following payload:

        html
`<script>document.body.background = "https://www.hackthebox.eu/images/logo-htb.svg"</script>`

---

## Changing Page Title

We can change the page title from `2Do` to any title of our choosing, using the `document.title` JavaScript property:

        html
`<script>document.title = 'HackTheBox Academy'</script>`
