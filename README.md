# Scepter and Shield LLC website

This folder is the complete website for sceptershield.com. It is plain HTML and CSS: there is nothing to install or build. Whatever is in this folder is what gets published.

## What is in the folder

| File or folder | What it is |
| --- | --- |
| `index.html` | Home page |
| `government/index.html` | Government Contracting page |
| `products/index.html` | Products page |
| `contact/index.html` | Contact page ("Request a quote") |
| `privacy/index.html` | Privacy page |
| `404.html` | "Page not found" page |
| `assets/styles.css` | The one stylesheet every page uses |
| `assets/capability-statement.pdf` | Capability statement. Linked from the Home, Government Contracting, and Contact pages |
| `assets/logo-mark.png` | The crest from the company logo, shown in the header of every page |
| `assets/logo.png` | The full logo with the company name, transparent background (navy text, so for light backgrounds). Not used by the pages; kept for other uses |
| `assets/og-image.png` | The logo on white, shown when someone shares a link to the site |
| `favicon.ico`, `assets/favicon.png`, `assets/apple-touch-icon.png` | Browser tab and phone home-screen icons (the shield from the logo) |
| `sitemap.xml`, `robots.txt` | Files for search engines |
| `_headers` | Security settings read by Cloudflare Pages (other hosts ignore it) |
| `.nojekyll` | Empty file that tells GitHub Pages to publish the folder exactly as it is |

The site uses no JavaScript, no cookies, no analytics, and loads nothing from other websites.

## Preview the site on your own computer

1. Open the **Terminal** app.
2. Type `cd ` (with a space after it), drag this folder onto the Terminal window, and press Return.
3. Run:

   ```bash
   python3 -m http.server 8000
   ```

4. Open <http://localhost:8000> in a browser.
5. To stop the preview, go back to Terminal and press Control+C.

Double-clicking `index.html` also opens the home page, but links between pages will not behave the way they do on the real site. Use the steps above to see it properly.

## Editing the files

Open the files in a plain-text code editor such as Visual Studio Code. Avoid Word, Pages, or TextEdit in its default mode, because they change the file format.

Every item that is waiting to be switched on is marked with the words `TODO-ACTIVATE:`. Use your editor's "find in all files" search for `TODO-ACTIVATE` to see them all.

## What is already on the site

These facts are published. Change them only when the underlying fact changes, and change every place that shows the same fact.

| Item | Where it appears | Current text |
| --- | --- | --- |
| CAGE code | Home "At a glance" and the Government Contracting company-data table | 27P19 |
| SAM.gov registration | The same two places | Active |
| COMMBUYS vendor account | Government Contracting company-data table only | Active |
| Capability statement | `assets/capability-statement.pdf`, linked from Home, Government Contracting, and Contact | Button label: Download capability statement (PDF) |
| How to buy | Government Contracting, section `how-to-buy`. The home page links to `government/#how-to-buy` | Purchase order (Net-30). Government purchase card (GPC) accepted. Invoiced by EFT/ACH. No minimum order |
| Point of contact title | Government Contracting and Contact | Managing Member |

The home page leads with federal and Massachusetts buyers. Product examples on the Products page are generic item types. Do not add brand names or authorized-dealer wording.

## Switching on the item that is not ready yet

Certifications do not appear on the site. The block is still marked `TODO-ACTIVATE:` in `government/index.html`. Switch it on only when the company holds a certification you are entitled to name. Do not add past performance, set-aside statuses, a GSA Schedule, ISO, HUBZone, or brand-authorization claims.

In the HTML, the held-back block sits between two marker lines:

```
<!-- TODO-ACTIVATE: CERTIFICATIONS. To switch on ... delete this line and the END line below.
  ...the hidden content...
END TODO-ACTIVATE: CERTIFICATIONS -->
```

Deleting the first and the last of those lines (and nothing in between) makes the content appear.

### Certifications

In `government/index.html`, search for `TODO-ACTIVATE: CERTIFICATIONS`.

1. Replace each `CERTIFICATION NAME` line with a certification the company actually holds. Add or remove `<li>...</li>` lines as needed.
2. Delete the two marker lines. A "Certifications" section appears after "Compliance".

## Logo and icons

The header of every page shows the crest from the company logo (`assets/logo-mark.png`) beside the company name, which stays as real text so search engines and screen readers can read it. The crest's gold and navy suit the navy header; the full logo's navy lettering would not show up there.

