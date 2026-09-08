# Deployment Checklist

## Before GitHub

- [ ] Extract the ZIP.
- [ ] Confirm `app/`, `components/`, `data/`, `package.json` are at the same root level.
- [ ] Update contact placeholders in `data/site.ts`.
- [ ] Run `npm install`.
- [ ] Run `npm run typecheck`.
- [ ] Run `npm run build`.

## GitHub

- [ ] Create an empty repository.
- [ ] Use a lowercase repository name such as `nouman-ellahi-portfolio`.
- [ ] Upload/push the contents of this folder, not an extra outer folder.
- [ ] Confirm the GitHub repository root directly shows `app/` and `package.json`.

## Vercel

- [ ] Import the GitHub repository.
- [ ] Framework Preset: Next.js.
- [ ] Root Directory: `./`.
- [ ] Build Command: default / `npm run build`.
- [ ] Output Directory: default.
- [ ] Environment Variables: none required for this version.
- [ ] Deploy.

## After Deploy

- [ ] Test Home, About, Services, Skills, Projects, Process and Contact anchors.
- [ ] Test mobile menu.
- [ ] Test contact links.
- [ ] Test contact form mailto behavior.
- [ ] Replace placeholder portfolio projects with real work.
- [ ] Add real testimonial content only when available.
