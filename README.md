# vOck — Organize group events in 5 steps. Zero sign-up needed.

* **Live Web App:** `vockapp.com`
* **X (Twitter):** `@vockapp`
* **Product Hunt:** `https://producthunt.com/products/vock`

---

### Why vOck?
Organizing a group dinner, a football match, or a meetup shouldn't require forcing everyone to download an app, create an account, or hand over personal data to tracking cookies.

### Key Features (`vOck Verified Core`)
* ⚡ **Linear 5-Step Flow:** Set up multi-date events with GPS/map links (Google Maps & Amap) and participant caps in seconds.
* 🎟️ **Click & Grab (Atomic Anti-Overbooking):** PostgreSQL `FOR UPDATE` spot-locking + live WebSocket updates so seats fill cleanly without race conditions.
* 🔒 **100% Zero-Knowledge & GDPR by Design:** Event details and names are encrypted client-side (AES-GCM), guest PINs use salted `SHA-256`, and names are masked (`Name I.`).
* 🧹 **12h Auto-Wipe:** All event records are automatically purged from the cloud 12 hours after the event ends (`pg_cron`).
* 📄 **100% Offline HTML Reports:** Export a self-contained event summary with embedded QR code and map links—works completely offline.
* 🌍 **7 Languages & Installable PWA:** Available in English, Italian, Spanish, French, German, Portuguese, and Chinese.

---

*Note: This public repository serves as the official overview and documentation hub for vOck.*
