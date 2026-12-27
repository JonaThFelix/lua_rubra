# 🌕 Lua Rubra: O Cerco de Arvorim

Jogo de tiro em primeira pessoa (FPS) contra zumbis, feito para rodar no navegador, no computador e no celular.

**Desenvolvido por Jonathan Felix** | Versão beta | Projeto para fins acadêmicos

- GitHub: [JonaThFelix](https://github.com/JonaThFelix)
- LinkedIn: [Jonathan Felix](https://www.linkedin.com/in/jonathan-felix-a7439119b/)
- Jogar: https://jonathfelix.github.io/lua-rubra/ (disponível após ativar o GitHub Pages)

---

## Sumário

1. [A história](#a-história)
2. [Como executar](#como-executar)
3. [Manual do jogador](#manual-do-jogador)
4. [Desenvolvimento](#desenvolvimento)
5. [Limitações e próximos passos](#limitações-e-próximos-passos)

---

## A história

A lua rubra despertou os mortos no reino de Arvorim. Como Beca ou Ben, você atravessa cinco cenários até enfrentar Gaverna, o Devorador de Mundos.

## Como executar

**Online:** abra o link do jogo no navegador.

**Local:** baixe o `index.html` e abra no navegador.

Em ambos os casos é preciso internet, pois a biblioteca Three.js e as fontes são carregadas de servidores externos.

---

## Manual do jogador

### Antes de começar

No menu inicial, escolha:

| Opção | Escolhas |
|---|---|
| Personagem | **Beca** (cabelos cacheados pretos, 12% mais rápida) ou **Ben** (cabelo galego, recebe 15% menos dano) |
| Plataforma | **PC** ou **Celular** |
| Dificuldade | Fácil, Normal ou Difícil (muda o dano que você recebe) |

### Controles no PC

| Ação | Comando |
|---|---|
| Andar | W A S D |
| Correr | Shift esquerdo |
| Pular | Espaço |
| Mirar e atirar | Mouse e botão esquerdo |
| Mira da AK-47 e luneta da sniper | Botão direito (segurar) |
| Trocar de arma | 1, 2, 3, 4 ou rodinha do mouse |
| Faca | 4 ou V |
| Recarregar | R |
| Granada | G |
| Música | M |
| Pausar | P ou Esc |

Se o cursor não travar na tela, arraste com o botão pressionado ou use as setas para girar.

### Controles no celular

| Ação | Comando |
|---|---|
| Andar | Arrastar no lado esquerdo da tela |
| Correr | Arrastar o direcional além do limite |
| Olhar | Arrastar no lado direito da tela |
| Atirar | Botão **ATIRAR** (é possível arrastar enquanto atira) |
| Mira | Botão **MIRA** (toque para ligar e desligar) |
| Outras ações | Botões **PULAR**, **GRANADA** e **RECARGA** |
| Trocar de arma | Botões Pistola, AK-47, Sniper e Faca |
| Pausar | Botão **II** |

### Armas

| Arma | Pente | Munição reserva | Dano | Destaque |
|---|---|---|---|---|
| Desert Eagle | 7 | Infinita | 55 | Sempre disponível |
| AK-47 | 30 | 150 | 25 | Tiro automático |
| Sniper | 5 | 30 | 180 | Luneta |
| Faca de caça | - | - | 75 | Corpo a corpo |

- Tiro na cabeça causa o dobro de dano.
- Você começa cada fase com 5 granadas. O círculo verde mostra onde ela vai cair; olhe mais para cima para lançar mais longe.

### Itens

Zumbis abatidos podem deixar:

- **Caixa vermelha:** recupera 25 de vida.
- **Caixa dourada:** 45 balas de AK-47, 4 de sniper e 1 granada.

### Progressão de cada fase

1. **10 abates:** o outro herói chega para ajudar por 10 segundos, e a horda dobra.
2. **A cada 10 abates:** surge um chefe menor.
3. **50 abates:** surge o chefe da fase (se houver um chefe menor vivo, ele precisa cair primeiro).
4. **Chefe da fase derrotado:** um portal se abre. Siga o ponto azul no minimapa.

Derrotar um chefe recupera a vida e dá munição. Durante as lutas, o céu muda, caem raios, a música fica tensa e a tela treme. Fuja dos **círculos vermelhos**, onde as bombas caem.

Se você morrer, a partida recomeça da primeira fase.

### Fases e chefes

| Fase | Cenário | Chefe |
|---|---|---|
| 1 | Campos de Arvorim (dia) | Grumm, o Chifrudo |
| 2 | Floresta da Meia-Noite | Morga, Mil Olhos |
| 3 | Cachoeira do Véu | Vorak, o Espinhoso |
| 4 | Vila Abandonada | Rei Ossudo |
| 5 | Caverna de Gaverna | **Gaverna, o Devorador de Mundos** |

Gaverna lança várias bombas, invoca zumbis e ataca com mais frequência quando perde metade da vida.

### Minimapa

| Cor | Significado |
|---|---|
| Branco | Você |
| Vermelho | Zumbis (ponto grande: chefe) |
| Verde | Aliado |
| Azul | Portal |

---

## Desenvolvimento

### Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML, CSS e JavaScript | Estrutura, menus, HUD e lógica, em um único arquivo |
| [Three.js r128](https://threejs.org/) | Renderização 3D (WebGL) |
| Canvas 2D | Texturas geradas por código e minimapa |
| Web Audio API | Música e efeitos sonoros sintetizados |
| Pointer Lock e Pointer Events | Controle por mouse e por toque |
| Google Fonts | Grenze Gotisch e Alegreya Sans |

O projeto não usa arquivos de imagem ou áudio: modelos, texturas e sons são criados por código.

### Arquitetura

| Parte | Funções principais | Responsabilidade |
|---|---|---|
| Cenários | `montar`, `tex` | Constrói cada uma das cinco fases e suas colisões |
| Personagens | `pessoa`, `zumbi` | Modelos do aliado e dos inimigos |
| Armas | `atirar`, `recarregar`, `granada` | Disparo por raycasting, recarga e arremesso |
| Chefes | `surgirChefe`, `bomba`, `tempestade` | Aparência, bombas, raios e invocações |
| Progressão | `iniciarFase`, `historia` | Abates, aliado, chefe da fase e portal |
| Final | `filmar` | Cena de morte do Gaverna |
| Áudio | `som`, `nota`, `musica` | Efeitos e trilha |
| Ciclo do jogo | `loop` | Atualiza e desenha cada quadro |

### Evolução do projeto

1. **Protótipo:** mundo aberto, pistola, metralhadora, zumbis e três cristais.
2. **Arsenal e chefes:** Desert Eagle, AK-47, sniper, faca, barra de vida dos chefes, menu, tela de morte e créditos.
3. **Campanha:** Beca e Ben, granadas, animação de recarga, cinco cenários e Gaverna. Os cristais deram lugar às fases por abates.
4. **Celular e atmosfera:** controles de toque, chefes com visual próprio, barra de vida dos zumbis, trilha sombria e cena final.
5. **Ajuste:** o apagão da tela durante os chefes foi trocado por uma tremida.

O jogo foi idealizado e dirigido por Jonathan Felix, com o código desenvolvido com auxílio do Claude, assistente de IA da Anthropic.

---

## Limitações e próximos passos

Esta é uma versão beta. O código passou por checagem de sintaxe, mas ainda precisa de testes de jogo em diferentes computadores e celulares.

Ideias para o futuro:

- Salvar o progresso entre partidas.
- Ajustes de sensibilidade e volume.
- Medir o desempenho em celulares mais simples.
- Equilibrar o dano e a vida dos chefes.