To update the logo later, save new versions over these files, keeping the same names and roughly the same shapes. No page needs editing.

| File | What it is | Size |
| --- | --- | --- |
| `assets/logo-mark.png` | Crest only, transparent background | About 134 × 168 pixels (shown 56 pixels tall) |
| `assets/og-image.png` | Full logo centred on white, used for link previews | 1200 × 630 pixels |
| `favicon.ico` | Browser tab icon: the shield only | 16, 32 and 48 pixels |
| `assets/favicon.png` | Larger browser icon: the shield only, transparent background | 96 × 96 pixels |
| `assets/apple-touch-icon.png` | Phone home-screen icon: the crest on white | 180 × 180 pixels |

If the crest's new version is a different shape, also change `width="45" height="56"` in the header of each page so the two numbers keep the image's proportions.

## Changing the contact details

The contact details are repeated on several pages. The reliable way to change one is your editor's "replace in all files" command, using these exact pieces of text:

| To change | Search for | Appears in |
| --- | --- | --- |
| Email addresses | `admin@sceptershield.com` and `david@sceptershield.com` | Every page (footer). Also the Government Contracting, Contact, and Privacy pages, the quote buttons on the Contact page, and the hidden company data on the home page. `admin@sceptershield.com` is listed first. `david@sceptershield.com` sits beside it in running text and footers, and underneath it in the contact lists |
| Phone number as shown | `(917) 745-6057` | Footer of every page, plus the Government Contracting and Contact pages |
| Phone number in the tap-to-call link | `+19177456057` | Footer of every page, plus the Government Contracting and Contact pages |
| Phone number in the hidden company data | `+1-917-745-6057` | `index.html` |
| Contact name | `David Mahfar` | Government Contracting and Contact pages |
| Contact title | `<dd>Managing Member</dd>` | Government Contracting and Contact pages. Also edit the description line near the top of `contact/index.html` |

Change all three phone formats together so the number people see matches the number their phone dials.

The "Email a quote request", "Open in Gmail", and "Open in Outlook" buttons on the Contact page address both inboxes. If an address changes, update it in those links as well as in the visible text.

Do not add a street address. The site deliberately shows only "Boston, Massachusetts".

## Publishing

> **Warning: do not change or delete the domain's email records.**
> The business email runs on Google Workspace and depends on DNS records that already exist at Squarespace Domains: the **MX** records, and the **TXT** and **CNAME** records used for email (SPF, DKIM such as `google._domainkey`, DMARC such as `_dmarc`, and any Google verification record). Changing or deleting any of them can stop email from arriving or being delivered. When publishing the website you only ever add or change the website records listed below: **A**, **AAAA**, and **CNAME** records for `@` and `www`. If a step seems to ask you to touch an MX or email TXT record, stop.

Before you start, take a screenshot of the current DNS records at Squarespace so you have a copy of how they looked.

To reach the DNS records: sign in at <https://account.squarespace.com/domains>, click `sceptershield.com`, then click **DNS**. Squarespace changes its screens from time to time, so the button names may differ slightly from what is written here.

Two hosting options follow. Both are free for a site like this. Pick one.

- **GitHub Pages (Option B)** can serve the site at `https://sceptershield.com` with the DNS staying at Squarespace. It is the simpler fit for this site.
- **Cloudflare Pages (Option A)** can serve `www.sceptershield.com` with the DNS staying at Squarespace. It can serve the bare `sceptershield.com` only if the whole domain's DNS is moved to Cloudflare, which is a bigger change that involves the email records.

### Option A: Cloudflare Pages

**1. Make a clean copy of the site to upload.** In Terminal, from this folder:

```bash
git archive --format=zip -o ../sceptershield-site.zip HEAD
```

This creates `sceptershield-site.zip` next to this folder, containing the committed site without this README. (Commit any edits first, or they will not be in the zip.)

**2. Create the project.**

1. Create a free account at <https://dash.cloudflare.com>.
2. Go to **Workers & Pages**, then **Create application**, and choose the option to **drag and drop your files** (under Pages).
3. Name the project, for example `sceptershield`.
4. Drag `sceptershield-site.zip` into the upload area and select **Deploy site**.
5. Open the address Cloudflare gives you (it looks like `sceptershield.pages.dev`) and check every page.

