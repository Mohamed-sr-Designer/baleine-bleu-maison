# Baleine Bleu Maison — Commercial Tower Landing Page

A premium, single-page bilingual (Arabic default / RTL + English / LTR) landing page for **Baleine Bleu Maison (بالين بلو ميزون)**, a 24-floor commercial tower in Al Sahafa, Riyadh. Marketed exclusively by Nofodh Real Estate Investment.

This page is a **separate version built on the same structure, layout logic, and spacing system as the Jadeite Office Villas page**, reskinned with the Baleine Bleu Maison brand identity (navy / periwinkle / Salmani-gold palette, whale logo mark, nested-arch motif, Reem Kufi + IBM Plex Sans Arabic / Marcellus + Outfit typography). The original Jadeite project is untouched.

## Run locally

```bash
node server.js          # serves on http://localhost:8899
node server.js 9000     # custom port
```

Registered in the workspace `.claude/launch.json` as `baleine-bleu-maison` (port 8899).

## Structure

`index.html` is self-contained (CSS + JS inline). Section flow mirrors Jadeite:
hero → concept (position) → experience → offerings → composition → floor plans → amenities → features → location → stats → gallery → contact, with the same CSS `order` reflow (features after amenities).

Features: desktop-first, AR↔EN toggle, dark/light theme toggle (both persisted to `localStorage`), scroll reveals, count-up stats, a floor-plan selector, an auto-loop gallery, a register-interest modal, and an in-page lead form.

## Assets

All imagery and the logo were extracted/rasterised from the source brochure
`Balein Bleu Maison 01 1.pdf` (tower renders, marble lobby, meeting room, hospitality lounge, daytime tower, aerial, location map, CAD floor plans, and the whale wordmark in white + navy).

## Notes / TODO

- Forms are client-side success only. Wire `#leadForm` / `#modalForm` to a backend or Formspree (see the `TODO` in the inline `<script>`).
- Contact details are the real Nofodh figures: **920029555 · info@nofodh.sa · nofodh.sa**.
