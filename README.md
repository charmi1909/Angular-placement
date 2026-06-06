# Weather Dashboard

A responsive Angular weather dashboard that connects to the [OpenWeatherMap API](https://openweathermap.org/) for real-time weather analytics and multi-day forecasts.

## Features

- **Current weather** — Temperature in Celsius, humidity, wind, pressure, and sunrise
- **Geolocation** — Uses browser location or defaults to Bengaluru
- **City search** — Debounced RxJS search with `debounceTime`, `distinctUntilChanged`, and `switchMap`
- **7-day forecast** — Aggregated timeline from OpenWeatherMap forecast5 API
- **4-day averages** — Mathematical means for temperature, humidity, wind, and pressure
- **Loading & error states** — Blue progress bar while loading, yellow retry UI on failure
- **Auth guard** — Login required to access the dashboard
- **Tailwind CSS** — Fully responsive glassmorphism UI

## Prerequisites

- Node.js 20+ (Angular 21)
- OpenWeatherMap API key ([free tier](https://openweathermap.org/api))

## Setup

1. Clone the repository and install dependencies:

```bash
npm install
```

2. Add your OpenWeather API key (either option works):

```bash
copy .env.example .env
```

Edit `.env` and set `OPENWEATHER_API_KEY` to your key, **or** edit `src/environments/environment.secrets.ts` directly.

Get a free key at [openweathermap.org/api](https://openweathermap.org/api). New keys can take up to 2 hours to activate.

3. Start the dev server:

```bash
npm start
```

4. Open `http://localhost:4200` — sign in with any username and a password of 4+ characters.

## Scripts

| Command         | Description       |
| --------------- | ----------------- |
| `npm start`     | Dev server        |
| `npm run build` | Production build  |
| `npm test`      | Unit tests        |

## GitHub Pages Deployment

1. Update `baseHref` in `angular.json` production config to match your repo name (default: `/weather-dashboard/`).

2. Build for production:

```bash
npm run build
```

3. Deploy the `dist/task/browser` folder to GitHub Pages (gh-pages branch or Actions).

4. Set your API key in `src/environments/environment.prod.ts` before building.

## Project Structure

```
src/app/
├── core/
│   ├── guards/          # Auth & guest route guards
│   ├── models/          # TypeScript interfaces
│   └── services/        # Auth, weather API, state, geolocation
├── features/
│   ├── auth/            # Login page
│   └── dashboard/       # Main weather dashboard & child components
└── shared/components/   # Loading bar, error retry, skeleton
```

## Branching Strategy (recommended)

- `main` — stable production-ready code
- `develop` — integration branch
- `feature/*` — feature branches with atomic commits

## Demo Credentials

Any username with a password of at least 4 characters.
