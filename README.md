# Giti Azizi Portfolio

A modern fashion portfolio website for **Giti Azizi** with a cinematic visual style, dynamic content management, and a password-protected admin panel.

## Live Demo

- Production: [https://giti-final.vercel.app](https://giti-final.vercel.app)

## Project Highlights

- Editorial-style landing experience with motion and custom typography
- Dynamic **Collections** and **Research** content
- Admin dashboard for creating, editing, publishing, and deleting entries
- Seed endpoint for restoring base portfolio content
- Responsive layout for desktop and mobile

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **UI:** React 18 + Tailwind CSS
- **Database:** MongoDB Atlas + Mongoose
- **Authentication:** NextAuth (Credentials)
- **Deployment:** Vercel

## Screenshots

### Home

![Home](./public/screenshots/home.jpg)

### Collections

![Collections](./public/screenshots/collections.jpg)

### Research

![Research](./public/screenshots/research.jpg)

### CV

![CV](./public/screenshots/cv.jpg)

### Contact

![Contact](./public/screenshots/contact.jpg)

## Main Routes

- `/` — Home
- `/collections` — All collections
- `/collections/[slug]` — Collection detail
- `/research` — All research entries
- `/research/[slug]` — Research detail
- `/cv` — CV page
- `/contact` — Contact page
- `/admin-auth` — Admin login
- `/admin` — Admin dashboard

## Admin Features

- Manage Collections:
  - title, slug, season/year, description/story
  - images, materials, palette, featured/published flags
- Manage Research:
  - title, slug, related collection, description/content, images, published flag
- Settings:
  - one-click database seed

## Local Development

```bash
npm install
npm run dev
```


## Demonstrate the collection workflow

Use a development instance with a working database and an admin account. Choose a unique sample slug such as `portfolio-demo-collection` and images you have permission to publish.

1. Open `/admin/collections`, choose **New Collection**, and fill in the title, slug, season/year, story and image fields. New entries start with **Published** selected, so clear that checkbox before saving a draft.
2. Save the draft and reopen it in the editor to verify the stored content.
3. Select **Published**, save, and visit `/collections`. Open the sample collection and compare its title, story and images with the editor.
4. Capture the editor and public detail page side by side for a portfolio walkthrough. Use sample content and crop out account information.

### Code to explore

- [Collection editor](app/admin/collections/page.tsx) handles draft fields and the publishing checkbox.
- [Public content loader](lib/public-content.ts) filters published content and supplies bundled fallback content when the database is unavailable or the list is empty.
- [Collection detail](app/collections/%5Bslug%5D/page.tsx) presents the cover, story, palette and image gallery.

Use a unique sample slug when checking the workflow because bundled collections can still appear through the fallback loader. This guide was checked against source code; a live admin publishing run is still to be verified.
