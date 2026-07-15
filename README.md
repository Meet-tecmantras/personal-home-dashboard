# Personal Home Dashboard

A Vue 3 single-page dashboard that keeps your clock, weather, todo list, and motivational quote all together.

## Features
- Live clock that refreshes every second with the local date and time.
- Current weather pulled from the Open-Meteo API for San Francisco, CA (latitude 37.7749, longitude -122.4194).
- Todo list with add/complete/remove controls stored in local state.
- Motivational quote refreshed on demand from the Quotable API.

## Getting started
```bash
cd frontend
npm install
npm run dev
```

## Customization
Edit `src/App.vue` to swap the default weather location or replace the APIs powering each widget.
