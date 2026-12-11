# Chérie ♡ — AI Fashion Assistant

**Recreate a look you love without losing sight of your budget.** Chérie is a generative AI course project that helps you identify pieces in an outfit photo, find similar items, and decide what to buy, thrift, make, or wear from your own closet.

Built for **UConn OPIM 5515: Generative AI** by Marina Rezhda, Katy Sparmer, Sabereen Faruque Safa, and Vitosavero Wibisono.

## What you can do

| Feature | How it helps |
| --- | --- |
| **Find the Look** | Upload an inspiration photo, identify garments and their visual details, then refine the search by budget and style. |
| **Budget Planner** | Compare shopping, thrifting, DIY, and closet options, and see an estimated outfit total. |
| **DIY Atelier** | Get suggestions for styling, altering, or sewing a piece based on your skills, tools, budget, and time. |
| **Watch & Learn** | Find tutorial videos, with live YouTube search when configured. |
| **AI Stylist, Closet & My Looks** | Ask for styling advice and save wardrobe items and outfits in your browser. |
| **Chrome extension** | On demand, capture product details or an image from a retailer page, save the find, and try sending it to Chérie. |

## How it works

The React/TypeScript site sends requests to an Express server. The server prompts Gemini to turn photos into structured garment details and use those details when suggesting alternatives. Optional integrations include YouTube Data API v3 for tutorials and SerpApi for shopping results. The frontend includes sample items and tutorials so users can explore the prototype without all integrations.

| API | Purpose |
| --- | --- |
| `GET /api/status` | See which integrations are configured. |
| `POST /api/vision/analyze-outfit`, `/api/vision/analyze-closet` | Analyze an outfit or a wardrobe item. |
| `POST /api/shopping/live-search` | Request shopping matches. |
| `POST /api/diy/generate`, `/api/chat/stylist` | Request DIY instructions or styling advice. |
| `GET /api/tutorials/search` | Search for tutorials. |
| `POST /api/pinterest/resolve` | Try extracting an image from a supported public link. |
| `POST /api/extension/analyze` | Request garment analysis from an extension client. |

## Run locally

[**Download the complete app and Chrome extension**](cherie-source.zip). Extract the ZIP and open the extracted folder in your terminal. Use **Node.js 24** and npm, then run:

```bash
npm ci
cp .env.example .env
npm run dev
```

On Windows PowerShell, use `Copy-Item .env.example .env` in place of `cp`. The default local address is **http://127.0.0.1:3000**. Add your own keys to `.env` for live services:

- `GEMINI_API_KEY` enables Gemini calls from the server. If the original build's model IDs are unavailable to your account, set `GEMINI_MODEL` and `GEMINI_FALLBACK_MODEL` to models you can use.
- `YOUTUBE_API_KEY` and `SERPAPI_API_KEY` are optional. Keep all keys server-side.

Use `npm run lint` to check types and `npm run build` to compile the frontend. To use the built frontend with Express, run `NODE_ENV=production npm start` (PowerShell: `$env:NODE_ENV = "production"; npm start`).

## Load the Chrome extension

1. Open `chrome://extensions` and enable **Developer mode**.
2. Select **Load unpacked** and choose the extracted project’s `chrome-extension/` folder, which contains `manifest.json`. The project also includes a separate packaged copy at `public/Cherie-Extension.zip`.
3. Open a retailer's product page and use **Analyze this item** in the extension side panel. Capture and **My Finds** work separately from the app. For the experimental handoff, set the extension's **Your Chérie app link** to your own HTTPS link. This version targets the AI Studio preview. If automatic upload fails, open or save the image and upload it in the app.

## Prototype scope

- Suggested prices are estimates. Sample items are not live stock, and shopping results can change. Chérie does not handle checkout.
- Saved looks and closet items are stored in the web browser; extension finds use Chrome's local extension storage. Photos sent for AI analysis are processed by Gemini.
- The extension requests broad site access for on-demand product detection and image retrieval. Retailer and AI Studio restrictions can block the handoff.
- Run this classroom prototype locally. Before exposing a hosted instance, add access controls, rate limits, and safeguards around fetching external URLs.

## Repository layout

- `src/` — React interface, styling logic, and sample catalog
- `server.ts` — Express API and external integrations
- `chrome-extension/` — Manifest V3 extension and source
- `public/` — Static assets and the downloadable extension
