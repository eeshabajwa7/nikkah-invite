# Nikkah invitation — Eesha & Saleh

A single-page digital invitation: a gatefold envelope that opens on tap, the Nikkah details and directions.

Two versions, served from one Vercel project:

| Path | Venue | Time |
|---|---|---|
| `/` (also `/club`) | Banera Country Club | 5:00 PM |
| `/masjid` | Grand Jamia Masjid, Bahria Town Lahore (with the timeline of the day and "No salami, no gifts") | 3:30 PM |

Each version is one self-contained `index.html` (images are embedded), so there is no build step.
The timeline ("The day") is shown on `/masjid` and hidden on `/` (`hidden` on `<section class="tl">`).
