---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: ["guide.html","privacy.html"]
---

# PaiYo site: home, guide and privacy

Scope: `index.html` (Persuade), `guide.html` and `privacy.html` (Read). One shared `style.css`.

Audience and job: Indian Android users deciding whether to install and trust PaiYo with their bank SMS, and existing users looking something up in the guide or privacy policy (weighted equally).

Action: install from Google Play; secondary, read the guide.

Proof and content: real app screenshots in `img/`, the exact privacy facts, the India-specific details. No reviews, ratings or download counts exist.

Constraints: sections, copy, links and screenshots stay as they are; the guide shell also lives in `tools/build-guide.py`; light and dark; phone widths first.

Request (9 Dec 2026): move the site from the 25 Nov black-and-white look "to a safer choice". The user chose "Match the app".

Decided: the app screenshots stay unlabelled. The finish review asked for a "Screens show sample data" line under the seven-screens intro; the user declined it ("Leave it out", 9 Dec 2026). Don't raise it again unless the screenshots or their figures change.

## Direction contract

THESIS: The site is the app's own look carried to the web, so a visitor coming from the Play listing or the app sees one product. It refuses the black-band, giant-headline launch page it replaces and the gradient-hero fintech template.

OWN-WORLD: Solid PaiYo indigo (#3629B7) app-bar band at the top of every page; a white sheet with 28px rounded top corners rising over the band's foot, as the app's screens do; white cards (16px radius) with a hairline and a soft indigo-tinted shadow; a pale indigo tint (#F2F1F9) for alternate sections; Poppins throughout; indigo pill buttons; category icons on coloured rounded tiles as in the app; the app's floating dock. Dark mode is the app's: true black, lifted indigo.

STORY: The visitor sees the app at work, learns it reads the alerts the phone already gets, sees all seven screens, understands nothing leaves the phone, notices it is made for India, then installs from Play or opens the guide.

FIRST VIEWPORT: Indigo band, full width. Nav row: icon and PaiYo at left, Home / Guide / Privacy pills at right. Left column: "Har pai ka hisaab." at about 56px, lead paragraph, white "Get it on Google Play" pill as the primary action (weight 600), outline "Read the guide", then a quiet "Android · free on Google Play" line under the buttons (no label above the heading). Right column: the Home screenshot in a phone frame about 280px wide. The white sheet's rounded top edge closes the band.

FORM: The app's established look, inherited rather than rolled. seed: none (pinned): "Light pages using the app's own indigo (#3629B7) as the one accent and Poppins like the app, with calm, moderate headlines and soft cards. Sections, copy and screenshots stay the same."

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
