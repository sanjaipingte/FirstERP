STUDIOFLOW WALLPAPER & INTERIORS ERP — VERCEL DEPLOYMENT

Contents:
- index.html: the standalone ERP application
- vercel.json: Vercel static deployment configuration

Deploy using Vercel:
1. Extract this ZIP on your computer.
2. Open https://vercel.com and sign in.
3. Choose Add New -> Project.
4. Import a Git repository containing these files, OR use Vercel CLI from this folder:
   npm install -g vercel
   vercel
5. For production deployment, run:
   vercel --prod

No build command or framework preset is required. This is a static HTML application.

Important:
- Records are saved in the browser's local storage on the device/browser where you use it.
- This package does not include a shared database, user accounts, multi-user access, server-side backups, or payment/SMS/email integrations.
- Do not enter real customer-sensitive information until a secure backend and access controls are implemented.
