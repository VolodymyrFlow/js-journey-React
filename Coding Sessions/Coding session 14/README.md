# Persistent Workout Tracker

A small workout-list interface using Preact's React compatibility layer. It demonstrates stateful components, completion toggles, deletion, and browser persistence.

## Tech Stack

JavaScript, JSX, Preact, Vite 8, and localStorage.

## Features

- Add a workout entry after entering non-empty text.
- Toggle completion and delete entries.
- Restore the list from localStorage after a page reload.

## Run Locally

Use Node.js 22.12+ and npm. From this directory:

```bash
npm install
npm run dev
```

Open the address printed by Vite.

## Build

```bash
npm run build
```

## Notes

The current add handler stores the fixed label `Gym` rather than the entered text. Data is stored only in the browser; no backend is included.
