<div align="center">
  <img src="./public/logo.png" alt="AinzLink" width="112" />

  # AinzLink

  **Short links with transparent destinations and useful analytics.**

  AinzLink is a link-management platform for creating compact addresses, defining smart destinations, sharing custom QR codes, and understanding traffic without retaining visitor IP addresses.

  [Live application](https://ainzlink.com/) · [Backend repository](https://github.com/Brianlucca/ainzlink-backend) · [Portfolio](https://brianlucca.vercel.app/)
</div>

## The experience

AinzLink is designed around a simple idea: a short link should be convenient without hiding where it leads. Visitors see the destination before continuing, while creators get flexible routing, clear management controls, and practical analytics in a responsive interface.

Links can be created without an account and managed through their private administration access. Signing in with Google adds a cross-device dashboard where owned links, QR codes, status, and combined performance remain available in one place.

## What AinzLink offers today

- **Short and custom links** — Generate a compact random address or choose a memorable alias.
- **Transparent navigation** — Show the final domain before redirection, giving visitors time to continue, cancel, or report a suspicious destination.
- **Access controls** — Protect a link with a password, pause it, schedule when it becomes active, or define an expiration date.
- **Smart routing** — Split traffic between destinations and direct mobile visitors to dedicated iOS or Android experiences.
- **Private management** — Update destinations and rules, review performance, change QR styling, or remove a link from its management page.
- **Optional account ownership** — Use Google sign-in to save links to a personal dashboard and manage them across devices.
- **Privacy-conscious analytics** — Explore daily clicks, browsers, device categories, mobile platforms, countries, and Brazilian regions without exposing or retaining visitor IP addresses in the dashboard model.
- **Live statistics** — Keep click totals current on the management page through real-time updates.
- **Custom QR codes** — Choose foreground and background colors, use visual presets, verify contrast, download a branded PNG, or share it directly from supported devices.
- **Dashboard overview** — Search and filter owned links, compare top performers, inspect geographic reach, and follow moderation state.
- **Responsive interface** — Create, visit, and manage links comfortably across desktop and mobile screens.

## Transparent by design

The redirect experience is part of the product rather than an invisible technical step. AinzLink presents the destination domain before navigation and handles password requirements, inactive links, scheduled availability, and user reports with dedicated interface states.

This approach keeps short links useful while giving visitors more context and control over where they are going.

## Analytics without raw IP retention

AinzLink turns access events into broad, aggregated insights. Creators can understand when links are opened and which device, browser, platform, country, or region categories are most common, while raw IP addresses are excluded from the retained analytics data.

Charts and maps make these summaries readable at both individual-link and dashboard level.

## Architecture

AinzLink combines a Vite-powered React frontend with an external REST API. The frontend owns navigation, authentication state, forms, redirect states, dashboards, charts, maps, QR rendering, and real-time interface updates.

HTTP access is centralized in a shared API client, while domain services provide a consistent contract for link creation, ownership, analytics, reporting, and management. Firebase Authentication supplies optional Google sign-in, and Socket.IO keeps authorized statistics synchronized with the backend.

## Product structure

```text
src/
├── api/             Shared HTTP client and public error handling
├── components/      Link forms, charts, maps, QR codes, and shared UI
├── config/          Client-side service configuration
├── constants/       Reusable geographic and product data
├── contexts/        Authentication state and session behavior
├── pages/           Home, redirect, dashboard, and link management
├── services/        REST and real-time backend contracts
├── utils/           Date and interface helpers
├── App.jsx          Product routes
└── main.jsx         React application bootstrap
```

## Technology

- React 19 and React Router
- Vite
- Tailwind CSS
- Axios
- Firebase Authentication with Google sign-in
- Socket.IO Client
- qrcode.react and the Canvas API
- SVG maps for world and Brazilian regional analytics
- React Icons
- Vercel deployment

## Project status

AinzLink is under active development. Link creation, transparent redirects, password protection, scheduling, smart destinations, account ownership, dashboards, analytics, QR customization, reporting, and real-time statistics are available today.

## Current direction

AinzLink is evolving as a more trustworthy layer for sharing destinations: shorter addresses are the foundation, while transparent redirects, flexible routing, creator insight, and respectful analytics define the experience.

<div align="center">
  Built by <a href="https://brianlucca.vercel.app/">Brian Lucca</a>
</div>
