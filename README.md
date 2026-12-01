# Spendometer (PWA)

Static, offline-capable spending tracker. Data lives in the browser's localStorage (seeded from `seed.js` on first run).

## Deploy on GitLab Pages
1. Create a project and push these files to the default branch.
2. The included `.gitlab-ci.yml` publishes the app. Find the URL under Deploy > Pages.
3. Open the URL on your phone, then Share > Add to Home Screen (iOS Safari) or menu > Install app (Android Chrome).

## Notes
- Data is per browser/device. Use Export/Import in the app to back up or move it.
- After changing any file, bump `V` in `sw.js` so installed copies update.
- Clearing site data erases your entries, so export first.
