# Guia de Design e Identidade Visual (Design System)

Este documento define as diretrizes estéticas, padrões visuais, estilos de componentes e especificações de interface para o **Chess**. O design foi concebido com uma abordagem premium, moderna e dinâmica, buscando reter o usuário através de interfaces refinadas, cores harmônicas e micro-animações envolventes que tornam o ato de jogar xadrez uma experiência fluida e visualmente estimulante.

---

## 1. Princípios de Design

1.  **Imersão e Foco**: O tabuleiro de xadrez é a peça central. A interface ao seu redor deve ser elegante e não intrusiva, mas rica em detalhes visuais e contraste.
2.  **Responsividade e Adaptabilidade**: Todas as telas devem se adaptar de smartphones compactos a monitores ultra-wide, mantendo o tabuleiro perfeitamente quadrado e legível.
3.  **Feedback Dinâmico**: Cada ação do usuário (seleção de peças, movimentos válidos, capturas, roque, xeque) deve ser acompanhada de uma resposta visual sutil, mas nítida.
4.  **Acessibilidade**: Contraste adequado em ambos os temas, indicação visual clara de movimentos (não dependendo exclusivamente de cores) e suporte para navegação por teclado na análise de partidas.

---

## 2. Tokens de Design (CSS Variables)

A aplicação utilizará variáveis CSS (`custom properties`) declaradas no `:root` para garantir facilidade de manutenção e suporte nativo a temas. Os esquemas de cores são baseados no formato **HSL** (Hue, Saturation, Lightness) para permitir variações suaves de opacidade e brilho.

### 2.1 Paleta de Cores (Tema Dark Premium - Padrão)
O tema principal será escuro, utilizando tons de cinza azulado profundo e detalhes em verde neon/esmeralda para simular um ambiente tecnológico e moderno.

```css
:root {
  /* Cores de Fundo (Backgrounds) */
  --bg-primary: hsl(220, 24%, 7%);       /* Fundo geral ultra-dark */
  --bg-secondary: hsl(222, 20%, 11%);    /* Painéis, modais, caixas secundárias */
  --bg-tertiary: hsl(222, 16%, 16%);     /* Elementos de hover e cartões de peças */
  
  /* Cores de Texto */
  --text-primary: hsl(210, 40%, 98%);    /* Texto principal de alto contraste */
  --text-secondary: hsl(215, 20%, 65%);  /* Legendas, metadados e marcadores */
  --text-muted: hsl(215, 12%, 40%);      /* Notações antigas, textos desativados */

  /* Cores de Destaque (Accent Colors) */
  --accent-primary: hsl(150, 84%, 42%);  /* Verde esmeralda vivo (botões de ação, vitórias) */
  --accent-hover: hsl(150, 84%, 35%);    /* Verde esmeralda escurecido */
  --accent-glow: hsla(150, 84%, 42%, 0.15); /* Sombra difusa de brilho */

  /* Cores de Status */
  --color-danger: hsl(354, 70%, 54%);    /* Vermelho para derrotas, tempo esgotando, xeque */
  --color-warning: hsl(45, 90%, 50%);    /* Amarelo/Dourado para xeque, empates */
  --color-info: hsl(200, 80%, 50%);       /* Azul para informações do robô/ajuda */

  /* Tabuleiro Clássico (Valores padrão) */
  --board-light: hsl(35, 30%, 88%);      /* Casas claras */
  --board-dark: hsl(35, 20%, 45%);       /* Casas escuras */
  --board-selected: hsla(190, 80%, 50%, 0.5); /* Casa selecionada */
  --board-highlight: hsla(150, 80%, 45%, 0.4); /* Casas de destino válidas */
  --board-last-move: hsla(45, 90%, 50%, 0.3); /* Destaque do último movimento */
  --board-king-check: hsla(354, 70%, 54%, 0.5); /* Destaque de Rei em Xeque */

  /* Bordas e Sombras */
  --border-color: hsl(222, 16%, 22%);
  --shadow-sm: 0 2px 8px rgba(0, 0, 0, 0.4);
  --shadow-lg: 0 10px 30px rgba(0, 0, 0, 0.6);
  --radius-sm: 6px;
  --radius-md: 12px;
  --radius-lg: 20px;
  
  /* Transições padrão */
  --transition-fast: 0.15s ease;
  --transition-normal: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
```

---

## 3. Tipografia

A tipografia deve transmitir sofisticação e clareza. Utilizaremos duas fontes principais do Google Fonts:
*   **Outfit** (Sans-Serif): Para títulos, placares, botões grandes e cabeçalhos de seções. Traz um visual geométrico moderno e limpo.
*   **Inter** (Sans-Serif): Para textos corridos, notações de xadrez, tabelas de estatísticas e descrições. É altamente legível em tamanhos reduzidos.

