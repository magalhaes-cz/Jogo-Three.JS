# 🤖🪙 Robot Coin

Jogo 3D de plataforma em terceira pessoa feito com [Three.js](https://threejs.org/) r160, num **único arquivo HTML** e sem etapa de build. O jogador controla um robô com **pouco óleo** que atravessa três ilhas flutuantes, passa por um cemitério e um **túnel de lava** pulando entre plataformas para pegar **10 moedas**, e compra óleo com o **vendedor** da última ilha.

> *"Seu nível de óleo está baixo! Pegue as 10 moedas do desafio da caverna e compre óleo com o vendedor da última ilha."*

---

## 👥 Integrantes

| Nome |
| Caique Poubel Basile|
| Bernardo Ramos de Oliveira Vargas |
| Miguel Magalhães Cruz |
| Miguel Pereira Arantes |

*Trabalho da disciplina Computação Gráfica, Realidade Virtual e Metaverso.*

---

## Sumário

1. [Visão geral](#visão-geral)
2. [Como executar](#como-executar)
3. [Controles](#controles)
4. [Regras do jogo](#regras-do-jogo)
5. [O mapa](#o-mapa)
6. [Estrutura de pastas](#estrutura-de-pastas)
7. [Tecnologias](#tecnologias)
8. [Arquitetura do código](#arquitetura-do-código)
9. [Física, colisões e câmera](#física-colisões-e-câmera)
10. [Iluminação da caverna (shader customizado)](#iluminação-da-caverna-shader-customizado)
11. [NPCs e animais](#npcs-e-animais)
12. [Constantes de ajuste (tuning)](#constantes-de-ajuste-tuning)
13. [Como personalizar](#como-personalizar)
14. [Solução de problemas](#solução-de-problemas)
15. [Limitações conhecidas e melhorias possíveis](#limitações-conhecidas-e-melhorias-possíveis)
16. [Créditos dos assets](#créditos-dos-assets)

---

## Visão geral

| Item | Descrição |
|---|---|
| **Gênero** | Plataforma 3D / coleta |
| **Câmera** | Terceira pessoa controlada pelo mouse (pointer lock), com zoom pelo scroll |
| **Objetivo** | Pegar as 10 moedas no túnel de lava e comprar óleo com o vendedor (tecla **E**) |
| **Cenário** | 3 ilhas: início com lago, cachoeira e animais; cemitério com túnel de lava; loja com vendedor |
| **Telas** | Menu inicial com câmera girando pelo mapa, HUD, pausa, vitória/derrota |
| **Assets** | 63 modelos `.glb` de 6 kits *low-poly*, skybox equiretangular e 5 texturas |
| **Build** | Nenhum: HTML + ES Modules via CDN (`importmap`) |
| **Idioma** | Português (pt-BR) |

---

## Como executar

O jogo **precisa ser servido por HTTP**. Abrir o `index.html` direto (`file://`) não funciona, porque o navegador bloqueia módulos ES, texturas e modelos `.glb` fora de um servidor (CORS). Também é preciso **internet**, porque o Three.js vem do CDN jsDelivr.

### Opção 1: Python

```bash
cd ilhas-flutuantes
python3 -m http.server 8000
```

Abra **http://localhost:8000**.

### Opção 2: Node.js

```bash
cd ilhas-flutuantes
npx serve .
# ou
npx http-server -p 8000
```

### Opção 3: VS Code

Instale a extensão **Live Server**, clique com o botão direito em `index.html` e escolha **Open with Live Server**.

### Ao abrir

1. Aparece o menu **Robot Coin**, com a câmera girando lentamente sobre o mapa.
2. O botão mostra **"Carregando..."** até todos os modelos terminarem de carregar. Depois vira **"Novo Jogo"**.
3. Ao clicar em **Novo Jogo**, o mouse é capturado (*pointer lock*) e a partida começa.

### Requisitos do navegador

- Navegador moderno com **WebGL 2**, **import maps**, **top-level `await`** e **Pointer Lock API** (Chrome/Edge 89+, Firefox 108+, Safari 16.4+).
- Recomendado: GPU dedicada ou integrada recente. O jogo usa sombras 2048×2048, várias `PointLight`, skybox de ~1 MB e dezenas de modelos.

---

## Controles

| Tecla / ação | Função |
|---|---|
| **W A S D** ou **Setas** | Andar (relativo à direção da câmera) |
| **Espaço** | Pular |
| **Mover o mouse** | Olhar ao redor (não precisa clicar) |
| **Scroll** | Zoom (distância de 5,5 a 20) |
| **E** | Interagir com o vendedor (comprar óleo) |
| **R** | Reiniciar a partida |
| **Esc** | Soltar o mouse e **pausar** (o robô fica parado até voltar) |
| Clique na tela de pausa | Voltar ao jogo |
| Botão **"Jogar de novo"** | Reiniciar após vitória ou derrota |

---

## Regras do jogo

### Vitória 🏆
Pegue **as 10 moedas**, vá até o **vendedor** da Ilha 3 e aperte **E**. Ao chegar perto (até 3,4 unidades), aparece o aviso **"Pressione E para comprar óleo"**. Se apertar E com menos de 10 moedas, aparece: `Traga as 10 moedas para comprar óleo! (n/10)`.

### Derrota 💀
- **Lava:** cair no fosso de lava dentro do túnel.
- **Queda:** cair das ilhas para o vazio (altura menor que −14).

### Moedas
As **10 moedas** ficam todas **dentro do túnel**, uma em cima de cada plataforma de pedra sobre a lava. As plataformas alternam entre os lados esquerdo e direito, então é preciso pular em zigue-zague. A moeda é coletada ao passar a menos de **1,5 unidade** dela.

### HUD
| Posição | Conteúdo |
|---|---|
| Superior esquerdo | `🪙 n / 10` |
| Superior direito | Missão: `◆ Compre óleo` → `◆ Fale com o vendedor (E)` ao juntar 10 moedas |
| Inferior esquerdo | Resumo dos controles |
| Acima do robô | Balão com a história nos **9 primeiros segundos** de cada partida |
| Centro inferior | Aviso de interação e *toasts* (2,5 s) |
| Tela cheia | "🏆 Ganhou!" (verde), "💀 Perdeu!" (vermelho) ou "Pausado" |

---

## O mapa

```
  ILHA 1 (início)          ILHA 2 (cemitério + túnel de lava)             ILHA 3 (loja)
  x = -36, raio 11         x = 0, raio 20                                 x = 33.4, raio 8.4
 ┌──────────────┐        ┌──────────────────────────────────────┐       ┌──────────────┐
 │ lago+cachoeira│ ponte │ cemitério │  túnel ════════════════  │ ponte │ máquina      │
 │ animais       │══════▶│ zumbi     │  lava + 10 plataformas   │══════▶│ vendedor (E) │
 │ árvores, seta │       │ cercas    │  com moedas              │       │ mini loja    │
 └──────────────┘        └──────────────────────────────────────┘       └──────────────┘
```

### Ilha 1: Início
- Chão montado com blocos `block-grass` do kit Platformer (normal, baixo, longo, grande, alto), sorteados com semente fixa.
- Um **arco decorativo** com as 14 variações restantes de bloco (cantos, curvas, rampas, hexágonos).
- **Nascente:** lago circular cercado por 9 rochas, riacho e uma **cachoeira com volume** caindo da borda da ilha.
- Árvores, barris, grama, flores, plantas, cogumelos e rochas espalhados.
- **Seta** apontando para a ponte.
- **3 animais** (raposa, castor e coelho) passeando pela ilha.
- Cerca de corda em volta, com abertura para a ponte.

### Ilha 2: Cemitério e túnel de lava
- **Cemitério:** 12 lápides em grade, cercas de ferro e um **zumbi** balançando em cima de uma lápide larga.
- **Montanha:** paredes de colisão fecham a ilha, então **só se atravessa pelo túnel**.
- **Túnel:** teto em meia-elipse (casca de rocha deformada) coberto por dezenas de rochas, pilares na entrada, lanternas e luzes laranjas.
- **Fosso de lava** (25,6 × 6) com textura animada e brilho pulsante, borda luminosa e **10 plataformas** com aro brilhante, cada uma com uma moeda e um enfeite (rocha, lápide ou cruz).

### Ilha 3: Loja
- **Máquina de óleo** (`maquina.glb`) e o **vendedor** (`character-h`, animação *idle*).
- **Mini loja** com piso, paredes, porta, prateleiras, freezers, caixa registradora, máquina de *gacha* e um funcionário.
- Árvores, barris e vegetação.

### Pontes
Duas pontes do kit Mini Forest, montadas com vários segmentos do mesmo modelo, entre as ilhas 1↔2 e 2↔3. A altura do chão da ponte vem do **próprio modelo 3D**, via *raycast* (ver [Física](#física-colisões-e-câmera)).

---

## Estrutura de pastas

```
ilhas-flutuantes/
├── index.html                    # Todo o jogo: HTML, CSS e JavaScript (módulo ES)
├── textures/                     # Texturas 256×256 para geometrias procedurais
│   ├── agua.png                  #   lago, riacho e cachoeira (animadas)
│   ├── grama.png                 #   topo da Ilha 2
│   ├── lava.png                  #   fosso de lava (cor + emissiva, animada)
│   ├── madeira.png               #   material de madeira genérico
│   └── rocha.png                 #   base das ilhas, teto do túnel, plataformas
├── models/                       # Modelos principais do jogo
│   ├── robo.glb                  #   personagem jogável
│   ├── maquina.glb               #   máquina de óleo
│   ├── moeda.glb                 #   moeda colecionável
│   └── Textures/colormap.png
└── assets/
    ├── skybox-day.png            # Céu equiretangular (fundo + reflexos)
    ├── kit_platformer/           # Blocos de grama, árvore, barril, cerca, seta, vegetação
    ├── kit_cuble-pet/            # Animais (raposa, castor, coelho)
    ├── kit_mini-forest/          # Ponte
    ├── kit_graveyard/            # Lápides, cercas, zumbi, pilares, rochas, lanterna
    ├── kit_blocky-characters/    # Vendedor (character-h) + texturas texture-a…r
    └── kit_mini_loja/            # Piso, paredes, móveis da loja, funcionário
```

Cada kit tem sua própria pasta `Textures/`, referenciada pelos `.glb` com caminho relativo. **Não renomeie nem mova** essas pastas, senão os modelos aparecem sem cor.

> As pastas `assets/` trazem os kits completos (341 `.glb`), mas o jogo carrega só **63**. Os outros podem ser removidos para deixar o projeto mais leve (~17 MB hoje), desde que a lista `need` no código continue batendo com os arquivos.

---

## Tecnologias

| Tecnologia | Uso |
|---|---|
| **Three.js 0.160.0** (jsDelivr) | Renderização WebGL, cena, luzes, materiais, geometrias |
| `GLTFLoader` | Carregamento dos 63 modelos `.glb` |
| `SkeletonUtils.clone` | Clonar modelos animados sem quebrar o esqueleto (cada instância anima sozinha) |
| `OrbitControls` | Rotação automática da câmera no menu e zoom (scroll) no jogo |
| `AnimationMixer` | Animações dos animais, zumbi, vendedor e funcionário |
| **Pointer Lock API** | Câmera controlada pelo mouse sem clicar |
| `onBeforeCompile` | Injeção de GLSL nos materiais para escurecer a caverna |
| **Import maps** | Resolver `three` e `three/addons/` sem bundler |

Sem dependências locais, sem `package.json`, sem build.

---

## Arquitetura do código

Todo o JavaScript fica num único `<script type="module">` no `index.html`. Os números de linha se referem à versão atual do arquivo.

| Linhas | Bloco | O que faz |
|---|---|---|
| 7–23 | **CSS** | HUD (`.h`), balão (`#b`), menu (`#menu`), overlay de fim (`#o`), pausa (`#pz`), prompt (`#pr`), toast (`#k`). A classe `body.play` alterna entre menu e jogo |
| 24 | **Import map** | `three` e `three/addons/` via CDN |
| 27–39 | **HTML** | Menu, HUD, balão, avisos, overlay e pausa |
| 41–50 | **Imports e helpers** | `$`, `V3`, `mesh` e `rnd()`, um gerador pseudoaleatório com semente fixa (`seed = 7`), para o mapa sair **sempre igual** |
| 52–76 | **Kits de modelos** | `KITS` mapeia letra → pasta; `need` lista os 63 modelos; todos carregam em paralelo com `Promise.all`. Se um faltar, aparece um aviso no console e ele vira um `Group` vazio, sem travar o jogo. `mk(k, n)` devolve um clone pronto |
| 78–97 | **Cena e céu** | Renderer com sombras PCF suaves, ACES Filmic, exposição 1,05. Skybox equiretangular usado como fundo **e** como `environment` (reflexos) |
| 99–111 | **Iluminação** | `HemisphereLight`, sol (`DirectionalLight` com sombra), luz de preenchimento azulada; `shadowSize()` ajusta a área de sombra |
| 113–128 | **Materiais** | `tx()`/`M()` para texturas; água (`waterM`) e lava (`lavaM`) animadas |
| 130–182 | **Utilitários** | `put`, `fit` (normaliza altura do modelo), `play` (inicia animação), `seg`/`col`/`colObj` (colisão), `dseg`, `jit` |
| 184–213 | **Ilhas** | `island(x, r, pit)`. A Ilha 2 usa `ExtrudeGeometry` com um **furo retangular** (`PIT`) onde fica a lava |
| 215–239 | **`ground()`** | Preenche o topo das ilhas 1 e 3 com blocos de grama de tamanhos variados, sem sobreposição (`Set` de células usadas) |
| 241–267 | **Fábricas** | `fenceRing` (cerca circular com aberturas), `scatter` (vegetação aleatória evitando áreas), `tree`, `barrel` |
| 269–315 | **Ilha 1** | Arco de blocos, cerca, árvores, barris, seta, lago/riacho/cachoeira, vegetação e animais (`freeSpot` acha um lugar livre para cada um) |
| 317–336 | **Pontes** | Segmentos do GLB `bridge` com largura final de 2,9, `polygonOffset` contra *z-fighting* e laterais de colisão. Se o modelo não carregar, entra um piso plano |
| 338–431 | **Ilha 2** | Cemitério, zumbi, cercas, paredes e teto do túnel, rochas, paredes da montanha, lava, moedas (`coinModel`/`coin`), 10 plataformas, bordas luminosas, lanternas e luzes |
| 433–453 | **Ilha 3** | Máquina, vendedor, mini loja (paredes com colisão e porta), móveis, funcionário, vegetação |
| 455–459 | **Robô** | Instância do `robo.glb` (escala 1,9) |
| 461–490 | **Escuridão da caverna** | Ver [Iluminação da caverna](#iluminação-da-caverna-shader-customizado) |
| 492–511 | **Superfícies e física** | `inPit`, `surf`, `bridgeH` (raycast na ponte), `sup()` (altura do chão) |
| 513–581 | **Controles e estado** | Câmera do menu, `reset()`, `end()`, `paused()`, `near()`, pointer lock, mouse, teclado (R, E) e libera o botão "Novo Jogo" |
| 583–688 | **Loop principal** | Animações de ambiente, IA dos animais, escurecimento alternativo da caverna, física do jogador, coleta, câmera, balão e ajuste da câmera dentro do túnel |

### Carregamento de modelos

```js
const KITS = { p:'kit_platformer', a:'kit_cuble-pet', f:'kit_mini-forest',
               g:'kit_graveyard', c:'kit_blocky-characters', s:'kit_mini_loja' };
// 'm' = pasta models/
mk('g', 'character-zombie')   // → assets/kit_graveyard/character-zombie.glb
mk('m', 'robo')               // → models/robo.glb
```

Para usar um modelo novo: (1) adicione `['letra', 'nome']` à lista `need`; (2) chame `mk('letra', 'nome')`.

### Coordenadas locais × globais
`put(obj, ilha, x, y, z, ...)` posiciona em coordenadas **locais** à ilha (`A`, `B` ou `C`). As colisões criadas com `col`/`seg` convertem para coordenadas **globais** somando a posição da ilha. `colObj` lê a caixa envolvente **já em coordenadas globais**. Moedas, pontes e robô ficam direto na cena.

---

## Física, colisões e câmera

### Movimento
1. "Para frente" é a direção câmera → robô no plano XZ: **W anda para onde a câmera olha**.
2. A entrada é normalizada e multiplicada por **5 un/s**, com aceleração suave (`k = dt·14`).
3. O robô gira suavemente na direção do movimento e dá um pequeno "quique" ao andar.

### Gravidade e pulo
- Gravidade **22 un/s²**, queda máxima **−12 un/s**, pulo **8,5 un/s**.
- **Coyote time de 0,12 s:** dá para pular logo depois de sair da beirada, o que ajuda muito nas plataformas da lava.
- `sup()` usa `max(py, py_anterior)` como referência, para o robô **não atravessar plataformas** quando cai rápido.
- `dt` limitado a 0,05 s.

### Chão (`sup`)
A altura de apoio é o **maior valor** entre:
- **Topo das ilhas** (y = 0), exceto dentro do retângulo `PIT` da Ilha 2, que é a lava.
- **Pontes:** raio vertical contra as malhas da ponte, com 5 amostras (centro e ±0,12) para não cair nas frestas entre as tábuas. Se o GLB da ponte não carregar, entra um piso plano.
- **Topo de obstáculos** com altura definida: plataformas da lava (`top = 0`), barris, rochas, animais.

Só contam superfícies até **0,6 un acima** dos pés (degrau máximo).

### Obstáculos (`cols`)
Cada obstáculo é um **segmento com raio** no plano XZ: `{x, z, x2, z2, r, top}`.

| Função | Uso |
|---|---|
| `col(ilha, x, z, r, top)` | Obstáculo pontual (árvore, lápide, móvel, plataforma) |
| `seg(ilha, x1, z1, x2, z2, r, top?)` | Parede/cerca em linha |
| `colObj(obj, rMax, k, minR)` | Colisão **calculada a partir do tamanho real do modelo** (rochas, enfeites) |

`top = 99` é parede; outro valor é uma superfície onde dá para subir. O raio do jogador é **0,5**.

Além de `cols`, a lista `noPet` marca áreas proibidas **só para os animais** (lago, riacho, seta).

### Câmera
- **Menu:** `OrbitControls` com `autoRotate` mostrando o mapa inteiro de longe.
- **Jogo:** câmera em órbita esférica (`yaw`/`pitch`) controlada pelo mouse via **pointer lock**. O `pitch` vai de −0,2 a 1,25 rad. O zoom vem do scroll do `OrbitControls` (5,5 a 20).
- **Filtros de mouse:** ignora movimentos nos 150 ms após travar o ponteiro e saltos maiores que 180 px, e limita cada evento a ±45 px. Isso evita o "tranco" que alguns navegadores dão.
- **Dentro do túnel:** se a câmera sairia do arco elíptico do teto, ela é puxada para perto do robô (até 30% da distância) para não mostrar o lado de fora da rocha. O zoom original é restaurado no frame seguinte.
- **Sombras:** o sol e a área de sombra **acompanham o robô**, o que mantém as sombras nítidas com um mapa de só 2048 px.

---

## Iluminação da caverna (shader customizado)

Para o túnel ficar **escuro por dentro e claro por fora** sem depender da posição da câmera, o jogo modifica o shader de **todos** os `MeshStandardMaterial` da cena via `onBeforeCompile`:

1. O *vertex shader* passa a posição de mundo de cada ponto (`vCavePos`).
2. O *fragment shader* calcula uma máscara:
   - `caveMask`: 1 dentro da elipse do túnel (`z²/16 + y²/36 < 1`), 0 fora;
   - `caveEnd`: transição suave nas bocas do túnel (x de −9,5 a −5,5 e de 17 a 21);
   - `caveShellMask`: na casca do teto, escurece só a **face interna** (`gl_FrontFacing`).
3. Dentro da máscara, o código reduz **só** a luz do sol (direcional), a luz do céu (hemisférica) e o reflexo do skybox (IBL), em até 95%. **Lanternas e o brilho da lava continuam acesos**, o que dá o clima de caverna iluminada por fogo.

As substituições são feitas com regex nos *chunks* do Three.js (`lights_fragment_begin`, `lights_fragment_maps`), validadas na versão **0.160.0** fixada no `importmap`. Se a versão mudar e os padrões não baterem (`caveShader = false`), entra um escurecimento alternativo: enquanto o robô está no túnel, a cena inteira escurece de forma suave.

---

## NPCs e animais

| Personagem | Kit | Animação | Comportamento |
|---|---|---|---|
| Raposa, castor, coelho | Cube Pets | `walk` | Andam pela Ilha 1 a 1,3 un/s; desviam da borda, obstáculos, lago, uns dos outros e **fogem do robô** quando ele chega a menos de 2 un. Têm corpo físico: o robô colide e pode subir neles |
| Zumbi | Graveyard | `idle` + balanço procedural | Fica em cima da lápide larga do cemitério |
| Vendedor (`character-h`) | Blocky Characters | `idle` | Ponto de interação (tecla E) |
| Funcionário | Mini loja | `idle` | Decoração dentro da loja |

Os modelos animados são clonados com `SkeletonUtils.clone` e normalizados por altura com `fit()`. Cada um ganha seu próprio `AnimationMixer`, atualizado no loop.

---

## Constantes de ajuste (tuning)

| Parâmetro | Valor | Onde |
|---|---|---|
| Velocidade de andar | `5` | `mx *= 5 / l` |
| Gravidade / queda máx. | `22` / `-12` | `vy - 22 * dt`, `Math.max(..., -12)` |
| Força do pulo | `8.5` | `vy = 8.5` |
| Coyote time | `0.12 s` | `coy = .12` |
| Degrau máximo | `0.6` | `sup()` |
| Raio do jogador | `0.5` | `m = c.r + .5` |
| Raio de coleta da moeda | `1.5` | `distanceTo(rp) < 1.5` |
| Distância para interagir | `3.4` | `near()` |
| Sensibilidade do mouse | `0.0016` | `yaw -= dx * .0016` |
| Limites do pitch | `-0.2` a `1.25` rad | `mousemove` |
| Zoom no jogo | `5.5` a `20` | `ctl.minDistance` / `maxDistance` |
| Altura de morte (vazio) | `-14` | `py < -14` |
| Altura de morte (lava) | `-0.3` dentro do `PIT` | `inPit(...) && py < -.3` |
| Moedas para vencer | `10` | `n >= 10`, `n == 10`, textos `/ 10` |
| Duração do balão | `9 s` | `t - tStart < 9` |
| Semente do mapa | `7` | `let seed = 7` |
| Escala dos blocos de chão | `1.85` | `KS` |
| Escala do robô | `1.9` | `robo.scale.setScalar(1.9)` |
| Velocidade dos animais | `1.3 un/s` | `s = 1.3 * dt` |
| Raios das ilhas | `11`, `20`, `8.4` | `island(...)` |

---

## Como personalizar

### Gerar outro mapa
Troque a semente: `let seed = 7;` → outro número. A posição dos blocos, da vegetação e das lápides muda, mas a estrutura das ilhas continua a mesma. O teto do túnel usa uma semente própria (`4242`), separada do resto do mapa.

### Adicionar um modelo de um kit
```js
// 1. na lista need:
['g', 'coffin'],
// 2. na cena:
put(mk('g', 'coffin'), B, -12, 0, 0, 2);
col(B, -12, 0, .8, 99);   // colisão (opcional)
```

### Adicionar um animal ou NPC animado
```js
const o = put(fit(mk('a', 'animal-fox'), 1.1), A, 2, 0, 2);
play(o, 'walk');   // nome da animação do GLB: 'idle', 'walk', 'run', 'eat', 'dance'...
```

### Mudar o número de moedas
O laço das plataformas (`for (let i = 0; i < 10; i++)`) cria uma moeda por plataforma. Se mudar a quantidade, troque também o `10` em `reset()`, na coleta, no `keydown` (tecla E) e nos textos. O ideal é criar uma constante como `const TOTAL = coins.length`.

### Trocar o personagem
Substitua `models/robo.glb` e ajuste `robo.scale.setScalar(1.9)` e `robo.rotation.y` em `reset()`.

### Usar as animações do robô
O `robo.glb` tem 32 animações (`idle`, `walk`, `jump`, `fall`, `die`...), mas o robô ainda **não usa nenhuma**. Como `mk()` já guarda as animações em `userData.an`, dá para reaproveitar o padrão do código:

```js
const rm = new T.AnimationMixer(robo); mixers.push(rm);
const act = n => rm.clipAction(T.AnimationClip.findByName(robo.userData.an, n));
const A_IDLE = act('idle'), A_WALK = act('walk'), A_JUMP = act('jump');
A_IDLE.play();
// no loop: alternar com fadeIn/fadeOut conforme sp (velocidade) e gd (no chão)
```

---

## Solução de problemas

| Sintoma | Causa provável | Solução |
|---|---|---|
| Tela branca, erro de CORS / "Failed to load module" | Aberto via `file://` | Use um servidor HTTP |
| Botão fica em **"Carregando..."** muito tempo | Muitos `.glb` carregando ou conexão lenta com o CDN | Aguarde; veja a aba *Network* |
| `Modelo não encontrado: assets/...glb` no console | Arquivo ausente ou renomeado | Confira o caminho; o objeto some, mas o jogo continua |
| Modelos sem cor | Pasta `Textures/` do kit ausente | Restaure a pasta junto ao `.glb` |
| O mouse não gira a câmera | Pointer lock não ativou (ex.: dentro de um iframe ou sem clique) | Clique na tela de pausa; abra a página direto no navegador |
| Câmera "pula" ao clicar | Tranco do pointer lock em alguns navegadores | Já filtrado no código; se persistir, aumente o limite de 150 ms |
| Caverna clara demais | Shader não foi injetado (versão diferente do Three.js) | Mantenha `three@0.160.0` no `importmap`; o escurecimento alternativo continua funcionando |
| Nada carrega offline | Three.js vem do CDN | Baixe o Three.js 0.160.0 e aponte o `importmap` para a cópia local |
| FPS baixo | Sombras, muitas luzes, ~1.000 objetos | Reduza `sun.shadow.mapSize`, desative `antialias`, diminua `setPixelRatio` ou a quantidade do `scatter` |

---

## Correções feitas

| Bug | Correção |
|---|---|
| O chão da Ilha 3 era criado **duas vezes**, com blocos sobrepostos (mais peso e *z-fighting*) | Removida a segunda chamada de `ground(C)` |
| O modelo `arrows` era baixado e nunca usado | Removido da lista `need` |
| Teclas ficavam "presas" ao trocar de janela (Alt+Tab) e o robô seguia andando sozinho | `keys.clear()` no evento `blur` |
| A tela **"Pausado"** não pausava: o robô continuava andando e podia cair na lava | A física do jogador só roda quando o jogo não está pausado (`paused()`) |
| Apertar **R** após vitória ou derrota reiniciava com o mouse solto, sem tela de pausa | `R` agora recaptura o mouse, como o botão "Jogar de novo" |

> Como o `rnd()` é sequencial, a remoção do `ground(C)` duplicado muda levemente a posição da vegetação da Ilha 3. O resto do mapa continua igual.

---

## Limitações conhecidas e melhorias possíveis

- **O robô não usa as animações** que o modelo já traz.
- **Total de moedas fixo** em vários lugares do código.
- **Assets não usados:** 278 dos 341 `.glb` em `assets/` não são carregados.
- **Sem áudio** (música, moeda, pulo, lava).
- **Sem suporte a toque ou gamepad.**
- **Dependência do CDN** do Three.js.
- **Arquivo único.** Separar em módulos (`assets.js`, `world.js`, `player.js`, `cave-shader.js`, `ui.js`) facilitaria a manutenção.
- **Colisões declaradas à mão** para boa parte dos objetos, separadas do visual. `colObj` já automatiza isso para alguns casos e pode ser estendido.

---

## Créditos dos assets

- **Modelos 3D** (`models/` e `assets/kit_*`): os nomes dos arquivos, as pastas `Textures/colormap.png` e a estrutura dos kits (Platformer, Cube Pets, Graveyard, Blocky Characters, Mini Forest e um kit de mini mercado) correspondem aos pacotes da **[Kenney](https://kenney.nl/)**, normalmente distribuídos sob **CC0**. Confirme a origem e a licença exatas antes de publicar.
- **Skybox** (`assets/skybox-day.png`) e **texturas** (`textures/*.png`): origem não informada no projeto. Preencha aqui a fonte e a licença.
- **Biblioteca:** [Three.js](https://github.com/mrdoob/three.js), licença MIT.
