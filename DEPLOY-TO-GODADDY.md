# Putting the new site live on fullerarchitecture.com (GoDaddy)

**Time needed:** about 1 hour of hands-on work, plus up to a day of waiting
for the security certificate.

## Where things stand (checked December 5, 2026)

| Item | Status |
|---|---|
| Domain `fullerarchitecture.com` | Registered at GoDaddy, using GoDaddy's DNS. |
| Hosting | GoDaddy **Web Hosting Economy** (cPanel). It's still running and serving the **old** site. |
| HTTPS / padlock | **Broken.** The certificate on the old site has expired or doesn't match, so browsers show a security warning. |
| Email | Runs through **Microsoft 365** (Outlook). Nothing in this guide touches it. **Don't change the MX or other DNS records.** |
| Renewals | The GoDaddy screenshot shows Hosting and SSL renewing **May 25, 2026** and the domain **June 21, 2026**. Those dates have passed. In GoDaddy, open **Renewals & Billing** and make sure all three show as renewed, with auto-renew on. |

Because the domain already points at this hosting, **you don't need to change DNS.**
Going live just means replacing the files and fixing the certificate.

---

## Step 1: Log in and open cPanel

1. Sign in at godaddy.com yourself. Use the password manager or type it in; don't
   share it with anyone.
2. Go to **My Products → Web Hosting → Manage**, then click **cPanel Admin**.
3. Open **File Manager** and go into the **public_html** folder. This is the website.

## Step 2: Back up the old site (don't skip this)

1. In File Manager, click **Settings** (top right), tick **Show Hidden Files**, and save.
2. In `public_html`, click **Select All**, then **Compress**, and choose a Zip archive
   named `old-site-backup-2026.zip`.
3. Right-click the zip, choose **Download**, and save it somewhere safe (Dropbox works).

## Step 3: Clear out the old files

1. Click **+ Folder** and create a folder named `_old-site`.
2. Select everything else in `public_html`, including the hidden `.htaccess` if it's
   there. Leave out `_old-site`, the backup zip, and any `cgi-bin` or `.well-known` folder.
   Click **Move** and move them into `_old-site`.
   (Moving is safer than deleting because you can undo it. After the new site has
   been live for a few weeks, you can delete `_old-site`.)

## Step 4: Upload the new site

1. In `public_html`, click **Upload** and choose `fullerarchitecture-upload.zip`.
2. Back in File Manager, right-click the zip and choose **Extract**, with the
   destination `/public_html`.
3. Check that `index.html`, `css`, `js` and `images` now sit **directly** inside
   `public_html`, not inside a subfolder. Then delete the uploaded zip.
4. Visit **http://fullerarchitecture.com** and press **Ctrl + F5** to force a refresh.
   The new landing page should appear.

## Step 5: Fix the padlock (SSL certificate)

The account already has a **Standard SSL** product.

1. In GoDaddy, go to **My Products → SSL Certificates → Standard SSL** and choose
   **Set up** (or **Manage**, then **Rekey/Install**).
2. Choose `fullerarchitecture.com` and follow the prompts. For a site hosted at GoDaddy,
   the certificate is checked and installed **automatically**. This usually takes
   minutes, but it can take up to 24 hours.
3. If the SSL product has expired, you have two options: renew it, or check
   cPanel → **SSL/TLS Status**. Some GoDaddy cPanel plans include a free certificate
   that you can install from there.
4. You're done when **https://fullerarchitecture.com** shows the padlock with no warning.

## Step 6: Send everyone to the secure address

Do this step **only after Step 5 works.**

1. In `public_html`, right-click `htaccess-after-ssl.txt`, choose **Rename**, and
   rename it to `.htaccess`. Include the dot at the start.
2. Test these three addresses. Each should land on `https://fullerarchitecture.com`
   with the padlock:
   - http://fullerarchitecture.com
   - http://www.fullerarchitecture.com
   - https://www.fullerarchitecture.com
3. If something goes wrong, rename `.htaccess` back to `htaccess-after-ssl.txt` and
   the site goes back to how it was.

## Step 7: Turn on the contact form

The form switches itself on once the site loads from fullerarchitecture.com.

1. Send one test message from the **Contact** section.
2. Kevin gets a **one-time "activate your form" email from FormSubmit** at
   kevin@fullerarchitecture.com. He clicks the button in it. Check his junk folder
   if it doesn't show up.
3. Send a second test message and confirm it arrives in Kevin's inbox.

## Step 8: Final checks

- [ ] Look at the site on a phone and on a computer.
- [ ] Tap the phone number on a phone and check that it starts a call.
- [ ] Update the website link on Google Business Profile, Facebook and the Davie
      Chamber listing if needed.
- [ ] Optional: in Google Search Console, add the site and ask Google to re-crawl
      it, so search results stop showing old pages.

---

## Updating the site later

1. Make the change in the GitHub repository. The GitHub preview updates on its own.
2. In cPanel File Manager, upload only the changed files over the old ones, for
   example `index.html` or a photo in `images/hero/`.

### Option worth considering: let GitHub host it for free

The site is plain HTML, CSS and JavaScript, so **GitHub Pages** can host it on the
real domain for free. It also handles the padlock automatically, and every change
made on GitHub goes live by itself with no uploading. To switch:

- In the repo's **Settings → Pages**, set the custom domain to `fullerarchitecture.com`.
- In **GoDaddy DNS**, change only the `@` **A records** to GitHub's addresses and the
  `www` **CNAME** to `seangartley-spouse-ai.github.io`. **Leave the MX, autodiscover and
  other Microsoft 365 records alone.**
- When that works, the GoDaddy **hosting** and **SSL** don't need to be renewed. Keep
  the **domain** registration.
