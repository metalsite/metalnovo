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
- Lançamentos: 136 (37 na semana, 136 no mês)
- Origem: 29 da coleta anterior + 51 da busca de clipes por gênero +
  56 da varredura página por página do Metal Archives (Search albums,
  dezembro/2026, 8 páginas, 1.452 lançamentos conferidos; prioridade para
  Single/EP/Full-length e vídeo oficial de banda/gravadora)
- Gêneros: death 28, metalcore 21, heavy/power 20, doom/sludge 17,
  outros 14, prog 13, black 12, thrash 11

## Revisão dos vídeos

Todos os 136 vídeos desta coleta responderam à conferência de incorporação
(oEmbed) em 22 de dezembro de 2026: 136 incorporáveis, nenhum removido.
O player usa `referrerpolicy="strict-origin-when-cross-origin"`.
