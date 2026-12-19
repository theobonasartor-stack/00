# Jogo da Virada

Modo carreira de futebol pra largar vícios e criar hábitos. O app inteiro está em `index.html` (HTML, CSS e JS, sem build).

## Como funciona

- **Todo dia é um jogo.** De manhã você escala as metas do dia (mínimo de 3 no Terrão, 4 na Série C e B, 5 da Série A pra cima).
- **Meta cumprida = gol seu.** Meta que fica pra trás no apito final vira gol do adversário.
- **Recaída = 2 gols pro adversário** e zera a invencibilidade daquele vício (o recorde fica guardado). Recaída depois do apito ainda conta no jogo do dia.
- **Liga de 8 times, 14 rodadas.** Os rivais têm nome dos seus vícios (Vapor City, Odd Alta EC, Real Madrugada…) e de desculpas (Sofá FC, Amanhã Eu Começo EC). Os times com nome de vício ficam mais fortes quando você recai.
- **1º e 2º sobem, 7º e 8º caem.** Terrão → Série D → C → B → A → Libertadores → Mundial.
- **Dia sem jogo = W.O.** (derrota por 3 x 0). Se você esquecer de apitar, no dia seguinte o app pergunta o que você cumpriu.
- **O dia vira às 4h da manhã.**

## Recompensas

- Carta de jogador com 6 atributos (FÍS, RIT, MEN, NUT, SON, DIS) que sobem com as metas de cada tipo. Bronze → prata (60) → ouro (75) → craque (85).
- Álbum de 36 figurinhas: vitória dá 1 pacote com 2 figurinhas, jogo perfeito põe uma terceira, acesso e título dão pacotes extras. 5 repetidas trocam por 1 que falta.
- 30 conquistas, sala de troféus, contador de dias invicto e dinheiro que deixou de ir pro vício.
- Botão **Bateu vontade?**: 3 minutos de respiração guiada, o seu motivo, dicas por vício e, quando disponível, uma fala do "professor" (Claude).

## Dados

Salvos na conta do claude.ai (capacidade `db`, em `data/users/<id>/estado`, privado) e no `localStorage` do aparelho (chave `virada-v1`). Em Ajustes dá pra copiar e restaurar um backup.
