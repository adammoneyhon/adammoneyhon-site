# adammoneyhon.com

Personal career & systems site for **AdamMoneyhon** (**FinWorld**, **TechFlex**, **Enjoyments**).

## Quick Deploy (Automatic HTTPS)

1. Create a new repository on GitHub (e.g., `adammoneyhon-site`) under your personal **AdamMoneyhon** account.
2. Upload the contents of this folder (`index.html`, `assets/`, `README.md`) to the root of the repository.
3. Connect the repository to **Vercel** (vercel.com) or **Netlify** (netlify.com) using your personal GitHub account:
   - Framework Preset: **Other** (static site)
   - Build Command: *(leave blank)*
   - Output Directory: `.` (root)
4. Add custom domain `adammoneyhon.com` (and `www.adammoneyhon.com`) in your Vercel/Netlify project settings.
5. In **Squarespace Domains** (`account.squarespace.com` -> `adammoneyhon.com` -> **DNS** -> **DNS Settings**), remove any default Squarespace parking records and add the DNS records shown by Vercel or Netlify:
   - **If using Vercel**:
     - `A` record for `@` -> `76.76.21.21`
     - `CNAME` record for `www` -> `cname.vercel-dns.com`
   - **If using Netlify**:
     - `A` record for `@` -> `75.2.60.5`
     - `CNAME` record for `www` -> `<your-site-name>.netlify.app`
6. Wait 5–15 minutes for DNS propagation; Vercel/Netlify will automatically provision and renew your Let's Encrypt **HTTPS** certificate.
