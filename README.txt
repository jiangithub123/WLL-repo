WORK-LIFE-LEGACY WEBSITE PREVIEW
================================

Files
-----
index.html       Main website
thank-you.html   Confirmation page shown after a successful contact form submission

IMPORTANT: CONTACT FORM
-----------------------
The contact form is prepared for Netlify Forms. It will NOT send messages when you
open index.html directly from your computer. It starts working after you publish
this folder on Netlify and enable form detection in the Netlify dashboard.

Publishing outline
------------------
1. Create a Netlify account at https://app.netlify.com/.
2. Go to https://app.netlify.com/drop and upload this entire folder
   (the folder containing index.html and thank-you.html).
3. In the new site/app dashboard, open Forms and enable form detection.
4. Redeploy the folder once after enabling form detection.
5. Submit a test message from the live website.
6. In Forms > Submission notifications, add an email notification to the inbox
   that should receive website inquiries. Confirm the recipient if Netlify asks.

CUSTOM DOMAIN
-------------
After buying a domain, add it in Netlify under Domain management > Add a domain.
Follow the exact DNS instructions shown by Netlify and keep any email-related DNS
records when configuring the domain. Do not replace MX, SPF, DKIM, or DMARC records
when setting up website hosting.

This is a static website. It does not include job seeker/employer accounts,
a database, or automated worker-employer matching.
