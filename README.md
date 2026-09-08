# Nouman Ellahi Portfolio — Vercel Ready

A premium personal portfolio for **Nouman Ellahi**, built with the visual rhythm of a modern digital-services website while keeping Nouman's own content, services and brand identity.

## Locked Brand Palette

- `#ABD2FA` — Light Sky Blue
- `#7692FF` — Periwinkle / Interactive Blue
- `#1B2CC1` — Royal Blue
- `#091540` — Deep Navy

## Stack

- Next.js 16 (App Router)
- React 19
- TypeScript
- Plain production CSS (no Tailwind dependency)
- CSS + IntersectionObserver animations

## Important: ZIP / Repository Structure

When you upload this project to GitHub, the repository root must look like this:

```text
app/
components/
data/
public/
.gitignore
.nvmrc
next-env.d.ts
next.config.mjs
package.json
README.md
tsconfig.json
vercel.json
```

**Do not upload an extra outer folder around these files.**

If GitHub shows `some-folder/app/...` instead of `app/...` at the repository root, Vercel may report that it cannot find an `app` or `pages` directory.

## Edit Your Real Contact Details

Open:

```text
data/site.ts
```

Replace these placeholders before final launch:

- `your-email@example.com`
- `923000000000`
- LinkedIn URL
- GitHub URL
- Resume URL
- Placeholder project content

All main editable website data is centralized there.

## Local Development

Install Node.js 20 or newer, then run:

```bash
npm install
npm run dev
```

Open:

```text
http://localhost:3000
```

## Production Check

Before uploading/deploying, run:

```bash
npm run typecheck
npm run build
```

A successful build confirms the Next.js project structure and TypeScript compile correctly.

## GitHub Upload

Create an empty GitHub repository, then run inside this project folder:

```bash
git init
git add .
git commit -m "Launch Nouman Ellahi portfolio"
git branch -M main
git remote add origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

If your remote already exists:

```bash
git remote set-url origin YOUR_GITHUB_REPOSITORY_URL
git push -u origin main
```

## Vercel Deployment

1. Sign in to Vercel.
2. Click **Add New → Project**.
3. Import your GitHub repository.
4. Project name must be lowercase, for example:

```text
nouman-ellahi-portfolio
```

5. Framework Preset: **Next.js**.
6. Root Directory: `./`.
7. Build Command: keep default or `npm run build`.
8. Output Directory: leave default.
9. Environment Variables: none are required for this version.
10. Click **Deploy**.

The included `vercel.json` identifies the project as Next.js and uses the standard build command.

## If Vercel Says It Cannot Find `app` or `pages`

That is almost always a **Root Directory / repository nesting issue**.

Correct root:

```text
app/page.tsx
package.json
```

Incorrect nested root:

```text
nouman-ellahi-portfolio/app/page.tsx
nouman-ellahi-portfolio/package.json
```

If your GitHub repository is intentionally nested, set Vercel's **Root Directory** to that nested project folder. Otherwise upload the files directly to the repository root.

## Future Updates

After GitHub and Vercel are connected:

```bash
git add .
git commit -m "Update portfolio"
git push
```

Vercel will automatically create a new deployment from the pushed commit.

## SEO / Domain Note

The current metadata and sitemap use:

```text
https://nouman-ellahi-portfolio.vercel.app
```

If you later connect a custom domain, update that URL in:

- `app/layout.tsx`
- `app/robots.ts`
- `app/sitemap.ts`

## Author

**Nouman Ellahi**  
Web Developer · WordPress Specialist · Front-End Developer · SEO / Performance Focused
