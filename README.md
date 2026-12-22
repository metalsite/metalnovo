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

- Data: 22 de dezembro de 2026
- Lançamentos: 580 (136 de dezembro/2026 + 174 de novembro/2026 +
  270 de outubro/2026)
- Origem: dezembro — 29 da coleta anterior + 51 da busca de clipes por
  gênero + 56 da varredura página por página do Metal Archives (Search
  albums, dezembro/2026, 8 páginas, 1.452 lançamentos conferidos);
  novembro — varredura página por página do Metal Archives (12 páginas,
  2.313 lançamentos conferidos) + frentes de busca por gênero;
  outubro — varredura do Metal Archives fechada (16/16 páginas,
  3.035 lançamentos varridos) + frentes de busca por gênero.
  Prioridade para Single/EP/Full-length e vídeo oficial de
  banda/gravadora.
- Gêneros: death 121, heavy/power 106, metalcore 87, doom/sludge 77,
  outros 56, thrash 51, black 43, prog 39

## Revisão dos vídeos

Todos os vídeos desta coleta responderam à conferência de incorporação
(oEmbed) em 22 de dezembro de 2026. Na integração de outubro, 7
candidatos foram removidos: 2 IDs apontavam para outra banda, 3 eram
áudio Topic, 1 era lyric video e 1 não teve lançamento de outubro
confirmado.
O player usa `referrerpolicy="strict-origin-when-cross-origin"`.

<!-- deploy 2026-12-22 -->