**3. Connect `www.sceptershield.com`.** Do these in this order:

1. In the Cloudflare project, open **Custom domains**, select **Set up a domain**, enter `www.sceptershield.com`, and continue.
2. At Squarespace, in the DNS screen, add this record:

   | Type | Name | Data |
   | --- | --- | --- |
   | CNAME | `www` | `sceptershield.pages.dev` (use your own project's address) |

   If a CNAME for `www` already exists (Squarespace adds a default one), edit that record instead of adding a second.
3. Wait for Cloudflare to show the domain as active. This can take from a few minutes to a few hours.

**4. Decide what the bare domain does.** Visitors who type `sceptershield.com` without `www` need to land on the site too. There are two ways:

- **Keep DNS at Squarespace (smaller change).** Use Squarespace's domain forwarding to send `sceptershield.com` to `https://www.sceptershield.com`. Forwarding affects web visits only. Then tell search engines the site lives at `www`: use "replace in all files" to change `https://sceptershield.com/` to `https://www.sceptershield.com/` (it appears in the five main pages, `sitemap.xml`, and `robots.txt`), and upload again.
- **Move the DNS to Cloudflare (bigger change).** Cloudflare can then serve `sceptershield.com` directly. This means changing the domain's nameservers at Squarespace, after which *all* DNS records, including the email records, are managed at Cloudflare. Cloudflare copies the existing records when you add the domain, but before you switch nameservers you must compare its list against your Squarespace screenshot and confirm every MX, TXT, and CNAME record for email is present and identical. Do not take this route unless you are comfortable doing that check.

**To update the site later:** make a new zip (step 1), open the project in Cloudflare, choose **Create deployment**, and upload it.

### Option B: GitHub Pages

**1. Put the site on GitHub.**

1. Create a free account at <https://github.com>.
2. Create a new repository, for example `sceptershield-site`. On a free account the repository must be **Public** for GitHub Pages to work. Everything in this folder, including this README, will then be publicly readable on github.com. It contains nothing private.
3. Upload the site. In Terminal, from this folder (replace `USERNAME` with your GitHub username):

   ```bash
   git remote add origin https://github.com/USERNAME/sceptershield-site.git
   ```

   ```bash
   git push -u origin main
   ```

**2. Turn on GitHub Pages.**

1. In the repository, go to **Settings**, then **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, and save.
3. After a minute or two, GitHub shows an address like `https://USERNAME.github.io/sceptershield-site/`. Open it and check every page.

**3. Tell GitHub the domain. Do this before changing DNS.**

On the same **Pages** screen, under **Custom domain**, enter `sceptershield.com` and save. GitHub adds a small file named `CNAME` to the repository. Leave it there.

**4. Add the DNS records at Squarespace.**

Squarespace may already have default **A** and **CNAME** records for `@` and `www` that point to Squarespace's own parking page. Those website records need to be removed or edited so they do not compete with the ones below. Do not remove anything else.

| Type | Name | Data |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `USERNAME.github.io` (your GitHub username, no repository name) |

Optional, for visitors on newer (IPv6) networks:

| Type | Name | Data |
| --- | --- | --- |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

`@` means the bare domain, `sceptershield.com`. With these records GitHub serves the site at `https://sceptershield.com` and sends `www.sceptershield.com` visitors there automatically.

These addresses were taken from GitHub's documentation in November 2026. Check them against GitHub's "Managing a custom domain for your GitHub Pages site" help page before entering them.

**5. Turn on HTTPS.** Back on the **Pages** screen, wait until the domain check passes, then tick **Enforce HTTPS**. It can take up to 24 hours before the box can be ticked.

**To update the site later:** commit your changes, then run `git push`.

### After publishing, on either host

- Open every page at the real address and click the email and phone links.
- Send a test email to and from the business address to confirm email still works.
- If the site is at `https://sceptershield.com`, the sitemap is at `https://sceptershield.com/sitemap.xml`. You can submit it in Google Search Console if you want the site indexed sooner.

## Keeping the site accurate

The site is written to state only what is true today. When editing, keep it that way: no past performance, customers, certifications, set-aside statuses, delivery promises, or government seals and imagery until they are real and you are entitled to show them. The footer line saying the company is not affiliated with or endorsed by any government agency should stay on every page.
