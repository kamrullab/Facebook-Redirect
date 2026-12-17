# StrangersBD Facebook Redirect

An instant redirect to the **KamrulXsys** Facebook profile.

Site URL: <https://strangersbd.pages.dev/>

- Android: tries to open the Facebook app, then falls back to the website.
- iPhone/iPad: uses Facebook's universal HTTPS link, allowing iOS to open the app when supported.
- Desktop: opens the Facebook website.
- JavaScript disabled: redirects through an immediate HTML meta refresh.

## Deploy

Host `index.html` on any static hosting service, such as Cloudflare Pages, GitHub Pages, Netlify, or Vercel.
