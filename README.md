# DELIVERIQ – Intelligent Delivery Operations

DELIVERIQ is a browser-based smart delivery management demonstration. It brings delivery operations into one dashboard, helping users view orders, delivery executives, routes, fleet activity and operational analytics.

## Features

- **Operations dashboard:** Overview of delivery activity and order status.
- **Live-style fleet tracking:** Interactive Chennai map with delivery-related markers.
- **Order management:** View and manage demo delivery orders.
- **Route optimization demo:** Explore optimized delivery routes and route visualizations.
- **Delivery executive management:** View the delivery team and assignments.
- **Traffic intelligence:** View illustrative traffic conditions and incident information.
- **Analytics and reports:** Review order trends and area-wise summaries.
- **Customer tracking demo:** Look up a demonstration delivery.
- **CSV export:** Download report data where available in the interface.

## Run locally

No Python installation, backend server or build step is required.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser such as Google Chrome or Microsoft Edge.
3. Allow an internet connection for the map tiles, map library and web fonts to load.

## Publish with GitHub Pages

1. Upload `index.html` and `README.md` to the root of a GitHub repository.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then save.
5. After GitHub Pages finishes publishing, open the website URL shown in the Pages settings.

## Technology

- HTML5
- CSS3
- JavaScript
- [Leaflet](https://leafletjs.com/) for interactive maps
- Esri World Street Map tiles for the basemap
- Browser `localStorage` for local demo data

## Data and limitations

This repository contains a **front-end demonstration**, not a production delivery platform.

- Demo orders, fleet activity, traffic conditions and tracking behavior are illustrative/simulated.
- Data saved in browser storage is local to that browser and device. It is not synchronized between visitors or devices.
- The application does not connect to real delivery executives, GPS devices, restaurant systems or live traffic feeds.
- Route optimization is a demonstration and should not be used as operational navigation or dispatch guidance.
- An internet connection is needed for externally hosted map tiles and libraries. Map availability and usage are subject to the providers' terms and service limits.

## Map attribution

The map uses Esri World Street Map tiles. Attribution is displayed in the map interface; please retain it and comply with Esri's applicable usage terms. The displayed attribution also credits the relevant map data contributors, including OpenStreetMap contributors.

## Project purpose

DELIVERIQ was created as an academic project demonstration to illustrate how a smart delivery operations interface could support order visibility, executive assignment, route planning and reporting.

---

**DELIVERIQ – Smarter routes. Better delivery operations.**
