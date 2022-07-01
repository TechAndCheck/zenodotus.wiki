## Sitemap

#### Public Area
- Welcome / Home
- Fact-Check Data: Description page of what the data is and how to get access
  - Depending on length, this could perhaps be reduced to just a section on the home page, but it is nice to have a stable URL to link to / share.
- MediaVault: Description page of what the vault is and how to get access
  - Depending on length, this could perhaps be reduced to just a section on the home page, but it is nice to have a stable URL to link to / share.
  - We may not _want_ to publicize this much.
- ClaimReview: [schema](https://schema.org/ClaimReview) description page
- MediaReview: [schema](https://schema.org/MediaReview) description page
- Insights (data dashboard, charts, etc.)
- About / Team / Credits / Contact
- Apply for an Account
- Sign in / Forgot password / etc.

#### 🔒 User Area
- Download Data
- MediaVault
- Settings

#### 🔒🔒 Admin Area
- Account requests (approve/deny)
- User management (enable/disable/permissions)
- Media vault management
- Scrape job status management

## Functional Architecture

### Media Archive Search/Browse Experience

Conceptually, searching and browsing are two distinct activities. Technically, they share a lot of interface and UX. In both cases, you likely want to filter the dataset by the same set of attributes. "Search" just adds a particular needle shape to the filter attributes.

**Scopes:**

- **For searching only:** By input (text, URL, image match, video match)
- By media type (image, video, etc.)
- By service (Instagram, Twitter)
- By author (`*_user`)
- By publication date
- By scrape date?
- By related fact check status (if there are any)?
- By language? (eventually)

**Actions:**

- Navigate through set
- Drill into individual piece of media

### Fact Check Database Search/Browse Experience

Similar to the above, but customized around the fact checks themselves rather than attached media.

🙋 If it's possible for a single search/browse experience to artfully handle looking for either fact checks or media specifically, then we should handle it both. I think the intent and attributes are different enough that we shouldn't worry about targeting that yet.

**Scopes:**

- TBD

**Actions:**

- Navigate through set
- Drill into individual fact checks
- Download fact check data

### View Pages/Components

These will have both actual canonical view pages, and component representations that can show up around the site. (I.e., a piece of media should have its own canonical URL, and also have a simplified representation that would show up in a grouped view, i.e. search/browse results, on an author page, etc.) Most generic form of each is the entity's own metadata + related other entities.

- Media (e.g., Instagram post, TikTok video, etc.)
  - Download in archive format
- Fact Check
- Author (`*_user`)

### Users

The site will require registration to do anything more than admire the sidewalk display.

- Request registration (requires approval)
- Login
  - Forget/reset PW
  - Should support (require?) MFA
- Settings
- Search history
- Delete account

### Administration

- User management
  - View registration request inbox
  - Approve/deny registration requests
  - Enable/disable users
  - Trigger user reset emails
- Media management
  - Hide/show media
  - Delete media
- Job management
  - View current jobs
  - Delete/restart jobs