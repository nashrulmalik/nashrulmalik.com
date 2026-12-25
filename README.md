# nashrulmalik.com

Source of my portfolio site, live at [nashrulmalik.com](https://nashrulmalik.com).

## Highlights

- **English and Arabic:** a language toggle that also switches the layout to right-to-left
- **Light and dark themes**
- **Fingerprint field:** an interactive Canvas 2D experiment that reacts to the pointer and sends a scan pulse on click
- **Motion with restraint:** entrance and scroll animations that are skipped for visitors who prefer reduced motion

## Stack

[Astro](https://astro.build), [Tailwind CSS](https://tailwindcss.com) and [Motion](https://motion.dev)

## Development

Requires Node.js 22.23.4 or newer and pnpm.

```sh
pnpm install
pnpm dev      # start the dev server
pnpm build    # build to dist/
pnpm preview  # preview the build
```

## Deployment

Every push to `main` builds the site and syncs `dist/` to Hostinger over SSH (see `.github/workflows/deploy.yml`). The workflow needs these repository secrets: `SSH_HOST`, `SSH_PORT`, `SSH_USER` and `SSH_PRIVATE_KEY`.
