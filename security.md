# Security Notes

## Implemented protections

- **Account setup and passwords:** First-admin creation requires the one-time `INVENTORY_SETUP_KEY`; setup is disabled after an admin is configured. Passwords must be at least 12 characters and are stored as PHP password hashes. Legacy sample accounts are disabled and their old hashes removed.
- **Login and sessions:** Failed logins are limited to five per email/client-address pair within 15 minutes. Strict, cookie-only sessions use `HttpOnly` and `SameSite=Strict`; session IDs rotate at authentication, inactive sessions expire, and active account status is checked.
- **Request authorization:** Every POST requires a session CSRF token. The API enforces role permissions server-side: administrators manage users/settings and approve requests; inventory staff manage inventory; custodians and lab technicians record stock movements; viewers are read-only. Only administrators receive user-list data. The API also prevents removing your own account or the last active administrator.
- **Input and database safety:** JSON fields, types, lengths, roles, and quantities are validated. Database queries use prepared statements. Stock changes and their transaction records are atomic, and stock levels cannot fall below zero.
- **Upload and output safety:** Product images are checked for actual PNG/JPEG content and size. User-provided values are escaped in the interface, and CSV export guards against spreadsheet formulas.
- **HTTP and error protections:** Content Security Policy, frame denial, content-type and referrer protections are set. API responses are non-cacheable; unexpected errors are logged instead of exposing database details.

## Important limitations

- SQLite is stored under the web document root and tracked in Git at `database/inventory.sqlite`; it could expose account and inventory data. Keep sensitive data out of the committed database and prevent direct web access or move it outside the document root before deployment.
- The quick stock-adjustment endpoint can complete stock-outs without enforcing the approval setting. Review this before relying on approval workflows.
- Passwords may be up to 200 characters; PHP's default password algorithm may use bcrypt, which only considers the first 72 bytes. Enforce a byte limit or configure an appropriate password hashing algorithm.
- Password reset/change, MFA, detailed actor auditing, and backup/restore are not implemented. Login throttling is per email/address pair, not global per account.
- Use HTTPS and a production web server; the PHP built-in server is for local development only. Secure-cookie and HSTS behavior depends on PHP detecting HTTPS correctly.
