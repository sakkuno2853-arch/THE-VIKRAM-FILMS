THE VIKRAM FILMS — GITHUB WEBSITE
=================================

7 PAGES
1. index.html       Home page with autoplay, muted, looping hero video
2. about.html       About the studio
3. portfolio.html   Portfolio gallery
4. weddings.html    Wedding photography
5. films.html       Cinematic films
6. collections.html Packages / collections
7. contact.html     Contact and WhatsApp enquiry

EDIT ALL WEBSITE CONTENT IN ONE FILE
------------------------------------
Open content.js. This is the single content-control file for:
- Brand name, phone, WhatsApp, email, location and social links
- Hero heading, description, video path and poster image
- About text and image
- Portfolio image cards
- Services, packages and testimonials
Replace the sample values with your real information. Keep the quotation marks and commas intact.
The visual design is in styles.css and the page behaviour is in script.js.

HERO VIDEO
----------
The video player is already in the home hero and is set to autoplay, muted, loop and playsinline.
Put your own landscape MP4 at: assets/hero-film.mp4
Then keep the video path in content.js as "assets/hero-film.mp4".
Recommended: 1920x1080, MP4 (H.264), 10–25 seconds, compressed to a sensible web size.
If you do not upload a video, the poster image will show instead. Browsers require muted autoplay.

LOGO
----
The monogram logo is built in HTML/CSS (VF in a fine gold diamond frame), so it stays crisp at every size.
The wordmark is controlled by brand.name in content.js.

PUBLISH ON GITHUB PAGES
-----------------------
1. Extract the ZIP.
2. Create a new public GitHub repository, e.g. the-vikram-films.
3. Upload all files and the assets folder. Do not upload only the HTML files.
4. In GitHub, open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select main and / (root), then Save.
7. Wait for deployment. Your website will be available at the GitHub Pages URL shown there.

IMPORTANT
---------
- Replace the sample phone number, email, social URLs, images and video before publishing.
- Sample gallery images load from Unsplash and need an internet connection.
- This is a static website; the contact CTA opens WhatsApp/email. It does not store form submissions.
- For a custom domain, configure it later in GitHub Pages settings.
