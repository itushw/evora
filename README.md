# evora

**Luna** — a minimalist event ticketing platform with direct checkout, verified QR
passes, and secure payment gateway processing. The visual language follows the
Uber-inspired design spec in [DESIGN.md](DESIGN.md) (black-and-white duet, Uber
Move typography, signature pill shape on interactive elements).

## Stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4, React Router
- **Backend:** Express (`server.ts` + `server/apiApp.ts`), server-side Gemini API
- **Data:** Firebase (Firestore security rules in `firestore.rules`, with tests in
  `firestore.rules.test.ts`)
- **Extras:** QR pass generation (`qrcode`), Google Maps (`@vis.gl/react-google-maps`)

## Development

```bash
bun install        # or npm install
bun run dev        # tsx server.ts - Express + Vite dev server with HMR
bun run build      # production build to dist/
bun run lint       # type-check with tsc --noEmit
```

## Layout

- `src/` — React application (pages, components, context, lib)
- `server/`, `api/` — Express API (checkout, passes, payment gateway)
- `DESIGN.md` — design system specification (colors, typography, shapes)
- `firestore.rules` — Firestore security rules
- `vercel.json` — deployment configuration
