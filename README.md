# React Interface Examples

A collection of small component-based interface examples: a product cart and two workout-tracker implementations. The examples focus on state, props, list rendering, event handling, and browser persistence.

## Tech Stack

JavaScript, JSX, React 19, Vite 8, and CSS. The persistent workout example uses Preact with its React compatibility layer.

## Examples

| Location | Functionality | Status |
| --- | --- | --- |
| `react-app/` | Fixed product menu and an in-memory cart | Standalone React example |
| `Coding Sessions/Coding session 14/` | Workout completion, deletion, and localStorage persistence | Adding a non-empty input currently creates a fixed `Gym` entry |
| `Coding Sessions/Coding session 16/coding/` | Workout-list prototype | Incomplete: component import/export and click-handler errors |

The existing directory names are retained; each example has its own package.json.

## Run Locally

Use Node.js 22.12+ and npm. Start with the product-cart example:

```bash
cd react-app
npm install
npm run dev
```

Open the address printed by Vite.

For the persistent workout example, open a separate terminal at the repository root:

```bash
cd "Coding Sessions/Coding session 14"
npm install
npm run dev
```

## Checks

From `react-app/`:

```bash
npm run lint
npm run build
```

The persistent workout example provides `npm run build` but no lint script.

## Notes

These are frontend practice examples, not one integrated application. There is no backend, checkout, or account system. The incomplete workout prototype is documented as-is rather than presented as a working application.
