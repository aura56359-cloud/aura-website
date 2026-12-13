# AURA — deployment & Formspree setup

Files to upload to the ROOT of your GitHub repo / Cloudflare Pages project:
index.html, og-image.png, favicon.png

## 1. Connect the form (Formspree)
1. Go to https://formspree.io and sign up with aura56359@gmail.com.
2. Open the verification email Formspree sends and confirm the address.
3. Click "+ New Form". Name it "AURA inquiries". Set the recipient email to aura56359@gmail.com. Create it.
4. Copy the form URL, e.g. https://formspree.io/f/abcd1234 (abcd1234 is your form ID).
5. In index.html, find the block "AURA CONFIGURATION" at the start of the main script and replace
   FORM_ENDPOINT:"https://formspree.io/f/YOUR_FORM_ID"  with your real URL.
6. In the Formspree form's Settings: enable reCAPTCHA, email notifications, and (optional) an auto-reply.
7. After deploying, add your domain under the form's allowed domains, then send ONE real test inquiry and check your inbox.
Until step 5 is done, the form shows a "not connected" notice and refuses to send.

## 2. WhatsApp (when you have a number)
In the same CONFIG block set WHATSAPP:"201001234567" (country code + number, digits only). Buttons appear automatically.

## 3. Domain-dependent SEO (after you know your URL)
Replace every YOUR-DOMAIN in index.html (canonical, og:url, og:image, twitter:image). Search for "YOUR-DOMAIN".

## 4. Cloudflare Pages
Connect the GitHub repo, framework preset "None", build command empty, output directory "/".
