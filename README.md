# PlantIDCare

PlantIDCare is a mobile first Design Component prototype for plant identification and care planning. It simulates an AI scan flow, then shows a plant result, care instructions, watering schedule, garden list, reminders, settings, and empty or error states.

The prototype is designed as a handoff for a future React and PWA implementation. It does not run a real vision model.

## Important AI Note

The current app is an interactive prototype. The camera, AI identification, confidence score, notifications, offline mode, and plant database matching are simulated. The included plant names, care notes, and schedules are sample data for product review and should not replace expert plant care advice.

## What Is Included

| File | Purpose |
| --- | --- |
| `PlantIDCare App.dc.html` | Runnable single file prototype with the main app flow and local state. |
| `PlantIDCare Directions.dc.html` | Design exploration board with two visual directions. |
| `assets/plants/` | Prototype plant images used by the app and direction board. |
| `support.js` | Design Component runtime required by the HTML files. |
| `screenshots/` | Clean rendered screenshots for README preview and handoff review. |

## Main Prototype Flow

1. Start with onboarding.
2. Open My Garden and review due plants.
3. Open the camera screen.
4. Run the simulated identifying animation.
5. Review the result, confidence, and care guidance.
6. Add the plant to My Garden.
7. Water, edit, favorite, or delete plants.
8. Open settings, switch language, toggle reminder and offline demo states, or reset sample data.

## Product Features

- Eleven screen flow covering onboarding, auth, garden, camera, identifying, result, detail, add or edit, settings, empty state, and error state.
- Thai and English copy with language saved in `localStorage` as `plantidcare_lang`.
- Garden data saved in `localStorage` as `plantidcare_v1`.
- Direction B, Soft Care, is the chosen app direction.
- Direction board compares Botanical Reference and Soft Care layouts.
- Prototype images include monstera, snake plant, spider plant, haworthia, peace lily, and potting soil examples.

## Screenshots

| App Home | Design Overview |
| --- | --- |
| ![PlantIDCare app home](screenshots/plant-id-care-app-home.png) | ![PlantIDCare design overview](screenshots/plant-id-care-design-overview.png) |

| Direction Board TH | Direction Board EN |
| --- | --- |
| ![PlantIDCare Thai direction board](screenshots/plant-id-care-directions-th.png) | ![PlantIDCare English direction board](screenshots/plant-id-care-directions-en.png) |

## Running Locally

Open `PlantIDCare App.dc.html` or `PlantIDCare Directions.dc.html` directly in a modern browser. No install or build step is required.

## Data And Prototype Limits

- AI identification and plant database matching are simulated.
- The camera view is a prototype screen using bundled sample imagery.
- Notifications and offline mode are UI states, not real PWA services.
- The planned service worker, push notifications, responsive desktop companion, vision model integration, and production plant database are not included yet.
- Bundled plant photos are prototype assets. Reconfirm media licensing before using them in a production product.

## Handoff Notes

For production, connect a real vision model, plant database, image upload flow, privacy controls, service worker, notification permission handling, accessibility review, and care guidance validation.
