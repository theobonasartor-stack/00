# Jogo da Virada

Você é um clube e cada dia é um jogo do campeonato. Feito pra uso pessoal; tudo fica em `index.html`.

- **Fundação:** você escolhe o nome e a cor do clube. Começa na Série D.
- **Jogo de hoje:** você escreve as metas que quiser, do seu jeito. Cada meta cumprida é um gol seu. O adversário faz um gol a menos que o número de metas (e pelo menos 1 se você não marcar nenhum). Ou seja: cumpriu todas, vence; faltou uma, empata; faltou mais, perde. O placar aparece ao vivo, e o último gol é sempre a virada.
- **Vícios:** você escreve o que quer largar. Cada um tem um contador de dias sem e um botão "Recaí" (com desfazer). Recaída vale dois gols pro adversário, então nesse dia não dá mais pra vencer.
- **W.O.:** dia que passa sem meta nenhuma é derrota por 3 a 0.
- **Campeonato:** 8 clubes, ida e volta, 14 rodadas (uma por dia). Vitória vale 3 pontos e empate vale 1. Os 2 primeiros sobem e os 2 últimos caem: Série D, C, B e A. Os outros jogos da rodada são simulados, e quanto mais alta a divisão, mais forte o líder.
- **Torcida, campanha e história:** a torcida cresce com vitórias e títulos e encolhe com derrotas. A campanha mostra os 14 jogos da temporada. A história mostra os títulos e as temporadas anteriores. No fim de cada temporada aparece o resumo com a tabela final.
- **Correção:** dá pra corrigir os últimos 7 dias. A liga inteira é recalculada a partir do histórico de metas, então a tabela se ajusta sozinha.
- O dia vira à meia-noite (23:59 ainda é hoje, 00:00 já é o dia seguinte).

Os dados ficam na conta do claude.ai (privados, em `data/users/<id>/estado`) e no `localStorage` do aparelho (chave `virada-v1`). As versões anteriores são convertidas sozinhas: metas e vícios são mantidos, e só falta fundar o clube.
