# Muhammad Salman — Developer Portfolio

Personal portfolio website built with React, Tailwind CSS, React Router, Lucide Icons, and Vite.

## Project Structure

- `src/data/portfolioData.ts` — Central data file for profile info, skills, projects, education, experience, and contact links.
- `src/components/` — Reusable UI components (`Navbar`, `Footer`, `ProjectCard`, `ContactSection`, etc.).
- `src/pages/` — Page views (`HomePage`, `ProjectDetailPage`, `NotFoundPage`).
- `src/layouts/` — Shared page layout wrapper (`MainLayout`).
- `api/contact.ts` — Server-side contact form handler (works as a Vercel Serverless Function at `/api/contact` and inside `server.ts`).

## Updating Personal Details & Links

Edit `src/data/portfolioData.ts` to:
- Replace placeholder email, LinkedIn URL, and WhatsApp number.
- Add GitHub repository links to any project by setting `githubUrl`.
- Update your profile picture path (`profile.imageUrl`).

## Contact Form Email Configuration (Vercel & Local)

The contact form sends `POST /api/contact` requests to the server so email credentials stay private. You can configure **either** Resend (recommended on Vercel) or any SMTP provider.

### Option 1: Resend (Recommended for Vercel)

1. Create a free account at [Resend](https://resend.com/) and generate an API key.
2. In your Vercel project dashboard, go to **Settings → Environment Variables** and add:
   - `RESEND_API_KEY`: Your Resend API key
   - `CONTACT_RECIPIENT_EMAIL`: The email address where you want to receive portfolio messages
   - `SMTP_FROM`: Verified sender address (or `onboarding@resend.dev` for initial testing)

### Option 2: SMTP (Gmail App Password, Brevo, Zoho, etc.)

Add these environment variables in `.env` locally or in **Vercel → Settings → Environment Variables**:
- `CONTACT_RECIPIENT_EMAIL`: Your inbox email address
- `SMTP_HOST`: e.g. `smtp.gmail.com`
- `SMTP_PORT`: `587` (TLS) or `465` (SSL)
- `SMTP_USER`: Your SMTP username / email
- `SMTP_PASS`: Your SMTP password or Gmail App Password
- `SMTP_FROM`: Sender email address

Never prefix any of these variables with `VITE_`, as they must remain server-side only.
