# Working rules for Claude in this repo

## Change discipline
- Change only what was asked. Do not touch anything else unless told to.
- Test every change before reporting it done: desktop (1366px), tablet (1024px) and phone (390px) widths, no horizontal overflow, no console errors.

## Brand and content
- Brand: Indushilp. Slogan appears only under the logo. The logo must always be clear and fully visible.
- English only. No Hindi or Devanagari anywhere.
- Use real Indushilp photos only. Do not use photos from the Indian Handicrafts PDF (still under copyright). Heritage timeline photos need credits.
- Keep HeartfulCraft product names unchanged.
- Bulk MOQ: 100 per design.
- Honest claims: GI tag only for Blue Pottery; epoxy products are not food-safe.

## Still to confirm (show as "Need to check", never invent)
- Sample cost rule
- Who pays for export packing
- Block Print MOQ (catalogue says 500 per design, site says 100)

## Placeholders to fill before go-live
WhatsApp number, public email, booking link, social URLs, GA4 / Meta Pixel / LinkedIn IDs, form/CRM webhook, business hours.

## Tech
- Now: static prototype in `apps/website` (single `index.html`, hash routing, images in `img/`).
- Next: rebuild as Next.js (App Router) + TypeScript + Tailwind; Supabase as shared database for website and Arc; Resend for email; Vercel hosting.
- Secrets go in `.env.local` and Vercel environment variables, never in git.
