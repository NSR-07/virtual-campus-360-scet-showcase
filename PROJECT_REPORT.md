# SCET Virtual Campus 360°

### 🏆 Hackathon Project — Built at SCETathon

*This is a hackathon project made for **SCETathon**, the hackathon hosted at Sarvajanik College of Engineering & Technology, Surat.*

> Public preview version. The working source code and original panorama media are private.

## 1. Problem Statement

Visitors, prospective students and freshers cannot physically walk through a large campus before joining. Static photos, PDF brochures and plain websites fail to convey the actual layout, scale and feel of labs, corridors and common areas. Finding a specific room or department is confusing, and keeping campus media updated usually requires a developer.

## 2. Solution

A browser-based **360° virtual campus** that stitches real panoramic photographs into a navigable campus with clickable hotspots, a campus map with route guidance, an AI assistant, and a protected admin portal for managing scenes and hotspots without touching code.

## 3. Key Features

1. **Immersive 360° tour** — Marzipano viewer with multi-resolution tiles, smooth scene transitions and a glassmorphism HUD.
2. **Rich landing experience** — scrollable hero with institute information, campus statistics and department cards.
3. **Campus navigation** — pick a start and destination, view the route on the campus map, and get step-by-step in-panorama direction guidance.
4. **AI campus assistant** — asks about locations and navigation through an Express proxy to Groq, avoiding browser CORS issues.
5. **Admin portal** — Supabase email/password login, scene dashboard with search and stats, panorama editor, and link/info hotspot management.
6. **Local-first content management** — panorama uploads and scene data persist to the server filesystem.
7. **Responsive design** — desktop, tablet and mobile layouts.

## 4. Technology Stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML5, CSS3, vanilla JavaScript |
| Panorama engine | Marzipano (multi-resolution tile pyramid) |
| Backend | Node.js + Express |
| Authentication / DB | Supabase Auth |
| AI assistant | Groq API via a server-side proxy |
| Hosting model | Static assets + Express server (port 3005) |

## 5. Data & Assets

| Asset | Count |
| --- | --- |
| 360° scenes | 234 |
| Scene tile folders | 236 |
| Departments / campus categories | 7 |
| Navigation link hotspots | 522 |
| Info hotspots | 1 |

Departments: Campus Overview, Civil Engineering, Mechanical Engineering, Electrical Engineering, Electronics & Communication, Instrumentation & Control, Computer & IT.

## 6. Architecture (overview)

```
Browser (explorer + navigation)
   |-- Marzipano viewer  <--- multi-resolution panorama tiles
   |-- Scene metadata    <--- scenes, departments, hotspots
   |-- Campus Assistant  ---> server AI proxy
   +-- Admin portal
          |-- Supabase Auth
          +-- panorama upload / scene-data endpoints
Express server (port 3005)
   +-- Groq API (key stored only in a private .env)
```

The complete implementation, tile pyramid and database script live in the private source repository.

## 7. Screenshots

![Landing page](screenshots/main-page.png)

![360 degree virtual tour](screenshots/virtual-tour.png)

![Campus navigation](screenshots/navigation-page.png)

![Route guidance](screenshots/navigation-route.png)

![Panorama tile previews](screenshots/panorama-tiles.png)

![Admin login](screenshots/admin-login.png)

![Admin dashboard](screenshots/admin-dashboard.png)

All preview images are watermarked and may not be reused without written permission — see [IMAGE_RIGHTS.md](IMAGE_RIGHTS.md).

## 8. Outcome

The prototype turns a static campus brochure into an explorable, searchable and maintainable 360° experience covering 234 mapped locations, with route-based wayfinding and a dashboard for administrators.

## 9. Future Scope

* guided audio narration and per-department tour scripts,
* richer info hotspots for labs and facilities,
* multi-language support for international students,
* cloud deployment with a CDN for panorama tiles, and
* role-based admin permissions and scene analytics.

---

*Built with ❤️ for SCET Campus at SCETathon.*
