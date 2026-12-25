# 🎬 FilmFanatic

*[Leer en español](README.es.md)*

FilmFanatic is a web application built with **React** to search, explore and discover **movies and TV shows**, with IMDb links, where to watch them, trailers, cast, reviews and favorites. It uses **The Movie Database (TMDb)** API.

![FilmFanatic main screen](docs/captura.jpg)

---

## ✨ Features

- Real-time search for movies and TV shows (with debounce)
- **Movies / TV shows** switch
- Filters: Popular, Recent, Top rated, All time, and by genre
- Full details: year, runtime, age rating, genres, votes, synopsis
- Built-in YouTube trailer
- **Cast with photos** → actor page with biography and filmography
- User **reviews** and **similar titles**
- **Where to watch**: streaming platforms (JustWatch data via TMDb)
- Configurable external link (IMDb by default; the user can change the domain)
- Persistent **favorites**
- **Light / dark mode** with an animated transition
- **Spanish / English** (content and interface)
- **Adult content filter** (Show / Blur / Hide) based on age rating
- Two interaction modes: inline details or pop-up window
- **Shareable links** for each movie, show and actor (react-router)
- **Share button** (copy link, WhatsApp, X, Facebook, native) with an **Open Graph preview** for social network bots
- **Load more** (pagination) and loading skeletons
- TMDb attribution, error handling, accessibility (focus trapped in modals)
- Installable PWA
- Shark-related results are excluded (as required)

---

## 🧰 Technologies

- React, React Router
- Axios
- TMDb API (serverless proxy that hides the key in production)
- React Slick (carousel)
- CSS with variables (light/dark themes)

---

## 📁 Structure

```
api/
├── tmdb.js            # Serverless proxy (Vercel) that hides the API key
└── preview.js         # Open Graph preview when sharing links
src/
├── App.js             # Main orchestrator
├── api.js             # All TMDb calls + helpers
├── i18n.js            # ES / EN texts
├── Icons.js           # SVG icons
├── sharkFilter.js     # Shark movie filter
├── MovieCarousel.js   # Carousel
├── DetailModal.js     # Expanded details (cast, reviews, similar titles)
├── PersonModal.js     # Actor page + filmography
├── SettingsMenu.js    # Settings (language, order, theme, content, link)
├── StarRating.js      # 1–5 stars with halves
├── Review.js          # Single review
└── ... (.css styles)
```

---

## 🛠️ Local installation

```bash
npm install
npm start
```

Create a **`.env`** file in the root folder with your TMDb key (development only):

```
REACT_APP_API_KEY=your_tmdb_key
```

> Get a free key at https://www.themoviedb.org/settings/api

---

## 🚀 Deployment (Vercel) with the API key hidden

In production the app does **not** use `REACT_APP_API_KEY` (it would be exposed in the browser). Instead it calls the serverless proxy `api/tmdb.js`, which keeps the key on the server side.

Steps:

1. Upload the project to Vercel.
2. In **Settings → Environment Variables** add:
   - `TMDB_API_KEY` = your TMDb key
   - (Do not define `REACT_APP_API_KEY` in production, so the key never reaches the browser.)
3. Deploy. Shareable routes (`/movie/123`, etc.) work thanks to `vercel.json`.

---

## 🧪 Tests

```bash
npm test
```

They cover the key functions: shark filter, link URL building, adult rating and language.

---

## 📄 License

MIT. Data credits: The Movie Database (TMDb). This product uses the TMDb API but is not endorsed or certified by TMDb.
