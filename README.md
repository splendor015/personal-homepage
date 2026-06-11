# Personal Homepage

React + Vite personal homepage.

## Local Setup

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Build

```bash
npm run build
```

The production files will be generated in `dist/`.

## Image Assets

The page uses optimized images from `optimized-images/` for faster loading.
The original large photo folder is not required to run the current site and is not included in the submission copy.

If new photos are added to a local `图片集/` source folder, regenerate optimized assets:

```bash
npm run optimize-images
```

## Vercel

Recommended settings:

- Framework Preset: `Vite`
- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`

Deployment options:

1. Push this folder to a GitHub repository, then import it from Vercel.
2. Or install Vercel CLI, log in, and run `vercel` from this folder.
