# Sweet Shop — Admin Panel

Lightweight Next.js (App Router) admin UI for managing sweets.

## Quick links
- Project manifest: [components.json](components.json)  
- Project config: [package.json](package.json), [pnpm-lock.yaml](pnpm-lock.yaml)  
- Next.js config: [next.config.mjs](next.config.mjs)  
- TypeScript config: [tsconfig.json](tsconfig.json)  
- Middleware: [middleware.ts](middleware.ts)  
- App entry: [app/layout.tsx](app/layout.tsx), [app/page.tsx](app/page.tsx)  
- Global styles: [app/globals.css](app/globals.css)  
- Components folder: [components/](components/)  
- Library code: [lib/](lib/)  
- Hooks: [hooks/](hooks/)  
- Public assets: [public/](public/)  
- Built output: [.next/](.next/)  
- Styles helper dir: [styles/](styles/)

## Requirements
- Node.js 18+ (or your project's target)
- pnpm (project includes `pnpm-lock.yaml`)

## Setup
Install dependencies:
```sh
pnpm install
```

## Development
Run the dev server:
```sh
pnpm dev
```
Open http://localhost:3000 (default Next.js dev port).

## Build & Production
Build the app:
```sh
pnpm build
```
Start production server:
```sh
pnpm start
```

## Notes
- UI system is configured via [components.json](components.json) (shadcn/tailwind settings).
- App uses the Next.js App Router; see [app/layout.tsx](app/layout.tsx) and [app/page.tsx](app/page.tsx).
- Tailwind / global CSS placed in [app/globals.css](app/globals.css).

## Project structure (high level)
- app/ — Next.js app routes & pages ([app/layout.tsx](app/layout.tsx), [app/page.tsx](app/page.tsx))  
- components/ — UI components  
- lib/ — utilities and helpers  
- hooks/ — custom React hooks  
- public/ — static assets  
- styles/ — additional styles

## Contributing
- Create a branch per feature/fix.
- Open PR with description and testing instructions.

## License
Add your project license here (e.g., MIT).
