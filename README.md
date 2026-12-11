# CineFalls

A responsive movie discovery and ticket-booking interface built around a cinematic React experience.

## Stack

- React 18
- React Router
- Tailwind CSS
- Google OAuth client integration

## Infrastructure

- Current public deployment: [https://cinefalls.pages.dev/](https://cinefalls.pages.dev/)
- Static frontend build served through Cloudflare Pages
- A historical Netlify build configuration remains in `netlify.toml`
- OAuth client identifiers and provider secrets must be configured in the hosting platform

## Local development

```bash
npm install
npm start
```

Use `npm run build` to create the production bundle.