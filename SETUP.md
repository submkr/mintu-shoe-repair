# Setup and publishing guide

## 1) Create the free gallery service
1. Open https://supabase.com/ and create a free account.
2. Create a new project (choose a project name and database password; keep the password private).
3. In the project, open **SQL Editor** and run all the contents of `supabase_setup.sql`.
4. Open **Project Settings → API** (or **Data API / API Keys**, depending on the dashboard version).
5. Copy the **Project URL** and the **anon / publishable public key**. Never use a `service_role` or secret key in a website.

## 2) Create the owner's login
1. In Supabase, open **Authentication → Users**.
2. Add a user with an email address controlled by Mintu and set a strong password.
3. Keep the email and password private. The owner will use these in the website's Owner's gallery manager.

## 3) Connect the website
1. Open `index.html` in a text editor.
2. Find these two lines near the bottom:
   `const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";`
   `const SUPABASE_ANON_KEY = "YOUR_SUPABASE_ANON_KEY";`
3. Replace the placeholder text with the Project URL and anon/publishable public key from step 1.
4. Save the file. Do not paste a service-role/secret key.

## 4) Publish free with GitHub Pages
1. Create/sign in to https://github.com/
2. Create a new **public** repository, for example `mintu-shoe-repair`.
3. Upload `index.html` to the repository root. You can also upload this guide and the SQL file, but do not upload private passwords.
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. GitHub will show the published website address after deployment. It will look like `https://YOUR-USERNAME.github.io/mintu-shoe-repair/`.

## 5) How Mintu uploads new work
1. Open the published website.
2. Scroll to **Our Work → Owner's gallery manager**.
3. Sign in using the owner's Supabase email and password.
4. Enter a work/design name, choose a category, select a photo and click **Upload to gallery**.
5. The photo appears in the public gallery. The owner can delete gallery items while signed in.

## Notes
- Hosting can be free on GitHub Pages and Supabase's free tier, subject to their current limits and terms.
- A custom domain (such as `mintushoerepair.com`) is optional and usually costs extra.
- Keep the owner's login private. The public anon key in the page is designed to be exposed; the service-role/secret key must never be exposed.
- This initial version does not process online payments or bookings.
- Before launch, replace the sample hero/workshop photos with real photos of Mintu's own shoes and workshop for authenticity.
- The address is entered as supplied. Confirm the exact map pin and business opening hours before advertising them.
