🐦 **Note:** This sitemap is currently being collaboratively edited by the T&C team via a Google doc ([🔒 private link](https://docs.google.com/document/d/1IXfbbfHew7bq4emEeXNC99-3vR0uA1HWP3dP5g43BLM)). This page is closer to a snapshot and may not be current. Don't consider this page canonical until this canary note is removed. (We really need a canary emoji.)

### Overall

- Fact-Check Insights is available at `www.factcheckinsights.com`
- Media Vault is available at `www.{tbd}.com`
   - All authentication-related (login, etc.) and authenticated (post-login app) Vault pages will be served from `vault.factcheckinsights.com` so that it can share the auth cookie with Insights.

### Insights Sitemap

- Welcome / Home
- Download the Data: Either a link to download the data, or a description of how to request access, depending on if the user is authenticated + authorized or not.
- Guide to the Data: Explanations about what the data is and how to use it.
- Highlights: Examples and illustrations of interesting data, charts, etc.
- About: About the lab, team, credits/acknowledgements, contact.
- Contact
- Request access: Application form for requesting an account.
- Log in

### Vault Sitemap

This site will be hosted at a Vault-specific domain (TBD), but the login pages and the post-login Vault itself will be hosted on `vault.factcheckinsights.com`. When the user is logging in, signing up, or in the Vault, the navigation will be different and we'll need to have something like "Back to home" or something

#### When not logged in:

- Home
- About
- Contact
- Request access
- Log in
  - Accessible from the public site, but hosted by `vault.factcheckinsights.com`
  - This should still render the navbar with the other links on it

#### When logged in:

- Dashboard
- [Search bar]
- Settings
- Log out

### 🔒 Authentication details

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

### MediaVault Functional Architecture

#### Search/browse experience

Conceptually, searching and browsing are two distinct activities. Technically, they share a lot of interface and UX. In both cases, you likely want to filter the dataset by the same set of attributes. "Search" just adds a particular needle shape to the filter attributes.

**Scopes:**

- **For searching only:** By input (text, URL, image match, video match)
- By media type (image, video, etc.)
- By platform (Instagram, Twitter)
- By author (`*_user`)
- By publication date
- By archive date?
- By related fact check status (if there are any)?
- By language? (eventually)

**Actions:**

- Navigate through set (incl. pagination)
- Drill into individual piece of media or author

#### View Pages/Components

These will have both actual canonical view pages, and component representations that can show up around the site. (I.e., a piece of media should have its own canonical URL, and also have a simplified representation that would show up in a grouped view, i.e. search/browse results, on an author page, etc.) Most generic form of each is the entity's own metadata + related other entities.

- Media (e.g., Instagram post, TikTok video, etc.)
  - Download in archive format (JSON of object; binary media file; both zipped?)
- Author (`*_user`)
  - Includes all media associated with that author
  - Download collection of media for that author in archive format
