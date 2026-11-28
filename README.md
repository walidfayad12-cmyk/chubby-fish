# Chubby Fish website

All the text, prices and photos live in two files, which you edit from the admin panel:

- `content/menu.json`: menu sections, dishes, prices, sold-out toggles, Chubby Lunch
- `content/site.json`: headline, about us, photo strip, hours, locations, reviews, links, Google listing

`index.html` only holds the layout. You never need to touch it for everyday changes.

## Editing (iPad, phone or laptop)

1. Go to **app.pagescms.org** and sign in with GitHub.
2. Open the `chubby-fish` repository.
3. Choose **Menu & prices** or **Website text & photos**, make your change, and tap **Save**.
4. The live site updates within about 1–2 minutes. Pull to refresh.

Handy things you can do:
- Mark a dish **Sold out / hide** to take it off the site without deleting it.
- **Hide this section** takes a whole menu section off the site (seasonal specials, for example).
- Drag sections and dishes to reorder them.
- Upload new photos straight from the iPad camera roll in any photo field.
- Switch the summer location (Faqra) or the reviews block on or off.

## One-time setup

1. Create a free GitHub account at github.com.
2. Create a **public** repository named `chubby-fish`, then upload these files to it (or let Claude push them).
3. In the repository, open **Settings → Pages**. Under **Source** choose *Deploy from a branch*, pick branch `main` and folder `/ (root)`, then **Save**.
   The site goes live at `https://<your-username>.github.io/chubby-fish/`.
4. Go to app.pagescms.org, sign in with GitHub, and when asked, install the Pages CMS app on the `chubby-fish` repository.

## Connecting your own domain later

Buy the domain (for example from Namecheap or Cloudflare). Then in **Settings → Pages → Custom domain**, enter it and add the DNS records GitHub shows you at your domain registrar. Tick **Enforce HTTPS** once it turns available.
