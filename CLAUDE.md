# ChessMobile — Contexto do Projeto

## Leitura Prévia Obrigatória

Antes de executar qualquer tarefa neste projeto, ler primeiro:

1. O `CLAUDE.md` global (`~/.claude/CLAUDE.md` — cópia de `~/workspace/claude-md/CLAUDE.md`, sincronizada via `install.py`).
2. As memórias relevantes para a tarefa em questão.
3. As regras universais já estabelecidas globalmente (skill `unity-android` cobre TDD, URP, IL2CPP ARM64 e padrões sem singletons).

Este CLAUDE.md complementa/especializa o global — não o substitui.

---

## Visão Geral

Jogo de Xadrez para Android desenvolvido com Unity 6 LTS em C#.
Plataforma alvo: Android (API 21+, arq. ARM64).
Modalidades: Jogador vs IA e Jogador vs Jogador (local).

## Stack

- Unity 6 (6000.x LTS)
- C# (sem assets externos pagos)
- Android target: API 21 mínimo, API 34 target
- IA: Algoritmo Minimax com poda Alpha-Beta (implementação própria)

## Arquitetura de Scripts

```
Assets/
  Scripts/
    Core/                    → Lógica pura de xadrez (sem dependência de Unity UI)
      Board.cs               → Matriz 8x8, estado das peças
      Piece.cs               → Representação de peça (tipo, cor, posição)
      Move.cs                → Estrutura de movimento (origem, destino, flags)
      MoveGenerator.cs       → Geração de movimentos legais por peça
      MoveValidator.cs       → Validação de xeque, xeque-mate, afogamento
      GameManager.cs         → Máquina de estados do jogo (Idle, Playing, Paused, GameOver)
      GameState.cs           → Snapshot do estado atual (para undo/redo e IA)
      FEN.cs                 → Serialização/deserialização FEN (debug e save)
    AI/
      MinimaxAI.cs           → Algoritmo Minimax com poda Alpha-Beta
      Evaluator.cs           → Função de avaliação do tabuleiro (material + posição)
      OpeningBook.cs         → Tabela de aberturas básica (opcional)
    Pieces/                  → ScriptableObjects de configuração por peça
      PieceData.cs           → SO base: sprite, valor material, tipo
    UI/
      BoardRenderer.cs       → Renderização visual do tabuleiro e peças
      SquareHighlight.cs     → Highlight de casa selecionada e movimentos válidos
      HUDController.cs       → Relógio, jogador ativo, histórico de lances
      GameOverPanel.cs       → Tela de resultado (xeque-mate, empate, desistência)
      PausePanel.cs          → Menu de pausa
      PromotionPanel.cs      → Seleção de peça na promoção de peão
    Input/
      InputHandler.cs        → Abstração de input (touch + mouse para debug)
      SquarePicker.cs        → Conversão de toque em coordenada de casa (arquivo, rank)
    Audio/
      AudioManager.cs        → Gerenciador de sons (movimento, captura, xeque, fim de jogo)
    Save/
      SaveManager.cs         → Persistência de partida em andamento (PlayerPrefs / JSON)
```

## Convenções de Código

- Namespaces: `ChessMobile.Core`, `ChessMobile.AI`, `ChessMobile.UI`, etc.
- Sem singletons estáticos → usar referências diretas ou eventos Unity
- Eventos: usar `UnityEvent` ou `C# Action`, não delegates custom
- Coordenadas internas: índice 0–63 (rank * 8 + file), conversão visual no `BoardRenderer`
- Enums centralizados em `Core/Enums.cs`: `PieceType`, `PieceColor`, `GamePhase`, `MoveFlag`
- Comentários em português
- Criar testes utilizando TDD (Unity Test Framework — modo Edit Mode para lógica pura)

## Regras de Xadrez a Implementar

- [ ] Movimentos básicos de cada peça (rei, rainha, torre, bispo, cavalo, peão)
- [ ] Roque (curto e longo), com validação de casas atacadas
- [ ] En passant
- [ ] Promoção de peão (painel de seleção)
- [ ] Detecção de xeque
- [ ] Detecção de xeque-mate
- [ ] Detecção de empate (afogamento, regra dos 50 lances, repetição tripla, material insuficiente)

## Estado Atual

[Atualize aqui a cada sessão]

- [ ] Board 8x8 base
- [ ] ScriptableObjects das peças
- [ ] Renderização do tabuleiro e peças
- [ ] Geração de movimentos legais
- [ ] Validação de xeque / xeque-mate
- [ ] En passant e roque
- [ ] Promoção de peão
- [ ] Input touch + seleção de casa
- [ ] Highlight de movimentos válidos
- [ ] IA Minimax (profundidade 3)
- [ ] HUD (relógio, histórico)
- [ ] Telas de GameOver e Pause
- [ ] Sons
- [ ] Save/Load de partida
- [ ] Build Android

## Comandos Úteis

- Build Android: File → Build Settings → Android → Build
- Testar no editor: Play com simulação de tela mobile (Device Simulator)
- Rodar testes: Window → General → Test Runner → Edit Mode
- Debug FEN: imprimir `FEN.Serialize(gameState)` no Console para inspecionar estado do tabuleiro

