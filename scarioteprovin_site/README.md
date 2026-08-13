# Scariot & Provin Advogados

Landing page estática — Direito Trabalhista (São Jorge D'Oeste - PR). Ver `AGENTS.md` para
regras específicas deste cliente e `docs/PROJECT.md` para o briefing completo.

## Quick start

```
npx serve .
```

## Arquivos de deploy

Subir só isto para a hospedagem (Hostinger / public_html ou similar):

```txt
index.html
styles.css
script.js
assets/
robots.txt
sitemap.xml
```

**Nunca publicar:** `Scariot & Provin Advogados/` (pasta bruta de identidade visual entregue
pelo cliente — arquivos-fonte .ai/.pdf, não otimizados para web), `docs/`, `config/`,
`deploy/`, `README.md`, `AGENTS.md`, `.git/`.

## Pendências antes de publicar

- [ ] Confirmar domínio real e atualizar `canonical`/`og:url` em `index.html`, `robots.txt` e
      `sitemap.xml` (hoje usam `https://example.com/` como placeholder).
- [ ] Receber do cliente: bios de Dr. Pedro Provin e Dra. Fernanda Scariot, diferenciais do
      escritório, depoimentos/cases, fotos do escritório físico (fachada, sala de reunião).
- [ ] Confirmar horário de atendimento (não informado no briefing atual).
- [ ] Rodar o [[01-Padroes/Checklist-QA-Landing]] completo antes do deploy.

## Stack

HTML + CSS + JS puro, sem build. Cores/fontes centralizadas em `assets/tokens/tokens.css`.
