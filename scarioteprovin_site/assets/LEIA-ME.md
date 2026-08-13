# Assets para Landing Page — Scariot & Provin Advogados

Gerado a partir da identidade visual oficial do cliente (`IDENTIDADE VISUAL.pdf`, logos e fontes).

## O que tem aqui

**/favicon** — favicon.ico, PNGs em todos os tamanhos padrão (16 a 512px), apple-touch-icon,
ícones Android/Chrome, `site.webmanifest` e um `head-snippet.html` pronto pra colar no `<head>` do site.

**/fonts** — Cinzel (6 pesos) e Optima Nova LT convertidas para `.woff2`, formato otimizado para web.

**/tokens** — `tokens.css` (variáveis CSS com `@font-face` já configurado) e `tokens.json`
(mesmas cores/fontes em JSON, para uso em Tailwind, Figma Tokens etc.). Paleta extraída
diretamente do guia de marca: preto, branco, dourado #FFCC45, dourado escuro #503F00,
azul royal #315FD5, cinza #BDBDBD.

**/icones-areas-atuacao** — 8 ícones de linha (SVG + PNG em dourado e preto) para as
áreas de atuação mais comuns: Cível, Trabalhista, Família, Empresarial, Tributário,
Criminal, Consumidor, Imobiliário. Ajuste a lista conforme as áreas reais do escritório.

**/fotos** — fotos profissionais do Dr. Pedro e da Dra. Fernanda, selecionadas e tratadas
(correção de exposição/contraste/nitidez). Nas fotos do Dr. Pedro, o letreiro de outro
escritório visível no fundo original ("José Günther Menz Advogados") foi removido
digitalmente. Ficaram 5 fotos de cada: 2 de corpo inteiro + 3 de retrato para o Pedro
(o ambiente do ensaio não é do escritório de vocês, então evitei mostrar muito fundo),
e 5 de retrato para a Fernanda (não havia foto de corpo inteiro no lote enviado).

**informacoes-contato.md / .json** — endereço, e-mail, telefone e foco de atuação
(Direito Trabalhista: trabalhador, frigorífico, acidente de trabalho, caminhoneiro),
confirmados pelo cliente. **schema-ld.json** é o mesmo dado em formato JSON-LD
(schema.org/Attorney), pronto pra colar num `<script type="application/ld+json">`
no `<head>` — ajuda no SEO local.

**/icones-areas-atuacao/nicho** — 4 ícones extras (Trabalhador, Frigorífico,
Acidente de Trabalho, Caminhoneiro) específicos pro foco real do escritório,
mais direcionados que o kit genérico de 8 ícones da pasta principal.

## O que ainda falta (não dá pra gerar — precisa vir do cliente)

- Textos: bios, diferenciais, depoimentos/cases
- Fotos do escritório físico (ambiente, fachada, sala de reunião) — as fotos de perfil
  atuais foram feitas em outro ambiente
