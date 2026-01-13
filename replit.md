# tapsim.gg - Pet Values & Trade Calculator

## Overview

tapsim.gg is a web application for the Roblox game "Tap Simulator" that provides pet value tracking and a trade calculator. The application helps players determine accurate values for in-game pets and facilitates fair trading decisions.

The current repository contains a static frontend build with compiled JavaScript and CSS assets. This appears to be a React-based single-page application that was built and deployed, with the source files compiled into the assets directory.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

- **Framework**: React (compiled SPA with root div mounting point)
- **Styling**: Tailwind CSS (evidenced by CSS custom properties and utility class patterns)
- **Typography**: Custom fonts via Google Fonts (Sora and Outfit font families)
- **Build Output**: Pre-compiled static assets in `/assets/` directory

### Application Features

1. **Pet Values Database** - Tracks and displays values for all pets in Tap Simulator
2. **Trade Calculator** - Helps users evaluate trade fairness
3. **Price Tracking** - Monitors pet value changes over time

### Design Decisions

- **Dark Mode Default**: Application launches with dark theme (`class="dark"` on HTML element)
- **Mobile-First PWA Support**: Configured for mobile web app capability with proper viewport and status bar styling
- **SEO Optimized**: Includes Open Graph meta tags for social sharing

## External Dependencies

### Analytics & Tracking

- **Google Analytics 4**: Configured with tracking ID `G-TY7C86K458` for user analytics

### External Services

- **Google Fonts**: Loads Sora (400-800 weights) and Outfit (600-900 weights) font families
- **CDN/Hosting**: Static assets served from `/assets/` path

### Infrastructure Notes

- No visible backend or database in current repository structure
- Application appears to be a static frontend that may connect to external APIs for pet data
- If rebuilding, will need to set up React build tooling (likely Vite based on module structure)