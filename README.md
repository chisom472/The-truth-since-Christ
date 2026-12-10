# The Truth Since Christ

A text-only Christian blog for Muslim readers, with accounts, comments and a content management system.
The only images are readers' profile pictures. Runs on Netlify Functions and Netlify Database (Postgres).

## Put it online

1. **Upload to GitHub** (a private repository is best). At the top level, add `netlify.toml`, `package.json`,
   `site.zip` and this `README.md`. Keep those names exactly. You do not need to unzip anything:
   Netlify unpacks `site.zip` while building. Do not use drag-and-drop deploy.
   To change the code later, upload a new `site.zip`.
2. In Netlify: **Add new project > Import an existing project > GitHub**, choose the repository, and deploy.
   Settings are read from `netlify.toml`. The database is created and filled automatically.
3. In **Project configuration > Environment variables**, add:

   | Name | Value |
   |---|---|
   | `SETUP_KEY` | a long random secret, 16+ characters |
   | `SITE_URL` | your address, e.g. `https://your-name.netlify.app` (no slash at the end) |
   | `SMTP_HOST` | `smtp.gmail.com` |
   | `SMTP_PORT` | `465` |
   | `SMTP_USER` | `cyrilchisom51@gmail.com` |
   | `SMTP_PASS` | a Gmail **App password** (turn on 2-Step Verification in your Google account, then create one) |

4. **Redeploy** (Deploys > Trigger deploy).
5. Open `https://your-site/setup`, enter the `SETUP_KEY`, and create your owner account. Save the recovery code.
6. Sign in, go to your profile settings and turn on **two-step sign-in**.

Without the SMTP settings the site still works, but no reset emails or question alerts are sent.
Questions are still saved under Admin > Messages.

## Check after deploying

- Create a test reader, comment, then approve it under Admin > Comments.
- Use "Forgot password" with the test reader and check the email arrives.
- Add a profile picture and open it full screen.
- Add your site to Google Search Console, paste the verification code under Admin > Settings,
  and submit `/sitemap.xml`.

## Admins and access

Only the owner can add admins, tick their access, suspend, delete or remove them.

| Access | Allows |
|---|---|
| posts | write and edit drafts |
| publish | publish, schedule, delete articles (give together with posts) |
| pages | pages, Bible verses, comparisons |
| comments | approve, hide, delete, reply, reports |
| users | suspend and delete readers, make reset links (can see reader emails) |
| announcements | banners and announcements |
| messages | questions and contact messages |
| settings | site settings, blocked words and IP addresses |
| audit | activity log |

## Protection built in

Hashed passwords (scrypt), secure cookies, cross-site request checks, a strict Content Security Policy,
parameterised database queries, escaped output, rate limits, spam traps, first-comment approval, reports,
blocked words and IPs, picture checking with location data removed, two-step sign-in for admins, activity log.
No website is attack-proof: keep your GitHub, Netlify and Gmail accounts protected with two-step sign-in.

## Costs and limits

Netlify Database needs a credit-based plan; the current Free plan has monthly limits on database compute and credits,
and each deploy also uses credits. Public pages are cached to save usage. Watch the usage page in Netlify,
especially in the first month. Changes can take a few minutes to show to signed-out visitors.

## If you are locked out of two-step sign-in

Run this in the Netlify database console, then sign in and set it up again:

    UPDATE users SET totp_enabled = false, totp_secret = '' WHERE role = 'owner';

## Changing the design or text

Articles, pages, verses, comparisons, announcements and settings are edited in `/admin`.
Colours are at the top of `public/css/site.css`. The home page headline is in `src/routes/public.mjs`.
Once deployed, never edit an applied migration file; add a new one.

## Local development

Needs Node 22 and a local PostgreSQL with trust authentication.

    createdb tsc_dev && PGDATABASE=tsc_dev SETUP_KEY=local-setup-key-123456 npm run dev
    createdb tsc_test && PGDATABASE=tsc_test npm test     # wipes that test database
