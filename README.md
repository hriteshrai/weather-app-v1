# Weather App ☀️🌧️

Welcome! This small React + Vite app shows current weather for any city — type a city, press search, and get the current conditions.

## Features

- 🔎 Search current weather by city name
- ✨ Clean, responsive UI with glassmorphism (liquid glass) styling
- 🌡️ Temperature, 💧 humidity, and 🌬️ wind info with icons

## Tech

- React 19
- Vite
- Plain CSS (styles in `src/components/Weather.css` and `src/index.css`)

## App Preview
A visual snapshot of the app, highlighting the design, layout, and user experience.

<img src="./src/assets/app_preview1.png" style="padding-left: 18px;" width="auto"/>
<img src="./src/assets/app_preview2.png" style="padding-left: 18px;" width="auto"/>
<img src="./src/assets/app_preview3.png" style="padding-left: 18px;" width="auto"/>

## Key Learnings

- Using React with JavaScript for component-based UI development  
- Fetching and handling data from external APIs  
- Applying concepts to a real-world use case  


## Project Status

This project is currently at version 1 and serves as a baseline implementation. Development is ongoing, and future updates will focus on enhanced features, improved visuals, and a smoother user experience.

## Quick start

Prerequisites:

- Node.js 18+ and npm or pnpm

Install dependencies:

```bash
npm install
```

Run the dev server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview the production build:

```bash
npm run preview
```

## Environment

This project uses the OpenWeather API. Create a `.env` file in the project root with:

```
VITE_APP_ID=your_openweather_api_key_here
```

Tip: keep your key private and never commit `.env` to version control.

## How to use

- Open the app in your browser (usually `http://localhost:5173` when running `npm run dev`).
- Type a city name (e.g., "London") into the search box and press the search icon or Enter.
- See the current temperature, condition icon, and additional details below the card.

## Project structure (important files)

- `index.html` – HTML entry
- `src/main.jsx` – React entry
- `src/App.jsx` – App container
- `src/components/Weather.jsx` – Main weather component
- `src/components/Weather.css` – Component styles (glass effect)
- `src/index.css` – Global styles and background

## Styling notes

- The UI uses a glassmorphism effect via `backdrop-filter` and semi-transparent `rgba(...)` backgrounds. If you need higher contrast, tweak the opacity in `src/components/Weather.css` (the `.weather` rule).
- Background gradients and decorative orbs are in `src/index.css` — edit those colors or remove animations to customize the vibe.

## Troubleshooting

- ❗ Weather not loading: check the browser console for API errors and confirm `VITE_APP_ID` is correct.
- 🔍 `backdrop-filter` not visible: test in a modern browser (Chrome, Edge, Safari 15+, or Firefox with the flag enabled).

## Want to improve it?

- Add more details (forecast, sunrise/sunset) in `src/components/Weather.jsx`.
- Replace icons or add animations in `src/components/Weather.css`.

## License & Credits

This project is provided as-is for learning and experimentation. If you found this helpful, give it a ⭐ and share improvements!


