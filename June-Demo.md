# Purpose
Coming up on June 22nd, 2022 we will be demoing the entire Zenodotus archive project to the gathered host of international fact checkers in Oslo. Though the initial features are *mostly* done there's still quite a bit of work to go and this will serve as a place to plan what needs to be done, what could be done, what won't be done.

# Project Overview
Zenodotus (aka Project Greenhouse) is a system that encompasses two main use cases. The first is an archive of all ClaimReview created by all the fact-checkers in the world. This is intended to replace the Google Fact Check Database eventually as a neutral third-party system not beholden to the internal politics of Google or another company. The second is an archive of all images, photos, and audio referenced by fact-checkers when creating MediaReview content. For now, we're focusing on the latter of the features going towards June.

## Reasoning
The reason for the archive covers a few bases:
- Media that is fact-checked is often taken down from social media pages (indeed, this is somewhat the intended goal), however this also means that we no longer have a copy of the media that was actually fact-checked. This isn't very useful for reviewing previous fact checks or building tools on top of MediaReview.
- Misinformation and disinformation often begins in one region of the world and then spreads. On the IFCN mailing list one of the most common requests is if another fact-checker somewhere else has seen or debunked a piece of media that has popped up in someone's region. To that end, archiving all media that has been fact-checked will allow reverse image and video (perhaps audio as well) searching. Hopefully this will become a part of the workflow of any fact checker when doing due diligence in the course of their reporting.
- Provide a dataset for researchers and academics to build their tools off of (this is tertiary and not in the current scope due to legality questions we're still working out).

## Methodology
To accomplish our goals of archiving all the media that is tagged with MediaReview there are a number of different methods we must employ. These differ based primarily on the service we will be archiving from. Some, like Twitter, have a very useful and stable API and integrating with the system is trivial. Others do not make the information we are looking for available and so we have to rely on scraping. Implementing these scrapers can go from fairly straightforward (Instagram with a GraphQL object in the header) to a massive cat-and-mouse game as the site shifts its layout and structure on a weekly basis (Facebook). There's more details below regarding this game and mitigation techniques already implemented to manage it in XXXX.

Since scraping can take time (minutes sometimes), pretty much everything involved with the actual archiving is asynchronous using ActiveJob with SideKiq as the backend. So though a success message is shown the moment a url is submitted it is simply queued up on our external scraping server and waiting for a callback from there. This is necessary otherwise *everything* would come to a screeching halt every time something is submitted. This wouldn't be a huge concern if we have five threads running and only getting one scrape request every few minutes, but fact-checkers tend to dump all their ClaimReview/MediaReview at once and this would freeze the system something terrible.

## Current status

### Implemented
- Login/logout
- Scrape a url (Instagram, Twitter, Facbook)
- Search related images
- Text search
- View and delete jobs currently out for scraping
- View/play archived media
- View archived data about a user that has been scraped, including all the media assigned to a specific account that has been archived
- Deployed to production environment
- FactStream auto import including ClaimReview

### TODO for June Demo
- Flush out CRUD for users including registration/approval form
- Video search
- More MediaReview scrapers, including YouTube (in progress), TikTok, Rumble, BitChute, etc.
- Improve the UI/UX
- Brand design/collateral
- Apply brand design to interface (if possible)

### TODO Eventually

_We will clarify these timelines later._ 

- Super administration
- ClaimReview specific public-facing section
  - Downloading of full dataset
  - Updates since last week or whatever
  - Scraping of Google's Fact Check Tool for new ClaimReview
  - Scraping of fact-checkers' websites for embedded ClaimReview (FullFact etc.)
- ClaimReview text search
- Linking of accounts across multiple platforms? (This is hard)

# User Stories
User stories can be found at [this link](https://github.com/TechAndCheck/zenodotus/wiki/User-Stories).

# Project Planning
TBD (soon to be a GitHub Project).
