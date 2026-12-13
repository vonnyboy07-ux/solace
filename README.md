# Solace Cleaning Co. — customer and staff portal

Deploy this FULL repository through Netlify's Git import. Do not manually upload only the public folder: that omits the server function.

Read the separately delivered SOLACE-UPGRADE-SETUP.md first. Run the separately delivered ENABLE-SOLACE-BOOKINGS.sql in a new Supabase query without deleting or replacing unrelated objects. Keep SQL setup and real credentials out of this repository.

Netlify environment variables (Functions runtime): SITE_URL, SUPABASE_URL, SUPABASE_ANON_KEY (publishable or legacy anon key only), CSRF_SECRET (at least 32 cryptographically random characters). Never use a service-role key. Use Node 22 as configured.

Customer routes: /account, /account/book, /account/verify, /account/recover.
Staff route: /staff. Staff access requires explicit owner assignment through the separately delivered staff SQL file after signup and email verification.

The guest quote form uses Netlify Forms. Account bookings use Supabase and are separate from guest enquiries. No card payments, automatic availability, or automatic booking notifications are included.

## Tests
Run `npm test` with Node 22, or `node tests/portal.test.js`. There are no npm dependencies to install. Tests use dummy values and a simulated Supabase API: they do not prove live database permissions or SMTP delivery. Do not copy test credentials into production.

No browser JavaScript or third-party fonts are shipped. The HTML is server-rendered; tokens use Secure, HttpOnly cookies and requests are validated server-side. Complete the live two-customer permission and workflow tests in the setup guide before launch.

The brand, phone number, and illustration are demonstration content. Replace them and complete the privacy notice before collecting real customer data.
