ROYALE AUTO SPA — OWNER DASHBOARD STARTER

WHAT THIS VERSION DOES
- Private email/password owner login
- Cloud database shared across devices
- Record sales and expenses
- Save customer, staff and inventory records
- Daily sales, expenses, net and all-time net summary

IMPORTANT LIMITATIONS
This is a first working starter, not a finished commercial accounting system.
It currently supports adding records and viewing recent records. Editing/deleting,
attendance, inventory movements, PDF exports, backups and richer reports are later upgrades.
Do not use a Supabase service-role key in the website. Use only the project URL and anon/publishable key.

SETUP
1. Create a Supabase account/project at https://supabase.com.
2. In the project, open SQL Editor, create a new query, paste schema.sql, and Run.
3. Open Project Settings > API (or API Keys). Copy the Project URL and anon/public key.
4. Open index.html in a browser and enter those two values.
5. Create your owner account with your email and a strong password.
6. If email confirmation is required, confirm the email before signing in.
7. To publish: upload these files to a GitHub repository and import that repository into Vercel.
   Set the Vercel project to deploy the root folder; no build command is required for this static site.
8. Open the deployed URL on your phone and enter the same Supabase URL/key, then sign in with the same account.

DEVICE NOTE
The Supabase project stores the records online. The URL/key are saved per browser device;
you will need to enter them once on each new phone/browser. Your records appear after signing in.
