# You-R-Here site split — what's done and what's left

## What I already did

**New front-facing site** — built and ready in the `you-r-here-site.zip` file (and as individual files) I sent you. It's a small static site: home/about page with the "It's your life. Curate it." tagline, Privacy, Terms, Cancellation, and Support pages (carried over verbatim from the legacy site's legal text, just restyled to match), and a small "Log in" link in the top-right corner on every page pointing to `https://app.you-r-here.com`.

**Legacy repo (`you-r-here`)** — untouched except for two new files added to `scripts/`: `setup-app-subdomain.sh` and `setup-app-subdomain.js`. Nothing existing was modified. I also confirmed that new account creation is *already fully disabled* in the legacy app (there's a feature flag, `YRH_ACCOUNT_CREATION_ENABLED = false`, already set and already live — someone turned this off before). Existing sign-in still works normally. So there is nothing left to do on that front.

## What's left — only you can do these (need your GitHub/Firebase/registrar logins)

### 1. Get the new site onto GitHub

Easiest path, no terminal needed:
1. Go to github.com, click **New repository**. Name it `you-r-here-site` (or whatever you'd like), keep it private or public as you prefer, don't initialize with a README.
2. On the empty repo's page, click **uploading an existing file**.
3. Drag the *contents* of the unzipped `you-r-here-site` folder (all the .html files, the `css` folder, the `assets` folder, and the `CNAME` file) into the upload box, then **Commit changes**.

### 2. Turn on GitHub Pages

1. In that repo, go to **Settings → Pages**.
2. Under "Build and deployment", set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`. Save.
3. Under "Custom domain", enter `you-r-here.com` and save (the `CNAME` file I included should make this pre-fill automatically).

### 3. Point your domain's DNS at GitHub Pages

Wherever you manage DNS for you-r-here.com (your domain registrar or Cloudflare), add:
- Four **A** records for the root domain (`@`) pointing to GitHub's Pages IPs: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
- One **CNAME** record for `www` pointing to `<your-github-username>.github.io`

(GitHub's own Pages settings page shows these same values and will show a green checkmark once DNS is verified — it can take a few minutes to a few hours to propagate.)

**Do this step last** — see the ordering note below.

### 4. Move the legacy app to app.you-r-here.com

From a terminal, inside your `you-r-here` folder:

```
bash scripts/setup-app-subdomain.sh
```

This creates a second Firebase Hosting site, deploys the exact same legacy app to it, and leaves your existing site untouched. When it finishes, go to the **Firebase console → Hosting → you-r-here-app → Add custom domain**, enter `app.you-r-here.com`, and follow the DNS verification steps Firebase shows you (add the TXT/A record it gives you, same place you manage your other DNS records).

### Ordering — do this first, not last

Do step 4 (app.you-r-here.com) **before** step 3 (pointing the root domain at GitHub Pages). That way `app.you-r-here.com` is already working before the root domain stops pointing at the legacy app, so you, Maria, and your parents never hit a moment where login isn't reachable anywhere.

## One optional idea for later (not urgent)

The signup block right now works by hiding the UI in the browser — solid for anyone using the site normally. A determined person could still technically call Firebase's sign-up API directly, bypassing the page entirely. Closing that off requires enabling a Firebase "blocking function," which needs a one-time upgrade to Identity Platform in the console. Given this is a small family app, I'd treat this as optional hardening rather than something urgent — happy to build it if you want extra peace of mind.
