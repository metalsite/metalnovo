# Metal Novo — Lançamentos de Metal

Página estática com os lançamentos recentes de metal — vídeos embarcados,
separados por mais recentes (esta semana / este mês) e por gênero
(thrash, death, black, doom/sludge, heavy/power, prog, metalcore e outros),
com tema visual thrash metal.

Site ao vivo: https://metalsite.github.io/metalnovo/

É um **snapshot datado**: a data da coleta aparece no topo da página e em
`releases.json` (`collected_at`). Para atualizar, basta substituir o
`releases.json` por uma coleta nova (mesmo formato) — o `index.html` não muda.

## Arquivos

- `index.html` — página completa e autossuficiente (CSS e JS inline, sem
  backend; só usa fontes do Google Fonts, capas e players embarcados).
- `releases.json` — os lançamentos coletados: banda, título, gênero, tipo,
  data de lançamento, ID do vídeo, fonte e resumo.
- `README.md` — este arquivo.

## Coleta atual

- Data: 25 de dezembro de 2026
- Lançamentos: 1.370 (142 de dezembro/2026 + 174 de novembro/2026 +
  270 de outubro/2026 + 241 de setembro/2026 + 203 de agosto/2026 +
  162 de julho/2026 + 178 de junho/2026)
- Origem: dezembro — 29 da coleta anterior + 51 da busca de clipes por
  gênero + 56 da varredura página por página do Metal Archives (Search
  albums, dezembro/2026, 8 páginas, 1.452 lançamentos conferidos);
  novembro — varredura página por página do Metal Archives (12 páginas,
  2.313 lançamentos conferidos) + frentes de busca por gênero;
  outubro — varredura do Metal Archives fechada (16/16 páginas,
  3.035 lançamentos varridos) + frentes de busca por gênero;
  setembro — Metal Archives com 2.671 lançamentos no mês; coleta por
  10 frentes paralelas (gênero, faixa de data, gravadoras, Brasil/LatAm)
  + listas semanais e imprensa;
  agosto — coleta por 10 frentes paralelas (gênero, faixa de data,
  gravadoras, Brasil/LatAm) + listas semanais e imprensa, 315 brutos;
  julho — 11 frentes paralelas (gêneros, gravadoras, Brasil/LatAm,
  imprensa) + passada de novidades de dezembro (23/12: +6), 235 brutos,
  QA oEmbed removeu 4;
  junho — 10 frentes paralelas (gêneros, gravadoras, Brasil/LatAm,
  imprensa), 261 brutos, QA oEmbed removeu 4.
  Prioridade para Single/EP/Full-length e vídeo oficial de
  banda/gravadora.
- Gêneros: heavy/power 253, death 241, metalcore 208, doom/sludge 179,
  outros 173, prog 121, black 102, thrash 93

## Revisão dos vídeos

Todos os vídeos responderam à conferência de incorporação (oEmbed):
outubro em 22 de dezembro de 2026 (7 candidatos removidos na integração),
setembro em 23 de dezembro de 2026 (252 conferidos, 11 removidos) e
agosto em 24 de dezembro de 2026 (207 conferidos, 4 removidos:
lyric/visualizer/não embedável) e junho em 25 de dezembro de 2026
(182 conferidos, 4 removidos: 3 não embedáveis/404-403 e 1 visualizer).
O player usa `referrerpolicy="strict-origin-when-cross-origin"`.

<!-- deploy 2026-12-24: agosto/2026, 1024 -->

## Rádio por gênero
No topo do site: rádio 24h por gênero (só áudio, imagem oculta) tocando em sequência embaralhada os clipes do próprio catálogo daquele gênero; clicar no gênero inicia/pausa, com botões pausar e próxima.
