# HEVILA

Tetris em estilo desenhado à mão, com som, música, explosões e tremor de tela. Funciona no computador e no celular, e pode ser instalado como app.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | o jogo inteiro |
| `manifest.webmanifest` | permite instalar como app no celular |
| `sw.js` | deixa o jogo funcionar offline |
| `icon-192.png`, `icon-512.png` | ícone do app |

Envie todos para a raiz do repositório.

## Controles no celular

**Gestos no tabuleiro**

- arrastar para os lados: move a peça (segue o dedo, casa a casa)
- toque rápido: gira
- arrastar devagar para baixo: desce aos poucos
- deslizar rápido para baixo: queda livre
- deslizar para cima: guarda a peça

**Botões** (no alcance dos polegares)

- polegar esquerdo: ◀ ▶ e ▼ (segurar repete o movimento)
- centro: guardar e ↺ (girar ao contrário)
- polegar direito: ⟳ girar e ⤓ queda
- tocar no quadro "guardar" também guarda a peça

O botão ❚❚ abre o menu: continuar, som, vibração e recomeçar. O jogo pausa sozinho quando você sai do app ou recebe uma ligação, e a tela não apaga enquanto você joga.

## Controles no computador

| Tecla | Ação |
|---|---|
| ← → | mover |
| ↑ ou X | girar |
| Z | girar ao contrário |
| ↓ | descer mais rápido |
| Espaço | queda livre |
| C ou Shift | guardar peça |
| P ou Esc | pausa |
| M | liga/desliga o som |

## Pontuação

- 1, 2, 3 ou 4 linhas: 100, 300, 500 ou 800 × nível
- Tetris seguido de outro Tetris: bônus de 50%
- Combo (linhas em jogadas consecutivas): 50 × combo × nível
- A cada 10 linhas o nível sobe, as peças caem mais rápido e a música acelera
- O recorde fica salvo no aparelho

## Publicar no GitHub Pages

1. Crie um repositório e envie os arquivos acima.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. O jogo fica disponível em `https://SEU-USUARIO.github.io/NOME-DO-REPO/`.

## Instalar no celular

- **Android (Chrome):** abra o link, menu ⋮ → *Instalar app* ou *Adicionar à tela inicial*.
- **iPhone (Safari):** abra o link, botão Compartilhar → *Adicionar à Tela de Início*.

Instalado, o jogo abre em tela cheia e funciona sem internet.

Ao publicar uma versão nova, troque `hevila-v2` em `sw.js` por outro nome (por exemplo `hevila-v3`) para os celulares baixarem a atualização.

## Observações

- No iPhone a vibração não funciona (o Safari não permite), e o som só toca com o botão de silencioso desligado.
- Imagem opcional: se existir `hevila.png` na mesma pasta, ela aparece no círculo do painel esquerdo, na versão para computador.

## Créditos

- Música: Korobeiniki, canção folclórica russa (domínio público), sintetizada com Web Audio API.
- Fontes: Gochi Hand e Patrick Hand (Google Fonts).
- Nenhum arquivo de áudio: todo o som é gerado no navegador.
