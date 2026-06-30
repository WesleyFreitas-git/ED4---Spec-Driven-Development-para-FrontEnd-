# Especificação de Funcionalidades (Specs)

Este documento descreve detalhadamente os requisitos funcionais, arquitetura de software, bibliotecas de terceiros e o plano de prioridades de implementação do **Chess**. A arquitetura segue os princípios de **Clean Architecture** e diretrizes de desenvolvimento do [AGENTS.md](file:///home/wesley/Estudos/Programação web/projeto-ed4/AGENTS.md).

---

## 1. Bibliotecas e Stack Tecnológica Recomendada

Para garantir a eficiência e manter o isolamento de infraestrutura exigido pelo Clean Architecture, as seguintes bibliotecas serão adotadas:

*   **Motor de Regras de Xadrez**: `chess.js` (Versão estável). Responsável por manter o estado lógico da partida, calcular movimentos legais, detectar xeques, empates e mates. A engine de IA **nunca** fará validação de regras.
*   **Engine de IA**: `stockfish.js` (compilado em WebAssembly). Executada localmente no navegador por meio de um **Web Worker** para evitar o travamento da interface.
*   **Persistência Client-Side**: `Dexie.js` (uma abstração minimalista e baseada em Promises para IndexedDB) para armazenamento robusto offline-first de partidas e dados de perfis.
*   **Tecnologia de Interface**: HTML5 semântico, TypeScript e JavaScript (ES6+), estilizado com Vanilla CSS utilizando propriedades customizadas (`custom properties`) para temas.

---

## 2. Especificação de Funcionalidades

### 2.1 Tela Inicial
A interface do usuário é iniciada na aba **Jogar**, contendo duas opções primárias claramente visíveis:
1.  **Contra o Robô**: Partida individual contra o motor Stockfish local.
2.  **1v1 Local**: Partida física compartilhada entre dois jogadores no mesmo dispositivo.

### 2.2 Motor de Inteligência Artificial (vs Robô)
*   **Comunicação**: O frontend comunica-se com a engine Stockfish WASM carregada via Web Worker através do protocolo padronizado **UCI (Universal Chess Interface)**.
*   **Níveis de Dificuldade**: São disponibilizados 5 níveis de dificuldade pré-jogo. A força de busca da IA é modulada aplicando os comandos UCI antes do início da partida:
    *   **Nível 1 (Muito Fácil)**: Skill Level = 0 | Depth = 1 | Busca máx. = 50ms | Elo aproximado ~800.
    *   **Nível 2 (Fácil)**: Skill Level = 5 | Depth = 3 | Busca máx. = 150ms | Elo aproximado ~1100.
    *   **Nível 3 (Médio)**: Skill Level = 10 | Depth = 6 | Busca máx. = 400ms | Elo aproximado ~1500.
    *   **Nível 4 (Difícil)**: Skill Level = 15 | Depth = 12 | Busca máx. = 1000ms | Elo aproximado ~1900.
    *   **Nível 5 (Muito Difícil)**: Skill Level = 20 | Depth = 20 | Busca máx. = 3000ms | Elo aproximado ~2500+.
*   **Escolha de Cor**: Antes de iniciar, o usuário seleciona se deseja jogar de Brancas, Pretas ou Aleatório (resolvido por sorteio `Math.random()` na inicialização).

### 2.3 Controle de Tempo Real
*   **Modos Disponíveis**: Sem tempo (ilimitado), 1 min, 3 min, 5 min, 10 min e 30 min.
*   **Precisão**: Os cronômetros utilizam o tempo do sistema real via `performance.now()` para atualizar o display dinamicamente, evitando desvios decorrentes do loop do JavaScript.
*   **Alternância de Turno**: O relógio ativo é decrementado. Ao realizar o lance, o tempo restante em milissegundos é salvo no registro da partida e a contagem do jogador é congelada, iniciando imediatamente a contagem do oponente.
*   **Fim de Tempo**: Atingir zero segundos encerra a partida instantaneamente, registrando a derrota por tempo esgotado.

### 2.4 Modo 1v1 Local (Duelo no mesmo aparelho)
*   **Configuração**: O usuário define as cores de cada jogador ou sorteia de forma aleatória, além de estipular o controle de tempo da partida.
*   **Rotação Automática**: Chave liga/desliga para habilitar a rotação automática do tabuleiro em 180 graus ao fim de cada turno, focando sempre na perspectiva do jogador ativo. O CSS deve inverter as casas do tabuleiro enquanto inverte individualmente as peças para mantê-las legíveis na vertical.

### 2.5 Aba "Aprender"
Central informativa e interativa contendo:
*   **Movimento das Peças**: Explicação didática ilustrada do Peão (e sua promoção), Cavalo (e o pulo), Torre, Bispo, Rainha e Rei.
*   **Lances Especiais**: Guias gráficos demonstrativos sobre o Roque (Menor e Maior), En Passant, Xeque e Xeque-Mate.
*   **Regras de Empates**: Critérios regulamentados como Afogamento (Stalemate), Insuficiência de Material, Tríplice Repetição e Regra dos 50 lances.

### 2.6 Histórico e Análise de Partidas
*   O usuário pode ler e revisar todas as partidas concluídas.
*   **Navegação nos Lances**: O usuário pode avançar e retroceder lances usando tanto botões visuais na tela quanto as setas direcionais do teclado (`ArrowRight` para avançar, `ArrowLeft` para retroceder, `ArrowUp` para o início e `ArrowDown` para a posição atual final). A notação PGN e a representação gráfica do tabuleiro se mantêm perfeitamente sincronizadas.

### 2.7 Replay Automático com Tempo Real
*   A tela de análise inclui uma opção de "Replay Automático".
*   Ao ser acionado, o replay reproduz os lances da partida de maneira autônoma.
*   **Modo de Tempo Original**: O tempo gasto entre cada jogada simulada é idêntico ao tempo que os jogadores demoraram para raciocinar durante a partida real, calculado a partir da diferença dos cronômetros registrada em cada lance no banco de dados local.

### 2.8 Perfil do Usuário e Oponente Local
*   **Perfil Principal**: Permite a edição do nome de usuário, upload de foto e personalização estética.
*   **Oponente Local**: Aba para parametrizar as informações do segundo jogador local (utilizado no 1v1 local). Por padrão, inicializa com o nome "Oponente" e sem foto de avatar.
*   **Estatísticas Consolidadas**:
    *   Exibe o total de vitórias, derrotas, empates e a média de lances por partida.
    *   Filtros dinâmicos por intervalo de datas (Período) e tipo de oponente (VS Engine, 1v1 Local, ou VS Engine + 1v1 Local).
    *   **Duas Fórmulas de Percentual**:
        1.  *Inclusivo*: Computa a taxa de vitória dividindo as vitórias sobre o total geral de jogos (`Vitórias / (Vitórias + Derrotas + Empates)`).
        2.  *Decisivo*: Desconsidera empates, avaliando apenas a eficiência em resultados terminados (`Vitórias / (Vitórias + Derrotas)`).
*   **Exportação**: Botões para baixar o histórico de jogos em PGN, dados estatísticos estruturados em arquivo JSON ou copiar um resumo textual formatado em Markdown para a área de transferência.

### 2.9 Integração de Estatísticas Avançadas Externas
*   Fornece o botão **"Ver estatísticas avançadas"** no Perfil.
*   Ao ser acionado, o usuário visualiza uma caixa de diálogo alertando sobre a abertura do serviço de análise parceiro (como Lichess API `/api/import`) e é redirecionado em nova aba.
*   Os PGNs das partidas filtradas são empacotados para permitir a importação imediata via HTTP POST, ou salvos em arquivo unificado para importação manual assistida caso o serviço mude a API.
*   Isso concede acesso a métricas robustas adicionais, como: análise de imprecisões e erros, desempenho de taxa de sucesso por abertura, dispersão de resultados por cor e curvas históricas de evolução.

---

## 3. Prioridades de Implementação (Roadmap)

Recomenda-se implementar a aplicação na seguinte ordem cronológica para garantir estabilidade e testes eficazes:

1.  **Sprint 1: Núcleo de Domínio e Validação**
    *   Criar o `ChessRuleAdapter` usando `chess.js`.
    *   Configurar a suíte de testes unitários para validar movimentos básicos e especiais (Roque, Promocão, En Passant) em conformidade com o TDD do [AGENTS.md](file:///home/wesley/Estudos/Programação web/projeto-ed4/AGENTS.md).
2.  **Sprint 2: Persistência Local e Perfil**
    *   Instanciar o banco IndexedDB (via Dexie.js).
    *   Implementar persistência de Perfis (Jogador + Oponente) e as tabelas de partidas.
    *   Criar a lógica e validações de upload e compressão de imagens em WebP/Base64.
3.  **Sprint 3: UI do Tabuleiro e Relógios**
    *   Desenvolver o componente visual do Tabuleiro e suporte para interação por arraste.
    *   Implementar a lógica de tempo preciso usando `performance.now()`.
4.  **Sprint 4: Modos de Jogo (1v1 Local e Robô)**
    *   Finalizar modo 1v1 Local com animação e rotação de tabuleiro em CSS/JS.
    *   Integrar o Web Worker do Stockfish WASM com suporte aos 5 níveis de dificuldade.
5.  **Sprint 5: Histórico, Análise e Replay**
    *   Criar lista de histórico de partidas com navegação no teclado.
    *   Desenvolver a funcionalidade de Replay Automático realista baseado em timestamps.
6.  **Sprint 6: Aba Aprender, Estatísticas Avançadas e Polimento**
    *   Criar aba Aprender com cards didáticos explicativos.
    *   Implementar painel de estatísticas de duas fórmulas e exportação JSON/PGN.
    *   Integrar botão de análise avançada externa e finalização de layout.
