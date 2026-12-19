# Jogo da Virada

Um diário de metas e vícios com cara de futebol, feito pra uso pessoal. Tudo fica em `index.html`.

- **Hoje:** você escreve as metas que quiser e marca o que cumpriu.
- **A bola só anda se você cumprir tudo** e não tiver recaída no dia. Cada dia vencido é uma casa no campo; 7 dias vencidos é gol, e gol sobe uma divisão (Terrão, Série D, C, B, A, Libertadores, Mundial). Dia não vencido não tira nada: a bola só não anda.
- **Vícios:** contador de dias sem cada um e botão "Recaí" (com desfazer).
- **Histórico:** calendário das últimas semanas; toca num dia pra corrigir o que esqueceu de marcar.
- O dia vira às 4h da manhã.

Os dados ficam na conta do claude.ai (privados, em `data/users/<id>/estado`) e no `localStorage` do aparelho (chave `virada-v1`). A versão anterior é convertida sozinha: vícios e metas marcadas são mantidos.
