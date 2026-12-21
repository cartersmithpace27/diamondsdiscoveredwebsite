# diamondsdiscoveredwebsite


## Site notes

### The Other Boys of Summer screening (Feb 7, 2027)
- **Menu item:** "Documentary Screening" sits right under Home in the top menu on every page and links to `/other-boys-of-summer-documentary-screening`. Added Dec 21, 2026. Keep it at least through **Sunday, February 7, 2027**.
- **After the event:** plan is to keep the screening page and likely the menu item, and turn the page into a recap of the event (photos, panel, any media coverage). Decide then whether the menu item stays.
- **Panelist invite pages:** private, unlisted pages at `/invite/<name>` (for example `/invite/terence-moore`). They are marked noindex, are not in the menu or sitemap, and are temporary. Each one uses the Netlify form `panelist-rsvp`, which emails each RSVP to carter.smith27@paceacademy.org (plus the site-wide Gmail rule). Remove the invite pages and their `_redirects` lines after Feb 7.
- **Menu note:** the menu is copied into each page's HTML (not shared), so a menu change has to be made in every page.