### 3.1 Escala Tipográfica
*   `h1` (Títulos Principais): `2.5rem` (40px) | Weight: 700 (Bold) | Font: Outfit
*   `h2` (Títulos de Seção): `1.75rem` (28px) | Weight: 600 (Semi-Bold) | Font: Outfit
*   `h3` (Subtítulos/Cartões): `1.25rem` (20px) | Weight: 600 (Semi-Bold) | Font: Outfit
*   `body` (Textos gerais): `1rem` (16px) | Weight: 400 (Regular) | Font: Inter
*   `caption` / `notation` (Notação PGN e cronômetro): `0.875rem` (14px) | Weight: 500 (Medium) | Font: Inter / Monospace (para tempos de cronômetro).

---

## 4. Grid, Layout e Responsividade

A interface adota um layout adaptável que se divide em três resoluções de referência:

### 4.1 Mobile (até 768px)
*   O tabuleiro ocupa `100vw` menos as margens laterais básicas (cerca de 16px de cada lado).
*   Os painéis de informação (cronômetro, nomes dos jogadores) ficam posicionados **acima e abaixo** do tabuleiro.
*   A barra de lances e botões de ação secundária ficam abaixo do tabuleiro, organizados em abas ou sanfonas retráteis.
*   O menu principal é condensado em uma barra de navegação inferior estilo aplicativo móvel (Home/Jogar, Aprender, Perfil, Personalizar).

### 4.2 Tablet (769px a 1024px)
*   Layout de coluna dupla compacta: Tabuleiro à esquerda (ou centralizado), painel de jogo (lances, cronômetros, controles) à direita.
*   Barra lateral de navegação colapsada exibindo apenas ícones.

### 4.3 Desktop (acima de 1025px)
*   Visualização em tela dividida (Split-screen) simétrica:
    *   **Coluna da Esquerda/Central (60-65%):** Tabuleiro de xadrez em destaque com moldura flutuante, informações dos jogadores integradas (foto, nome, relógio de tempo com efeito neon).
    *   **Coluna da Direita (35-40%):** Painel de controle da partida. Contém abas para:
        *   Lista de lances (Notação PGN formatada em grade de duas colunas, destacando o lance ativo).
        *   Chat / Logs da Engine (com gráfico de barra de avaliação em tempo real).
        *   Controles de navegação (Primeiro lance, Voltar, Replay Automático, Avançar, Último lance).
*   Menu de navegação lateral fixo à esquerda, com transições suaves no hover.

---

## 5. Catálogo de Temas Disponíveis

O usuário poderá customizar sua experiência na aba **Personalizar**. O sistema sincronizará as seguintes combinações:

### 5.1 Temas de Tabuleiro
1.  **Clássico (Woodland)**: 
    *   Casas claras: Maple Wood (`hsl(36, 44%, 81%)`)
    *   Casas escuras: Walnut Wood (`hsl(27, 33%, 37%)`)
    *   Textura: Grão de madeira suave de baixa opacidade.
2.  **Moderno (Cyber Neon)**:
    *   Casas claras: Dark Slate Gray (`hsl(220, 20%, 20%)`)
    *   Casas escuras: Deep Space Blue (`hsl(222, 28%, 10%)`)
    *   Bordas e linhas de grade: Linhas finas em ciano neon (`hsl(180, 100%, 50%)`) ou roxo cyberpunk (`hsl(280, 100%, 60%)`).
3.  **Torneio (Championship)**:
    *   Casas claras: Buff Cream (`hsl(46, 52%, 88%)`)
    *   Casas escuras: Olive Green (`hsl(120, 18%, 38%)`)
    *   Estilo fosco clássico da FIDE.
4.  **Minimalista (Iceberg)**:
    *   Casas claras: Pure Off-White (`hsl(210, 20%, 96%)`)
    *   Casas escuras: Glacier Gray-Blue (`hsl(210, 18%, 68%)`)
    *   Estética limpa, sem bordas marcadas.

### 5.2 Estilos de Peças
1.  **Classic (Staunton)**: Peças vetorizadas tradicionais com alto nível de detalhe e sombreamento suave.
2.  **Neo**: Peças minimalistas e estilizadas, com formas geométricas limpas e contornos marcados.
3.  **Alpha**: Peças de xadrez bidimensionais chapadas, otimizadas para leitura rápida (comum em plataformas de torneio).
4.  **Glass (Vidro Cyber)**: Peças com efeito translúcido (vidro jateado). As brancas possuem brilho interno azulado e as pretas possuem brilho avermelhado.

---

