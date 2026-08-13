---
tipo: projeto
area: sites_estaticos
status: em-revisao
tags:
  - landing
  - sites_estaticos
  - advocacia
relacionado:
  - "[[INICIO]]"
  - "[[01-Padroes/Checklist-QA-Landing|Checklist QA Landing]]"
---

# Scariot & Provin Advogados

Projeto: `scarioteprovin_site`

Criado em: `2026-07-14`

## Briefing

- Marca: Scariot & Provin Advogados
- Oferta: Direito Trabalhista — trabalhador, frigorífico, acidente de trabalho, caminhoneiro
- Público: trabalhadores de todo o Brasil, com foco nos 4 nichos acima (atendimento não é
  restrito à região do escritório — confirmado pelo cliente em 2026-07-23)
- Objetivo principal: gerar contato via WhatsApp para avaliação de caso
- CTA principal: "Falar no WhatsApp agora" (WhatsApp, mensagem pré-preenchida)
- CTA secundário: "Ver áreas de atuação" (âncora para a seção de nichos)
- Localidade: São Jorge D'Oeste - PR (Avenida Prefeito Adelarte Umiltro Debortoli, 641, sala 02,
  Centro, CEP 85.575-000)
- Hospedagem: a definir (domínio ainda não confirmado — `index.html`/`robots.txt`/`sitemap.xml`
  usam `https://example.com/` como placeholder)
- Assets disponíveis: identidade visual completa (logo, fontes Cinzel/Optima Nova, paleta),
  favicon completo, 10 fotos profissionais (5 de Dr. Pedro, 5 de Dra. Fernanda), 8 ícones
  genéricos de área + 4 ícones de nicho específicos, `informacoes-contato.json`, `schema-ld.json`
- Provas de confiança: nenhum depoimento/case recebido ainda
- Restrições: nunca inventar bios, diferenciais numéricos, depoimentos, horário de atendimento
  ou qualquer dado não confirmado pelo cliente
- Informações pendentes: bios dos advogados, diferenciais do escritório, depoimentos/cases,
  fotos do escritório físico (fachada, sala de reunião — as fotos atuais são de ensaio em outro
  ambiente), horário de atendimento, domínio final

## Estrutura

10 blocos (padrão "serviço local" de
[[01-Padroes/Estrutura-de-Landing-Premium|Estrutura de Landing Premium]]):

1. Header (logo + nav + CTA WhatsApp)
2. Hero (promessa + fotos dos dois advogados + CTA)
3. Faixa de diferenciais reais
4. Problema/solução
5. Áreas de atuação (4 nichos: trabalhador, frigorífico, acidente de trabalho, caminhoneiro)
6. Advogados (Dr. Pedro Provin, Dra. Fernanda Scariot — bios pendentes)
7. Presença/redes (Instagram, Facebook — depoimentos pendentes)
8. FAQ
9. Localização (endereço + mapa embutido)
10. CTA final + footer

## Tasklist

- [x] Estrutura padrão criada (`index.html`, `styles.css`, `script.js`, `robots.txt`,
      `sitemap.xml`, `README.md`, `AGENTS.md`, `docs/PROJECT.md`).
- [x] Hero com promessa + fotos reais + CTA WhatsApp.
- [x] WhatsApp conectado (`5546999770731`, mensagens específicas por card).
- [x] Favicon e metadados (title, description, canonical placeholder, OG, schema Attorney).
- [ ] Confirmar domínio real em `robots.txt`, `sitemap.xml`, `canonical`, `og:url`.
- [ ] Bios reais dos advogados, diferenciais, depoimentos/cases (aguardando cliente).
- [ ] Fotos do escritório físico (aguardando cliente).
- [ ] Horário de atendimento (aguardando cliente).
- [x] QA desktop/mobile completo ([[01-Padroes/Checklist-QA-Landing|Checklist QA Landing]]) —
      rodado via Playwright headless (1440x900 e 390x844), sem scroll horizontal, sem erros de
      console, menu mobile testado.
