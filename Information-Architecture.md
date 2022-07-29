🐦 **Note:** This sitemap is currently being collaboratively edited by the T&C team via a Google doc ([🔒 private link](https://docs.google.com/document/d/1IXfbbfHew7bq4emEeXNC99-3vR0uA1HWP3dP5g43BLM)). This page is closer to a snapshot and may not be current. Don't consider this page canonical until this canary note is removed. (We really need a canary emoji.)

### Sitemap

- Welcome / Home
- Download the Data: Either a link to download the data, or a description of how to request access, depending on if the user is authenticated + authorized or not.
- Guide to the Data: Guide to the [ClaimReview](https://schema.org/ClaimReview) and [MediaReview](https://schema.org/MediaReview) schemas (partially adapted from the [ClaimReview Project](https://www.claimreviewproject.com/) site) and anything else to know about the data download.
- Visualizations/Highlights: Examples and illustrations of interesting data, charts, etc.
- MediaVault: If authorized, the user will have access to the MediaVault.
  - Search/Browse
  - Author page: Shows media by author and allows downloading of MediaReview data for that author
  - Media page: Shows individual piece of media (as canonical URL)
- About the lab: About the lab, team, credits/acknowledgements, contact.
- Contact
- Sign up / Request account: Page for requesting access to the site.
- Log in

### 🔒 Users

The site will require registration to download the FCI data and (if granted permission) to use MediaVault.

- Request an account
  - Applicants enter email address and provide some application details for T&C folks to evaluate
  - Applicants must confirm email address before application is actually sent to admin inbox
  - If approved, applicants will become users and must create a password
- Log in
  - Forgot/reset PW
  - Would like to support MFA
- Settings (change email, password, name, etc.)
- Delete account?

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
