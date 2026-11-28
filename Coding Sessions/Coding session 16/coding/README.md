# Workout List Prototype

An incomplete React prototype for entering workouts and rendering a list through separate form and list components. It is retained as a small component-state example, not a finished application.

## Tech Stack

React 19, JavaScript, JSX, and Vite 8.

## Implemented Structure

- App-level array state passed to child components.
- A controlled text input with empty-input validation.
- Logic for appending workout text and mapping list entries.

## Local Setup

Use Node.js 22.12+ and npm. From this directory:

```bash
npm install
npm run dev
```

The development server does not make the prototype functional: the source issues below must be resolved for the interface to work.

## Current Limitations

- App imports `WorkoutList.jsx`, but the tracked file is named `Workout.List.jsx`.
- The list file exports `WorkoutsList`, which is not the declared component name.
- The Add button uses `on Click` rather than `onClick`, so the intended click handler is not attached.
- There is no persistence or backend.

## Available Checks

```bash
npm run lint
npm run build
```

These commands are provided by package.json; the source issues above mean they should not be assumed to pass.
