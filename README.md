# Cidade FPS — Exploração

Jogo de **exploração em primeira pessoa** (FPS), feito com motor *raycasting* estilo Wolfenstein 3D, otimizado para rodar no navegador do celular. **Sem inimigos e sem combates** — o foco é explorar a cidade.

## Como jogar

1. Abra o `index.html` no navegador (ou-access via GitHub Pages)
2. Toque em **EXPLORAR**

### Controles (celular)
- **Joystick virtual (metade esquerda da tela):** andar para frente, trás, lateral
- **Arraste (metade direita da tela):** olhar ao redor

### Controles (desktop)
- **W/S** ou **↑/↓:** andar
- **A/D:** lateral
- **Q/E** ou **←/→:** girar a visão
- **Mouse arrastado:** olhar ao redor

## Zonas da cidade

| Zona | Ambiente |
|------|----------|
| **Downtown** | Quarteirões de prédios de tijolo e concreto, ruas de asfalto |
| **Subúrbios** | Casas de madeira com sebes nos jardins |
| **Industrial** | Galpões de metal e ferrugem |
| **Beira-mar** | Areia, quiosques e o mar |

O HUD mostra o nome da zona ao entrar em cada área, um **minimapa** no canto e o **percentual de exploração** do mapa.

## Texturas

- Texturas *pixel art* geradas pelo próprio código (funciona offline).
- O motor tenta carregar texturas públicas do repositório de exemplos do three.js e mantém as procédurais como *fallback*.
- Para usar packs **CC0** (Kenney, OpenGameArt, Poly Haven), substitua os geradores em `genTexture()`.

## Tecnologia

- HTML5 Canvas 2D + raycasting (DDA), JavaScript puro, sem dependências
- Render em baixa resolução (~400p) escalado com `image-rendering: pixelated` para performance no mobile
- Sombreamento de paredes por distância com texturas pré-sombreadas
- PWA manifest para instalação na tela do celular

## Rodar

Basta abrir `index.html` no navegador. Para uso no celular, hostar em GitHub Pages ou qualquer hosting estático.
