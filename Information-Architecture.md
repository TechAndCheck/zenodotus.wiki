## Sitemap

#### Public area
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

#### 🔒 User area
- Download Data
- MediaVault
- Settings

#### 🔒🔒 Admin area
- Account requests (approve/deny)
- User management (enable/disable/permissions)
- Media management
- Scrape job status/management

## FactCheck Insights functional architecture

### Users

The site will require registration to do anything more than admire the sidewalk display.

- Request registration (requires approval)
  - Go ahead and choose username/password (creates unapproved/unusuable user account) + provide some application details for T&C folks to evaluate/approve
- Login
  - Forget/reset PW
  - Should support (require?) MFA
- Personal settings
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

## MediaVault Functional Architecture

### Search/browse experience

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

### View Pages/Components

These will have both actual canonical view pages, and component representations that can show up around the site. (I.e., a piece of media should have its own canonical URL, and also have a simplified representation that would show up in a grouped view, i.e. search/browse results, on an author page, etc.) Most generic form of each is the entity's own metadata + related other entities.

- Media (e.g., Instagram post, TikTok video, etc.)
  - Download in archive format (JSON of object; binary media file; both zipped?)
- Author (`*_user`)
  - Includes all 
