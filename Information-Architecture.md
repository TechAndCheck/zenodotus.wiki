🐦 **Note:** We also have a [🔒 private Google doc](https://docs.google.com/document/d/1IXfbbfHew7bq4emEeXNC99-3vR0uA1HWP3dP5g43BLM) for the content of these pages. That document may be out of sync with this one depending on which is being iterated-on at the moment. I'll try to bring them into sync.

### Overall

- Fact-Check Insights is available at `www.factcheckinsights.com`
- Media Vault is available at `www.{tbd}.com`
   - All authentication-related (login, etc.) and authenticated (post-login app) Vault pages will be served from `vault.factcheckinsights.com` so that it can share the auth cookie with Insights.

### Insights Sitemap

#### When not logged in:

- Logo: Goes to home page
- Download the Data: Describes how to request access
- Guide to the Data: Explanations about what the data is and how to use it
- Highlights: Examples and illustrations of interesting data, charts, etc.
- About Us: About the lab, team, credits/acknowledgements, etc.
- Contact
- Request access: Application form for requesting an account.
- Log in

![Insights - Public](https://user-images.githubusercontent.com/4731/185960769-8a534564-639c-4a8e-86c2-8f69c8a6ce2b.png)

#### When logged in:

- Logo
- Download the Data: Allows downloading the data
- Guide to the Data
- Highlights
- About Us
- Contact
- (User's Name): This will collapse to a drop-down (displaying only the user's name) at smaller screen sizes.
  - Settings
  - Log out

![Insights - Logged In](https://user-images.githubusercontent.com/4731/185960789-b4655b96-ad5a-4958-b652-a7b8d67b1311.png)

### Vault Sitemap

This site will be hosted at a Vault-specific domain (TBD), but the login pages and the post-login Vault itself will be hosted on `vault.factcheckinsights.com`.

#### When not logged in:

- Logo: Goes to home page
- About Us
- Contact
- Request access
- Log in
  - Accessible from the public site, but hosted by `vault.factcheckinsights.com`
  - This should still render the navbar with the other links on it

![Vault - Public](https://user-images.githubusercontent.com/4731/185961061-81dc7e6b-a6e8-466b-a537-0ffb6e9edb54.png)

#### When logged in:

- Logo: Goes to home page
- Dashboard: Contains search bar, most recent archived item feed, whatever else we want
- [Search bar]: Allows searching from any page
- About Us
- Contact
- (User's Name): This will collapse to a drop-down (displaying only the user's name) at smaller screen sizes.
  - Settings
  - Log out

![Vault - Logged In](https://user-images.githubusercontent.com/4731/185974902-44473640-8fba-4d2f-b837-f21f9b8c895e.png)

### 🔒 Authentication pages

The site will require registration to download the Insights data and (if granted permission) to use Vault.

- Request access
  - Applicants enter name, email, and some other application details for T&C folks to evaluate
  - Applicants must confirm email address before application is actually sent to admin inbox
  - If approved, applicants will become users and must create a password
- Log in
  - Forgot/reset PW
  - Would like to support MFA
- Settings (change email, password, name, etc.)
- Delete account

### 🔒🔒 Administration

These pages will be accessible through an admin-only menu when admins are logged in.

- Applicant management
  - View registration request inbox
  - Approve/deny registration requests
- User management
  - Enable/disable users
  - Grant user permissions (e.g., MediaVault access)
  - Trigger user reset emails
- Media management
  - Hide/show media
  - Possible: selective media hiding based on user attributes (e.g., geography)
  - Delete media
- Job management
  - View current jobs
  - Delete/restart jobs
