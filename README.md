   # AgriRenta — Farm Equipment Rental

   Static website (HTML/CSS/JS) hosted on **GitHub Pages**, with **Supabase** as the backend
   (Auth for login, PostgreSQL for data, one Edge Function for the app rules).

   ```
   index.html            landing page            app.html   the web app (login, dashboard, booking)
   app.js / app.css      app logic + design      style.css / script.js   landing page
   supabase-config.js    your Supabase URL + publishable key (edit this)
   supabase-api.js       connects app.js to Supabase
   supabase/schema.sql   database table (run once in the SQL Editor)
   supabase/functions/api/index.ts   Edge Function code (paste in Supabase dashboard)
   ```

   ## Demo accounts (password for all: `demo1234`)

   | Role | Email |
   |---|---|
   | Customer | alex.santos@example.com |
   | Customer | maria@example.com |
   | Customer | pedro@example.com |
   | Equipment owner | juan@example.com |

   The sample owners/customers, equipment listings, reviews and messages are created automatically
   the first time the app initializes its Supabase data. There is no shared administrator login.

   ## Setup

   1. Supabase: create a project.
   2. SQL Editor: run `supabase/schema.sql`.
   3. In **Authentication > Sign In / Providers > Email**, enable email confirmations. In **Authentication > Email Templates > Confirm signup**, use the `{{ .Token }}` template variable so Supabase sends a one-time code (not only a confirmation link). Configure custom SMTP before production; Supabase's built-in sender is rate limited.
   4. In **Authentication > URL Configuration**, set the production Site URL and allow the deployed app URL (for example, `https://<your-username>.github.io/<repo-name>/**`) plus your local development URL.
   5. In **Authentication > Users**, create or identify your administrator account, confirm its email, and save its exact email and user UUID.
   6. In **Edge Functions > Secrets**, set `ADMIN_EMAIL` and `ADMIN_USER_ID` to those values. These exact secrets authorize the Admin account; suffixed names such as `ADMIN_EMAIL_2` and `ADMIN_USER_ID_2` are ignored. Never put them in the website files.
   7. Create or update the `api` Edge Function with `supabase/functions/api/index.ts`, Deploy it, and turn **Verify JWT** off. The function checks Supabase Auth tokens itself and grants Admin only to the confirmed, non-OAuth user matching both configured values. A manually assigned `app_metadata.role` is not required for this configured account; an `admin` role without the matching secrets is rejected.
   8. Put the Project URL and Publishable key in `supabase-config.js`.
   9. Push this folder to GitHub, then Settings > Pages > Deploy from branch `main` / `(root)`.
   10. Open `https://<your-username>.github.io/<repo-name>/app.html` once to initialize the demo data, then log in.

   Never put the `service_role` / `secret` key in any file of this repository.

   ## Administrator account and new registrations

   - Email/password sign-up sends a 6-digit Supabase email verification code. Set the Supabase Auth Email OTP Length to 6. The AgriRenta profile is created only after the code is confirmed. The mobile number remains a profile/contact field for rental and GCash transactions; it is not used for account verification. Google sign-ins are verified by Google.
   - Email confirmation is separate from identity and equipment-paper review. After confirming email, customers and owners can complete ID/selfie verification; owners' listings still require administrator approval before customers can book them.
   - `ADMIN_USER_ID` is the authorization check, together with the matching `ADMIN_EMAIL`. Keep both Edge Function secrets private. Never share passwords or put the Supabase service-role/secret key in this repository.
   - Updating GitHub Pages alone does not update backend rules: publish the frontend files **and** deploy the updated Edge Function.

   ## Supabase Storage for profile and equipment uploads

   Before deploying the Storage-enabled frontend:

   1. In Supabase > Storage, create a **public** bucket named `agrirenta-public`. Allow `image/jpeg`, `image/png`, and `image/webp`; set the file-size limit to 5 MB.
   2. Create a **private** bucket named `agrirenta-private`. Keep it non-public, allow `image/jpeg`, `image/png`, `image/webp`, and `application/pdf`, and set the file-size limit to 10 MB.
   3. Inspect existing policies before changing them. In the Supabase SQL editor, review policies for `storage.objects`:

      ```sql
      select policyname, permissive, roles, cmd, qual, with_check
      from pg_policies
      where schemaname = 'storage'
        and tablename = 'objects'
      order by policyname;
      ```

      The browser must not have direct read/write policies for private evidence in `agrirenta-private`. Evidence is uploaded through a server-authorized, unique signed upload URL (`upsert: false`) and viewed through short-lived signed URLs after Edge Function authorization. Do not blindly delete or replace existing policies; confirm the live policy state before production use.
   4. Deploy the updated `api` Edge Function, then publish the frontend. Do not add a service-role key to the browser or make the private bucket public.
   5. As Admin, open the overview and use **Migrate next batch** until it reports that no eligible legacy files remain. The migration is resumable: a batch replaces an old inline file only after its Storage copy succeeds. If a batch fails, its original file remains in `app_state`; resolve the Storage error and retry. If Supabase logs show PostgreSQL `57014` again, pause and investigate the statement timeout or row locks before repeating batches.
   6. After migration, verify the `app_state` size again. Legacy SVG artwork is left inline; uploaded ID images, profile pictures, equipment photos, and supported papers are moved to Storage.

   Do not delete or manually edit the old `app_state` media while migration is in progress. ID and equipment documents must remain in the private bucket; only profile and approved equipment images use the public bucket.

   ## Notes

   - The landing page, app, and checkout screens use responsive layouts for phone, tablet, and desktop sizes. Keep the viewport-fit metadata and safe-area styles when editing these pages.
   - Passwords are handled by Supabase Auth (hashed). The app data table is locked (RLS) and only the Edge Function can access it.
   - New passwords must be at least 8 characters and contain uppercase and lowercase letters, a number, and a special character. Existing passwords are not changed automatically.
   - Customer GCash-style rental checkouts and equipment-owner commission simulations both use `PayDemoUIPrototype.html`. Customers review the booking, equipment, owner, and rental total; owners review the rental amount and commission. The keypad is simulation-only: it retains only the number of taps in memory, never sends or stores PIN digits, and never transfers money. Users must not enter a real GCash MPIN or OTP. After the customer demo is recorded, the renter and owner get clickable in-app notifications. GCash rental requests cannot be declined by owners; COD requests may be declined.
   - The commission ledger records 10% once a rental is returned and customer payment is confirmed. COD must be marked received; the customer GCash checkout is also simulated. AgriRenta automatically sends the owner an in-app support message and notification with the rental total, commission, and 7-day due date. Owners can pay each commission through the same `PayDemoUIPrototype.html`; its simulated receipt shows the customer rental amount and the commission being settled. Demo payments update the app ledger immediately but do **not** transfer money, count as real collections, or create cash-out funds. Never enter a real GCash PIN or password. Overdue commission restricts new bookings, and disputes pause enforcement. Owner cash-outs are disabled because the app does not hold owner rental funds. Admin cash-outs remain limited to manually verified real collections. The default commission grace period is 7 days and can be set from 1 to 30 days. After a rental is returned and payment is confirmed, the owner dashboard offers commission payment (if due) and renter-rating actions; the pay button opens that commission record. Owners can archive returned rentals, resolved commission records, and completed payment-history entries from their own view. Archived entries do not change balances or booking restrictions. Delete in Archived hides an entry from the owner's lists but keeps the accounting and rental records. Unpaid/disputed commission records and pending payment entries cannot be archived.
   - Owners get in-app reminders when an approved rental passes its end date or a returned COD/GCash rental still needs payment confirmation. If the owner has not confirmed completion/payment within 24 hours, the app alerts Admin with a link to message the owner, but this does not pause new bookings. Only overdue commission restricts new bookings; disputes pause commission enforcement while Admin reviews them. The owner can mark the rental returned and confirm COD receipt; GCash must complete its demo checkout. New notifications appear in a top popup, and opening a notification navigates to its related booking, payment, message, or review item. After a rental is returned, both participants may receive in-app prompts to rate each other. Ratings are optional and have no booking restrictions. These are in-app notifications only; no email, SMS, or push alerts are sent.
   - New booking requests require the renter to accept the versioned equipment damage agreement. The owner's approval records their acceptance of the same text. New bookings use agreement v2; v1 acceptance snapshots remain valid. Existing bookings created before the agreement was added remain unchanged.
   - Damage reports are available from an approved or returned booking's rental-details page. Either booking participant may submit a report, attach private evidence, and add a response. Administrators can review all cases, add private or participant-visible notes, change status using the supported transitions, and append final decision records. Reopened cases keep their earlier decisions. A recorded repair estimate is informational only: the app never automatically charges or deducts money. Damage reports and their responses/decisions are separate from commission disputes.
   - Damage workflow records currently use protected arrays in the existing `app_state` JSONB record; no SQL migration has been executed. The Edge Function prevents ordinary generic state updates from editing or deleting those arrays, but this is not a database-level append-only audit guarantee. Each write still updates the shared JSONB row and needs staging performance/concurrency validation. A normalized SQL audit/history migration is still recommended before relying on this for production-scale cases.
   - Admin actions require both the `ADMIN_USER_ID` and normalized `ADMIN_EMAIL` Edge Function secrets to match the authenticated administrator; missing or mismatched values fail closed. Google/OAuth sessions cannot act as Admin.
   - Commission records and simulated payment receipts remain in the existing `app_state` JSON data, so this workflow requires no SQL migration. Deploy the updated `supabase/functions/api/index.ts` Edge Function and publish `app.html`, `app.css`, `app.js`, `supabase-api.js`, and `PayDemoUIPrototype.html`; a frontend-only deploy will not enforce server authorization. Disputes pause commission enforcement while Admin reviews them. A real GCash integration would require a payment provider and server-side payment verification; the PayDemo screen is only a simulation.
   - Account startup now overlaps Supabase Auth validation with the app-state read, and login/email verification return the account state in the same response to avoid a second fetch. Deploy both the updated `supabase/functions/api/index.ts` Edge Function and frontend files (`app.js` and `supabase-api.js`) to receive these improvements. Supabase/network cold-start latency may still vary and must be measured after deployment.
   - "Forgot password?" sends a Supabase recovery email to the address entered on the login form. The recovery link returns to the app's password reset page.
   - In Supabase > Authentication > URL Configuration, allow the app URL as a redirect URL (for example, `https://<your-username>.github.io/agrirenta/**` and your local development URL). Recovery emails require a real, deliverable email address.
   - Supabase's built-in email service has strict sending limits. If recovery requests are rate limited, wait for the limit to reset or configure custom SMTP under Authentication > SMTP Settings.

   ## Google sign-in (optional)

   1. Google Cloud Console: create an OAuth client (Web application).
      - Authorized JavaScript origins: `https://<your-username>.github.io`
      - Authorized redirect URI: `https://<project-ref>.supabase.co/auth/v1/callback`
   2. Supabase > Authentication > Sign In / Providers > Google: enable, paste Client ID and Client Secret, Save.
   3. Supabase > Authentication > URL Configuration: Site URL = `https://<your-username>.github.io/agrirenta/`
      and add `https://<your-username>.github.io/agrirenta/**` to Redirect URLs.
   4. Re-deploy `supabase/functions/api/index.ts` in the Edge Function editor.

   The "Continue with Google" button is on both the Log in and Create account pages.
   After a person's first Google sign-in, AgriRenta asks them to choose **Customer** or **Equipment owner** and create an AgriRenta password. Selecting **Finish registration** saves the account setup and continues to ID verification; it does not replace the email/password registration form.
   Admin accounts sign in with email and password. Use a unique, strong password for the admin account.
