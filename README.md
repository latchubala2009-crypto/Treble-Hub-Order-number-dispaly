# ORDER READY

A mobile-friendly completed-order display with a customer board and a password-protected admin panel.

## Files
- `index.html` — complete responsive website.
- `supabase-setup.sql` — database table and row-level security policies.

## Important: connect a shared database before using live orders

GitHub Pages serves the website but does not store shared orders. This project uses Supabase for the shared database, authentication, and realtime updates.

1. Create a Supabase project at https://supabase.com/.
2. In the Supabase project, open **SQL Editor**, paste the full contents of `supabase-setup.sql`, and run it.
3. In **Project Settings → API**, copy the Project URL and the **anon/public** key. Never put a service-role key in this website.
4. In `index.html`, replace:
   - `YOUR_SUPABASE_PROJECT_URL` with the Project URL.
   - `YOUR_SUPABASE_ANON_PUBLIC_KEY` with the anon/public key.
5. In Supabase **Authentication → Providers / Sign In**, enable Email authentication. Turn off public sign-ups. Create admin users yourself from the Supabase dashboard (Authentication → Users / Add user). Only those accounts should be shared with staff.
6. In Supabase **Authentication → URL Configuration**, add the GitHub Pages website URL to the allowed redirect URLs if prompted.
7. Test: open the website in a private browser window (customer view), sign in as an admin in another window, publish a test order, and confirm it appears on the customer board. Then remove the test order.

### Security note
The SQL policies allow public read access to the order numbers, while only authenticated accounts can add or remove them. Keep public sign-ups disabled and do not share admin credentials. Anyone with an admin account can manage the board.

## Publish with GitHub Pages

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then Save.
5. Wait for GitHub Pages to finish building. The site address will be shown in the Pages section. It will normally look like `https://latchubala2009-crypto.github.io/Treble-Hub-Order-number-dispaly/`.

The public board is at the site root. The admin panel is at `#/admin`.

## Current state
The website files are committed, but the live database connection and GitHub Pages publishing must be completed before this is a working public service. Do not enter real customer orders until the setup and test above are complete.
