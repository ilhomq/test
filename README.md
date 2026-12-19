# Imperial — 3D Real Estate Experience

A responsive luxury real-estate agency website built with React, Vite and Three.js.

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite.

## Production build
```bash
npm run build
npm run preview
```

## Deploy to Vercel
1. Create a GitHub repository and upload this project.
2. Import the repository in Vercel.
3. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
4. Deploy. No environment variables are required.

## Features
- Interactive Three.js building viewer (drag to orbit, scroll/pinch to zoom).
- Interactive interior walkthrough with room hotspots.
- Selectable floor-plan units.
- Apartment configurator with live estimated price.
- Stylized interactive 3D city map.
- Local demo AI property assistant (no API key); connect a server-side LLM endpoint for production-grade AI.
- Responsive navigation and property cards.

## Customization
Edit property data and copy in `src/main.jsx`. Replace demo imagery with licensed property photography. The current properties, prices, locations and availability are illustrative demo content, not live listings.
