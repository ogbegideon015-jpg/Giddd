BossGiddy Group Limited — Netlify-ready static website
Netlify Forms integrated: contact and quote forms include data-netlify="true" and hidden form-name inputs.

To deploy:
1. Zip the folder and deploy to Netlify (Sites -> Add new site -> Deploy manually -> drag & drop).
2. Open the site on Netlify dashboard -> Forms. Netlify will list captured submissions.
3. To receive email notifications, open Forms -> Form notifications and add bossgiddygroup@gmail.com.

If you want direct-to-email without Netlify dashboard, use FormSubmit:
- Replace form tag with action="https://formsubmit.co/bossgiddygroup@gmail.com" and remove data-netlify attributes.