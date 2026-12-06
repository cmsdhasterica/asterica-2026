# ASTERICA 2026 website

Open index.html in a browser to view the local website. The pre-fest programme contains 54 events, grouped by date or submission window. Selecting an event opens its own detail view with the date, fee, event rules, and coordinator contacts.

## Website details

- Fest: ASTERICA 2026 — The Carnival
- College: College of Medicine and Sagore Dutta Hospital, Kolkata
- Main fest dates: 20–22 December 2026
- Contact: cmsdh.asterica2026@gmail.com
- Official college website: https://comsdh.org.in/

## Where pre-fest information lives

The event information is in prefest-events.js. Each event has a unique ID and includes its name, category, date or entry window, fee, coordinators, phone numbers, rules, and any supplied event poster. The home page reads this list to build date-wise event cards. Each card opens prefest-event.html?event=event-id, which displays the matching details.

When event information changes, update prefest-events.js in both the project folder and publish-work folder. Keep the two copies identical. The publish-work folder contains the matching files prepared for a future website update; nothing is published automatically when you edit them.

## Main website files

- index.html: home page, main events, and date-wise pre-fest listing.
- prefest-events.js: editable list of all pre-fest event information.
- prefest-event.html: reusable detail page opened by each event card.
- assets: fest logos, posters, and other image files.

The site is static and can be hosted on GitHub Pages, Netlify, or another static hosting service. It uses Google Fonts when online and falls back to installed fonts when offline.
