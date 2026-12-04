# Sololines

Long-form essays and the conversations they start.

A single-page website (`index.html`) with a blog, a discussion space and a writer's desk. It has no build step, no backend and no dependencies, so any static host can serve it as it is.

## Run locally

Open `index.html` in a browser.

## Deploy on Vercel

1. Push this repository to GitHub.
2. On vercel.com, choose **Add New → Project** and import the repository.
3. Keep the defaults (Framework Preset: **Other**, no build command, output directory = root) and click **Deploy**.

Every push to `main` then redeploys automatically.

## Note on data

This edition keeps essays, threads and sign-ins in each visitor's browser (localStorage). To let readers see each other's replies across devices, connect a shared database such as Supabase or Firebase.
