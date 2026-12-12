# The Thin Hour: teaser site

A single static page. No build step: `index.html`, `favicon.svg`, `images/`, and `.nojekyll`.

## 1. Put it on GitHub Pages

1. Create a **public** repository on GitHub (Pages is free only for public repos on a free account), e.g. `thethinhour-site`.
2. Upload every file in this folder to the repository root (the "Add file → Upload files" button works fine; include the `images` folder).
3. Repository **Settings → Pages**: Source "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
4. After a minute the site is live at `https://<your-username>.github.io/<repo-name>/`.

## 2. Connect the newsletter

Open `index.html`, find `NEWSLETTER SETTINGS` near the bottom, and fill in two values:

```js
const NEWSLETTER = { provider: "kit", id: "1234567" };
```

| Provider | `provider` | `id` |
|---|---|---|
| Kit (ConvertKit) | `"kit"` | the form's number, from Kit → Grow → Landing Pages & Forms → your form → Publish → HTML (it's in `app.kit.com/forms/NUMBER/subscriptions`) |
| Buttondown | `"buttondown"` | your Buttondown username |
| Mailchimp | `"mailchimp"` | the full `action="..."` URL from Mailchimp's embedded form code |

Optional: in your provider's form settings, set the "after subscribe" redirect to `https://yourdomain.com/#thanks` and the page will show a thank-you line.

## 3. Add your custom domain (when you buy one)

1. In the repo: **Settings → Pages → Custom domain**, type `thethinhour.com` (your domain), Save. GitHub adds a `CNAME` file to the repo for you.
2. At your domain registrar's DNS settings, add:
   - Four **A** records for `@` (the bare domain):
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Optional IPv6 **AAAA** records for `@`:
     `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - One **CNAME** record for `www` pointing to `<your-username>.github.io`
3. Wait for DNS (minutes to a few hours), then tick **Enforce HTTPS** on the Pages settings screen.
4. Recommended: verify the domain under your GitHub account **Settings → Pages → Add a domain**, which stops anyone else claiming it on GitHub.

After the domain works, change `og:image` in `index.html` to the full URL (`https://yourdomain.com/images/og.jpg`; it currently points at the github.io address) so link previews on Instagram, iMessage and Facebook show the photo.