## 6. Micro-animações e Elementos Interativos

Para garantir o dinamismo visual exigido, as seguintes animações CSS e transições JS serão aplicadas:

*   **Movimentação de Peças**: A transição das peças de uma casa para outra usará `transform: translate3d()` com duração de `200ms` e curva de aceleração suave (`cubic-bezier(0.25, 1, 0.5, 1)`). Se houver captura, a peça capturada esmaece suavemente (`opacity: 0`) e reduz de escala (`scale(0.8)`) enquanto se desloca para a área de peças capturadas.
*   **Indicação de Casas Válidas**: Ao clicar/tocar em uma peça, as casas para onde ela pode se mover exibem um círculo centralizado semitransparente (`hsla(150, 84%, 42%, 0.3)`). Caso a casa válida contenha uma peça adversária que possa ser capturada, o círculo se torna um anel fino que contorna toda a casa de destino.
*   **Efeito de Xeque**: O rei sob ataque emitirá uma pulsação em vermelho neon em sua respectiva casa. A animação consiste em um anel vermelho se expandindo a partir do centro da casa do Rei, repetido 3 vezes (`keyframes pulse-red`).
*   **Alerta de Tempo Crítico**: Quando o relógio de um jogador atingir menos de 20% do tempo inicial (ou menos de 1 minuto em controles maiores), a borda do cronômetro começará a pulsar suavemente em vermelho (`var(--color-danger)`), e os dígitos piscarão em vermelho no ritmo dos segundos.
*   **Rotação do Tabuleiro (1v1 Local)**: Quando ativada a rotação automática, ao final do turno (após o clique e registro da jogada), o tabuleiro inteiro sofrerá uma rotação em 3D de 180 graus (`transform: rotate(180deg)`). O tempo de rotação será de `600ms` com uma curva suave, e as peças sofrerão uma rotação inversa paralela para que as figuras não fiquem de ponta-cabeça na perspectiva do jogador atual.

---

## 7. Mockups de Componentes e Telas

### 7.1 Tela Inicial (Menu "Jogar")
Exibe uma apresentação premium. O fundo possui uma simulação em 3D ou arte abstrata de um tabuleiro de xadrez desfocado (Glassmorphic design).
*   **Botão "Contra o Robô"**: Cartão grande interativo com efeito de hover que amplia sua escala em 1.02x, exibindo um ícone futurista de ciborgue e uma barra de seleção rápida de dificuldade (1 a 5) com pequenos indicadores LED.
*   **Botão "1v1 Local"**: Cartão simétrico com ícone de dois jogadores (espada/duelo ou duas silhuetas de reis de xadrez). Apresenta a chave seletora para "Rotação Automática do Tabuleiro" diretamente na pré-configuração.

### 7.2 Painel de Partida (Em Jogo)
*   **Cronômetros**: Dois displays digitais grandes com fonte mono-espaçada. O relógio ativo é aceso com luz de fundo sutil (efeito de neon correspondente à cor das peças, azul para brancas, laranja/vermelho para pretas).
*   **Lista de Capturas**: Abaixo/Acima de cada cronômetro, uma linha horizontal com versões reduzidas e cinzentas das peças capturadas, acompanhada de um indicador matemático de vantagem de material (ex: `+3`).

### 7.3 Painel de Histórico e Replay
*   Barra de progresso interativa baseada no número total de lances. O usuário pode clicar em qualquer ponto da barra para pular para aquela posição do jogo.
*   Botões de controle de mídia estilo Player de Vídeo:
    *   `[|<]` Ir para o Início
    *   `[ < ]` Voltar um lance
    *   `[ ▶ ]` Replay Automático / `[ ⏸ ]` Pausar Replay
    *   `[ > ]` Avançar um lance
    *   `[>|]` Ir para o Fim
*   Chave seletora de velocidade do Replay:
    *   *Realista* (respeita os tempos originais salvos por lance).
    *   *Acelerado* (respeita a proporção de tempos, mas limitada ao teto de 2 segundos por lance para agilizar).

### 7.4 Página de Perfil & Estatísticas
*   **Cards de Estatísticas**: Grades de informações com visualização em formato de roleta ou cartões minimalistas flutuantes.
*   **Gráficos**: Uso de barras horizontais empilhadas para Vitórias/Empates/Derrotas (Verde/Cinza/Vermelho), mostrando os percentuais de forma visualmente atraente.
*   **Botão de Exportação**: Um botão flutuante estilizado no canto do perfil com ícone de download, abrindo um submenu contendo: "Exportar para PNG", "Exportar Estatísticas (JSON)", "Copiar para Área de Transferência" e "Ver Estatísticas Avançadas (Externo)".
