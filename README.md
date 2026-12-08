# SwachhSetu AI — Project Swachh (Jabalpur, India)

SwachhSetu AI is a pure frontend civic waste-reporting, AI classification, hotspot-mapping, and municipal prioritization web application built for **Project Swachh** in **Jabalpur, Madhya Pradesh, India**.

It runs entirely in the browser using **HTML, CSS, and JavaScript** with **zero Node.js or Python dependencies** and persists all submitted reports in browser `localStorage`.

---

## Implemented Modules

1. **Citizen Reporting (`js/app.js`, `js/storage.js`)**
   - Upload a real photograph of a garbage location (resized and compressed client-side for `localStorage`).
   - Select a Jabalpur ward/area (with built-in Jabalpur geographic centroids), optional browser GPS or interactive map pin-picker, specific landmark, description, and waste category (`organic`, `plastic`, `paper`, `mixed waste`, `construction waste`, or auto-suggest).
   - Validates submissions (photo required, area/landmark required, minimum meaningful description, anti-spam gibberish detection, exact duplicate photo blocking, and 24-hour same-reporter cooldown).
   - Assigns a unique tracking ID (`SS-JBP-YYYYMMDD-XXXX`) to every accepted report.

2. **AI Waste Detective (`js/ai-detective.js`)**
   - **With Backend AI Proxy (Zero Frontend Keys)**: When an Admin configures a server-side AI proxy endpoint (see `proxy-example/worker.js`), uploaded images are sent to that proxy where `GEMINI_API_KEY` stays strictly in server-side environment variables—never in frontend code, `localStorage`, or browser Network requests.
   - **Without Backend Proxy / Proxy Failure (Honest Rule-Based Fallback)**: Explicitly discloses that **image pixels were NOT analyzed**, and uses transparent keyword rules over the citizen's description, landmark, area, and manual category selection to suggest category, severity, and municipal action. It never pretends to analyze images when visual AI is unavailable.

3. **Garbage Hotspot Map (`js/map-view.js`, `js/hotspot-engine.js`)**
   - Interactive **Leaflet + OpenStreetMap** map centered on Jabalpur, Madhya Pradesh (`23.1685° N, 79.9380° E`) with OpenStreetMap attribution and distinct markers for **Pending**, **Verified**, and **Resolved** reports.
   - Plots **only actual submitted reports** with valid coordinates (zero preloaded sample reports or fake locations), clicking any marker opens its full report details.
   - Groups repeated complaints by normalized `area + landmark` or spatial proximity (`<= 450m`, or `<= 250m` across adjacent areas) and draws hotspot rings for locations with `2+` complaints.

4. **Municipal Dashboard (`js/charts.js`, `js/hotspot-engine.js`, `js/app.js`)**
   - Displays live KPIs (`Total Reports`, `Pending Reports`, `Resolved Reports`, `Recurring Hotspots`) — starting at `0` when empty.
   - Renders waste category and severity/status charts (`No data available yet` when empty).
   - Computes **Collection Priorities** for active reports using:
     `Priority Score = Severity (Low 20 / Med 45 / High 75) + Repeated Site (+15 per extra complaint, max 45) + Report Age (+5 per 6 hours open, max 30)`.
   - Allows municipal staff to filter/search reports, update status (`Pending`, `In Progress`, `Resolved`), save staff dispatch notes, inspect photos/AI reasoning, export JSON, or reset storage.

5. **Community Participation (`js/storage.js`, `js/app.js`)**
   - Tracks verified citizen contributions from named valid submissions only.
   - Awards `+20` base points per valid report, `+5` bonus for detailed descriptions (`45+` characters), and `+10` impact bonus when marked `Resolved`.
   - Blocks duplicate images and spam from submission, and assigns `0` points for anonymous reports, flagged fake reports, or same-citizen repeat complaints at the same landmark within 24 hours.

6. **Admin Passkey Access & Full-Page Control (`js/app.js`, `js/storage.js`)**
   - Click **Admin Access** in the top-right header and enter passkey `9876` to unlock Admin Control Mode across the entire application.
   - **Judge Reports (Real vs Fake)**: Mark any report as **Verified Real** or **Flagged Fake** (with optional judgment reason) from the Dashboard, Hotspot Map, Community Log, or Report Detail Modal. Flagged fake reports automatically have points revoked (`0 pts`) and are excluded from active hotspots and municipal collection priorities.
   - **Full Page Management**: Override waste categories and severities, update collection statuses, edit staff dispatch notes, adjust the recurring hotspot threshold, delete individual reports, purge fake reports, import/export JSON, or reset all browser data.

---

## Setup & Running Locally

No build tools, package managers, or backend servers are required.

1. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox), **or** open the folder with any static file server.
2. *(Optional)* To enable visual Gemini AI without exposing any API key in the browser, deploy `proxy-example/worker.js` (e.g., on Cloudflare Workers) with `GEMINI_API_KEY` set as a server secret, unlock **Admin Access** (`9876`), and enter the proxy URL under **Rule-Based Fallback** -> **Backend AI Proxy URL**.
3. *(Optional)* Click **Admin Access** in the header and enter passkey `9876` to unlock Admin judgment and full-page management controls.

---

## Honest Limitations

- **Browser-Local Storage**: Reports, photos, and settings are stored in the current browser's `localStorage` (~5 MB browser limit). Data is not shared across devices or browsers unless exported/imported as JSON.
- **No Frontend API Keys**: Pure HTML/CSS/JS cannot hide a secret if the browser calls a third-party API directly, so frontend API key input and `localStorage` key storage have been removed. Visual Gemini AI requires deploying a server-side proxy (`proxy-example/worker.js`).
- **OpenStreetMap & Leaflet CDN**: Interactive map tiles require internet access to load Leaflet (`unpkg.com`) and OpenStreetMap (`tile.openstreetmap.org`) tiles responsibly on demand. If offline, the map shows a graceful fallback notice while reporting, AI fallback, and municipal dashboard tools continue working.
- **No Fake Image Inspection**: When no backend AI proxy is configured (or if a network/API error occurs), the fallback analyzes text/metadata only and explicitly warns that the uploaded photograph was not visually inspected.
