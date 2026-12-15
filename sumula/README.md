# Golbook · protótipo

Protótipo de app estilo Letterboxd para futebol: nota de 1 a 10 para cada jogo, observações, etiquetas, "eu estava lá", listas, quatro jogos favoritos, página do jogo com a nota da galera e card para os stories.

- `index.html`: o app inteiro (HTML, CSS e JS).
- `escudos/`: escudos dos clubes em PNG 256 px, gerados a partir dos arquivos do Wikimedia Commons (e da Wikipédia em inglês, no caso do Bragantino). Se um arquivo faltar, o app mostra as iniciais do clube.
- `dados/partidas.json`: jogos de clubes de 2020 a 2026 (placar, data, estádio, fase).
  O Campeonato Catarinense (código `cat`) vem das súmulas oficiais da Federação Catarinense; cada placar foi conferido com a Wikipédia (português ou inglês) e/ou o RSSSF Brasil. Clubes sem escudo aparecem com a sigla.
- `dados/selecoes.json`: jogos oficiais de seleções desde 2020 (Copa do Mundo, Eliminatórias, Copa América, Eurocopa, Ligas das Nações, Copa Africana, Copa da Ásia, Copa Ouro, Copa Árabe, Copa da Oceania, Finalíssima). Amistosos ficam de fora.
- `bandeiras/`: bandeiras em PNG (Wikimedia Commons). O app usa as mesmas imagens juntas em `dados/bandeiras-1.json` a `-4.json`, porque o artifact aceita no máximo 512 arquivos.
- `ligas/`: logos dos campeonatos.

O app abre só com `times.json` e `partidas.json`; as seleções e as bandeiras carregam em segundo plano, depois da primeira tela.

Publicado como artifact no claude.ai. Os dados de cada pessoa ficam no `localStorage` do navegador (chave `resenha-proto-v2`, mantida da versão anterior).
