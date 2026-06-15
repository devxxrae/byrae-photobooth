# by.rae photobooth

A Korean-style photobooth web app built with Next.js 15.

## Setup

```bash
npm install
npm run dev
```

Open http://localhost:3000

## Screens

1. **Home** — tap anywhere to start. Tap brand name 5x to open admin.
2. **Frame Selection** — choose 1/2/3/4 shots.
3. **Camera** — live preview, 3-second countdown per shot, mirror toggle.
4. **Preview** — see generated photo strip, download or print.
5. **Thank You** — shows QR code for download.

## Admin Panel

Tap the brand name (by.rae) **5 times quickly** on the Home screen.

You can change:
- Brand name, event name, footer text
- All screen background colors
- QR code image and text
- Photo strip date/time visibility
- Home screen text

All settings save automatically to localStorage.

## Build for production (tablet kiosk)

```bash
npm run build
npm start
```

Then open Chrome in fullscreen (`F11`) pointed at `http://localhost:3000`.

## PWA Install (optional)

In Chrome, click the install icon in the address bar to install as a standalone app.
Once installed, it works offline and opens fullscreen.

## Adding ESC/POS Bluetooth printing later

In `lib/stripGenerator.ts`, the `generateStrip()` function returns a raw `HTMLCanvasElement`.
Read its pixel data with `canvas.getContext('2d').getImageData()` and encode as ESC/POS raster commands.
No changes needed to the rest of the app.

## Folder structure

```
app/
  page.tsx          — Home
  frame/page.tsx    — Frame selection
  camera/page.tsx   — Camera + countdown
  preview/page.tsx  — Strip preview
  thankyou/page.tsx — Thank you + QR
  admin/page.tsx    — Admin panel

components/
  BrandName.tsx     — Brand with admin tap trigger
  FramePreview.tsx  — Frame layout thumbnails
  PillButton.tsx    — Rounded pill button

lib/
  useCamera.ts      — Camera hook
  stripGenerator.ts — Canvas photo strip generator
  settings.ts       — localStorage persistence
  SettingsContext.tsx — React context for settings

types/index.ts      — Shared TypeScript types
```
