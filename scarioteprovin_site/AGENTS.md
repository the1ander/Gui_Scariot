# AGENTS.md

## Landing Contract

This project is a static landing page and must follow the sites vault guide:

```txt
~/dev/apl/sites/vault/01-Padroes/Padrao-Frontend-Premium.md
~/dev/apl/sites/vault/01-Padroes/Checklist-QA-Landing.md
```

Before editing:

- Read `README.md`.
- Check the vault project note in `sites/vault/03-Projetos/scarioteprovin_site.md`.
- Follow `Padrao Frontend Premium`.
- Use `Checklist QA Landing` before calling work complete.

## Client-specific rules

- **Never invent:** phone, address, email, bios, testimonials, awards, years of experience,
  case results. This client's real contact data is `assets/informacoes-contato.json` — treat
  it as the single source of truth and do not change it without explicit client confirmation.
- The 4 practice-area niches (`trabalhador`, `frigorifico`, `acidente-trabalho`, `caminhoneiro`)
  are the client's confirmed focus — prioritize them over the generic 8-icon kit in
  `assets/icones-areas-atuacao/` (that kit exists as a fallback only, not the primary CTA path).
- Lawyer bios are pending client confirmation — marked with an HTML comment
  (`<!-- Bio pendente de confirmação do cliente -->`) above each lawyer card in `index.html`,
  which currently show a WhatsApp CTA instead of a bio paragraph. Do not add invented
  biographical text; only replace with text confirmed by the client.
- `WHATSAPP_NUMBER` in `script.js` is `5546999770731` — do not change without client confirmation.
- Raw brand assets live in `Scariot & Provin Advogados/` (spaces/accents, client-delivered) —
  never reference that folder directly from the site; only the kebab-case copies under `assets/`
  are meant for production use.

## Quality Rules

- Hero must clearly show what is offered, for whom, and the next action.
- Use real images/assets when available.
- Do not cover faces, products, screens, or important visual information.
- Avoid cards inside cards.
- Avoid generic gradient-only hero sections.
- Keep one dominant primary CTA (WhatsApp).
- WhatsApp number and message must be easy to change (see `WHATSAPP_NUMBER` in `script.js`).
- SEO basics must be present from the start.

## Verification

- Validate HTML/CSS/JS through local preview (`npx serve .`).
- Check desktop and mobile layout.
- Check horizontal scroll is zero.
- Check console has no errors.
- Check all CTAs and WhatsApp links.
- Check `robots.txt` and `sitemap.xml` before deploy (domain still placeholder).
