# IntelliFence

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-19-20232A?style=flat-square&logo=react&logoColor=61DAFB">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-5-000000?style=flat-square&logo=express&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white">
  <img alt="Socket.IO" src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white">
  <img alt="Licence MIT" src="https://img.shields.io/badge/licence-MIT-3DA639?style=flat-square">
</p>

A public safety and monitoring system: live location tracking, geo-fenced danger zones, and incident reporting with an authority dashboard on the other side.

## Why

Emergency response breaks down in the gap between someone noticing a problem and the right person knowing about it. A phone call works for one person and one incident; it does not work for a city during a flood, or for a campus at night, or for an event with fifty thousand people in it.

IntelliFence closes that gap with the location data a phone already has. People share their position while a safety session is active, restricted zones are drawn on a map and trigger an alert when someone enters one, and an SOS creates an incident that an authority sees immediately with the coordinates attached. The authority side is the point: monitoring without a responder is just a map.

## What it does

**For a member of the public**

- Sign up, sign in, and start or stop a safety session
- Share live location from the browser while the session runs
- One-tap SOS that creates an incident at the current position
- A warning when entering a zone marked as restricted or high-risk
- Report an incident or a zone they believe should exist, with a location
- Notifications from the authority

**For an authority**

- A live map of active sessions and their movement
- An incident queue with status: pending, responding, resolved
- Create, edit, approve or reject danger zones, singly or in bulk
- Confirm or resolve zones that came in from public reports
- A dashboard with active users, incident counts and case records
- Broadcast announcements to everyone active

## How it works

**Geo-fencing is point-in-polygon.** Zones are stored as a polygon of coordinates (plus an optional radius and hexagon vertices for generated ones), and a location update is tested with a ray-casting check in `backend/utils/geofence.js`. Distance between points uses the haversine formula. There is no PostGIS and no spatial index: the zone set is small enough to test directly, which is the honest trade for a project at this scale.

**Zones carry their own trust.** A zone created by the public is not live immediately. It carries a `confidence`, a `verificationScore`, a list of `confirmations` from other users, and an `approved` flag that an authority sets. Zones also carry a `riskLevel`, an `alertLevel`, an `expiresAt` so a temporary event zone does not outlive the event, and a `fingerprint` so the same incident reported twice does not become two zones.

**Zones can come from the news.** A cron job pulls Indian news RSS (Google News, Times of India, The Hindu, Indian Express, Tribune India), filters the articles, and sends them to Gemini to extract structured incidents: type, location, severity. Each extracted incident becomes a candidate zone after geocoding, with a radius chosen per incident type. This is why the project has an AI dependency at all: the alternative is a person reading news feeds all day.

**Real time is Socket.IO.** Location updates, new incidents, and authority notifications are pushed over the socket rather than polled, so the dashboard moves when the field does.

## Stack

- **Frontend:** React 19, TypeScript, TanStack Router, TanStack Query, Tailwind 4, shadcn/ui on Radix, Leaflet, Recharts, Socket.IO client, Zod
- **Backend:** Node.js, Express 5, Mongoose, Socket.IO, node-cron
- **Database:** MongoDB
- **AI:** Gemini 2.5 Flash via `@google/genai`, for turning news articles into structured incidents

## Layout

```
backend/
  routes/         auth, location, zones
  controllers/    auth, location, zone
  models/         User, Location, Zone, CaseRecord, newsArticle
  middleware/     authMiddleware, authorityCheck, rateLimiter, validators
  services/       aiZoneService, newsService
  ai/             prompt, schema, validation of the model's response
  cron-job/       newsCron, aiCron
  utils/          geofence, geocodeLocation, normalizers per news source
frontend/
  app-companion-main/
    src/routes/   index, login, signup, dashboard, location, admin, cases,
                  notifications, reports, profile, settings
```

## Running it

```bash
cd backend
npm install
```

`backend/.env`:

```
PORT=5000
JWT_SECRET=...
DATABASE_URL=mongodb://...
GEMINI_API_KEY=...
FRONTEND_ORIGIN=http://localhost:8080
```

```bash
npm run dev
```

The frontend:

```bash
cd frontend/app-companion-main
npm install
npm run dev
```

The backend serves the built frontend from `frontend/app-companion-main/dist` when that build exists, so a single process can serve both.

## Status

Built as a Smart India Hackathon project (SIH25002) and kept as a working prototype. The core loop works end to end: session, live location, zone entry, SOS, authority dashboard. It has not been deployed for real use, and the things a real deployment needs (audited consent flows, data retention limits, a hosted geocoder, push notifications that survive a closed tab) are not in it.

## Licence

MIT
