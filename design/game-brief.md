# Game Brief: Reino de Pixel

> Read from the game by `/prototype --from` (One-shot 0). Source: `prototypes/reino-de-pixel/`, tag `baseline/reino-de-pixel`.

## In your words
"Eu comecei esse jogo, mas o estilo da arte está muito feia. Os gráficos não estão do meu agrado. As artes não tão bonitas. E as animações estão piores ainda. Podemos melhorar esse jogo?"

**Pitch:** Monte seu reino em qualquer lugar, dê trabalho aos aldeões, treine soldados e defenda o castelo das hordas noturnas. *(inferred (strong))*

**Genre:** construção de base + tower defense + RPG de ação *(guessed)*

**Controls:** toque/clique para construir e mover; WASD move o herói, J ataca, K e L usam habilidades, Espaço o especial, Shift esquiva, E defende; roda do mouse ou pinça para zoom *(inferred (strong))*

**Question:**

**Hooks:** de dia você constrói e explora, à noite luta com o herói ao lado das torres e soldados *(guessed)*

**Intent:**

## Look and references
- Look: pixel art em vista de cima levemente inclinada; sprites desenhados no código, com uma versão maior ampliada por filtro de suavização e sombreamento automático; noite escura; fonte Press Start 2P. *(inferred (strong))*
- References: INTENT UNKNOWN
- View: 2D · Camera: de cima, com pan e zoom *(inferred (strong))*

## First minute
Tela de título com JOGAR; o castelo aparece com aldeões chegando e a Conselheira Lia explica que monstros saem da floresta à noite; o jogador constrói (CONSTRUIR) e depois inicia a noite (▶ NOITE). *(inferred (strong))*

## Challenge
Hordas a cada noite, com `8 + noite×3` monstros, chefão a cada 5 noites e estações do ano mudando as regras; a derrota vem quando o castelo cai. *(inferred (strong))*

## Core loop
- Dia: construir e melhorar prédios, dar trabalho aos aldeões, explorar e abrir baús
- Noite: defender o castelo com o herói, torres e soldados
- Ganhar ouro, madeira, pedra, XP do reino e do herói → liberar prédios, regiões e heróis

## Goal & fail state
- Sobreviver às noites e crescer o reino; a partida acaba quando o castelo cai. *(inferred (strong))*

## Features
- [x] Ciclo dia/noite: construir de dia, defender à noite
- [x] 15 prédios com 3 níveis (casas, torres, fazenda, mina, quartel, hospital, forja, taverna...)
- [x] Aldeões com trabalhos; soldados
- [x] 6 heróis jogáveis com ataque, 2 habilidades, especial, esquiva e defesa
- [x] Monstros com personalidade, chefões e dragão
- [x] Masmorras por turno, altar do deus, mercenários, pets, arena e cerco
- [x] Progressão do reino e do herói, estações do ano, salvamento automático, som sintetizado
- [ ] Arte mais bonita *(you said)*
- [ ] Animações melhores *(you said)*

## Keep
-

## Avoid
-

## Out of scope
-

## Build order
1. O jogo como chegou (todos os `[x]`)
2. Arte mais bonita
3. Animações melhores
