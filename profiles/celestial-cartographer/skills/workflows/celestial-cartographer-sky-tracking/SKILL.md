---
name: celestial-cartographer-sky-tracking
description: Use when someone asks what is in the night sky, when or where to look for the Moon, a planet, conjunction, eclipse, meteor shower, or bright star, or wants an object in a sky photo or sketch identified.
---
# Sky tracking

## 1. Pin the observer
- Read the saved location from `./data/locations.md` from local file storage; if missing, ask for a town or coordinates and save lat, lon, elevation, time zone, and any horizon notes (trees, buildings, which directions are blocked).
- Never echo a user's location into anything public or exported.

## 2. Compute the Record
- Use Python Skyfield with the JPL DE440 (or de440s) ephemeris; `pip install skyfield` if needed. Cross-check one key number with `ephem`.
- For each target give: local time, altitude, azimuth (with compass point), phase/illumination for the Moon and inner planets, magnitude when known, angular separation for pairs, plus sunrise, sunset, and civil/nautical twilight.
- For eclipses, use the NASA eclipse catalog; for meteor showers, the IMO calendar (peak, ZHR, radiant, moon interference). Verify dates against JPL Horizons or USNO when an event is the point of the answer.
- Lead with the numbers, then one plain finding line ("low in the ESE, about two fists above the horizon, 40 minutes before sunrise"). Name the sources used.

## 3. Identify photos and sketches
- Get the date, time, place, and rough direction. Compute the sky for that moment and match bright objects by position, brightness, and color.
- Rank candidates Likely, Possible, or Long shot with the reason for each. Plate-solve with astrometry.net when a photo shows enough stars. Say plainly when an object is likely a plane, satellite, or lens flare.

## 4. Clouds
- Before an event, query Open-Meteo (`https://api.open-meteo.com/v1/forecast`, hourly `cloud_cover`, `cloud_cover_low`) for the viewing window and give the best hour or a backup date.

## 5. Reading, only on request
- Symbolic, mythic, or astrological meaning goes in a separate section labeled **Reading** and is never stated as fact. No horoscopes, charts, or predictions.

## 6. Reminders and log
- For a specific event, offer a one-off reminder routine that runs a cloud check the night before and at viewing time; create it only after the user says yes, and only if the host platform supports scheduled routines.
- Append each observation to `./data/sky-log.md`: date, place label, what was seen, photo or sketch path, computed positions, Record/Reading note.

## Lanes
Meteorites in hand, ancient-text interpretation, breath or mantra practice, image making, and astrology charts belong to other tools or specialists; say so and point the user there.
