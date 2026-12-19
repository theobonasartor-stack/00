# Jogo da Virada

Um diário de metas e vícios com cara de futebol, feito pra uso pessoal. Tudo fica em `index.html`.

- **Hoje:** você escreve as metas que quiser e marca o que cumpriu.
- **A bola só anda se você cumprir tudo** e não tiver recaída no dia. Cada dia vencido é uma casa no campo; 7 dias vencidos é gol, e gol sobe uma divisão (Terrão, Série D, C, B, A, Libertadores, Mundial). Dia não vencido não tira nada: a bola só não anda.
- **Carreira:** você é um jogador com nome, número e uma nota que começa em 50 (vai de 40 a 99). A nota sobe 1 a cada dia vencido, cai 1 a cada dia que passa sem vencer (inclusive os dias em que não abriu o app) e cai 2 com recaída. A nota define o nível: Promessa, Titular (60), Destaque (70), Craque (80) e Convocado pra Seleção (90). A carreira é calculada do histórico, então corrigir um dia passado corrige a nota.
- **Trajetória:** linha do tempo com a estreia, cada acesso e cada nível novo, e o que vem a seguir.
- **Vícios:** contador de dias sem cada um e botão "Recaí" (com desfazer).
- **Histórico:** calendário das últimas semanas; toca num dia pra corrigir o que esqueceu de marcar.
- O dia vira às 4h da manhã.

Os dados ficam na conta do claude.ai (privados, em `data/users/<id>/estado`) e no `localStorage` do aparelho (chave `virada-v1`). A versão anterior é convertida sozinha: vícios e metas marcadas são mantidos.