- [ ] Deploy.

## Changelog

- 2026-07-14: assets de identidade visual, fotos, fontes e ícones recebidos e organizados em
  `assets/` (kebab-case).
- 2026-07-14: site estático completo gerado a partir dos assets e informações reais
  (`informacoes-contato.json`, `schema-ld.json`, `tokens.css`) seguindo o Padrão Frontend
  Premium e a Estrutura de Landing Premium (tipo "serviço local"). Fotos redimensionadas para
  versões web em `assets/fotos/web/`. Logos copiados para `assets/logo/` em kebab-case.
- 2026-07-23: QA completo com screenshots desktop/mobile (Playwright headless) revelou bug
  crítico — todo o conteúdo abaixo do header (hero incluso) dependia do `IntersectionObserver`
  para ficar visível (`opacity: 0` por padrão em `.section-reveal`); com JS desabilitado ou
  antes do observer disparar, a página inteira ficava em branco. Corrigido com padrão de
  progressive enhancement: `<html class="no-js">` vira `class="js"` via script inline síncrono
  no `<head>`, e o CSS de reveal só se aplica sob `.js` — sem JS, conteúdo sempre visível.
  Também: placeholder de bio visível ao usuário (`[Biografia... a confirmar]`) trocado por CTA
  de WhatsApp individual por advogado (sem inventar texto biográfico, ver `AGENTS.md`); todos os
  links `data-whatsapp` passaram a ter `href` funcional (`wa.me/...`) já no HTML, em vez de `#`,
  como fallback caso o JS falhe; adicionado menu mobile (hamburger) para não perder a navegação
  interna (`Áreas`, `Advogados`, `Localização`, `FAQ`) abaixo de 860px.
- 2026-07-23: cliente confirmou que o atendimento não é restrito a São Jorge D'Oeste e região —
  é para todo o Brasil. Removida a restrição geográfica do H1, meta title/description, OG,
  schema `areaServed`, faixa de diferenciais, FAQ e CTA final (agora "todo o Brasil"). H1
  também encurtado (menos quebra de linha no hero). O endereço físico do escritório (Localização,
  rodapé, schema `address`) foi mantido — é informação real de contato, não uma restrição de
  atendimento; só o título da seção Localização foi ajustado para deixar claro que é o endereço
  do escritório, não uma limitação de área atendida.
- 2026-07-23: hero redesenhado por parecer genérico (feedback do cliente). Adicionado: marca
  d'água do monograma S&P (`assets/logo/icone-white.svg`, opacidade 5%) atrás do texto, um
  divisor de marca (linha + losango dourado, ecoando o traço sob "ADVOGADOS" no logo oficial)
  entre o eyebrow e o H1, e as duas fotos do hero passaram a ter moldura individual (borda
  dourada fina + overlay de gradiente para unificar tons diferentes das duas fotos) com leve
  offset vertical entre elas, no lugar do grid simétrico anterior (dois retângulos idênticos
  lado a lado, que lia como template genérico).
- 2026-08-06: corrigido bug reportado pelo cliente na seção Advogados — fotos de Dr. Pedro e
  Dra. Fernanda apareciam gigantes (só a testa visível, cortando o resto da imagem para fora da
  tela). Causa: `.card-advogado img` definia `aspect-ratio: 2 / 3` mas não `height: auto`; como
  o `<img>` também tem os atributos HTML `width`/`height` (1331x2000 / 1333x2000), o Chrome
  ignorava o `aspect-ratio` do CSS e usava a altura intrínseca do atributo (2000px) em vez de
  respeitar a proporção 2:3 pela largura do card (~350px → devia dar ~525px). Corrigido
  adicionando `height: auto;` junto do `aspect-ratio` em `styles.css`. Validado via Playwright
  headless (1440x900 e 390x844).
