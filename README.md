<div align="center">

# ⚡ RiftOS

**Tactical League of Legends Desktop OS — Todas as Rotas (Top, Jungle, Mid, ADC & Suporte)**

[![Latest Release](https://img.shields.io/github/v/release/dedsecker/riftos?style=for-the-badge&color=0ac8b9&labelColor=070b14)](https://github.com/dedsecker/riftos/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-c89b3c?style=for-the-badge&labelColor=070b14)](https://github.com/dedsecker/riftos/releases/latest)
[![Vanguard Safe](https://img.shields.io/badge/Vanguard-100%25%20Safe-10b981?style=for-the-badge&labelColor=070b14)](#segurança--vanguard)

[**⬇️ Baixar RiftOS Setup (Windows x64)**](https://github.com/dedsecker/riftos/releases/latest)

</div>

---

## ✨ Funcionalidades Principais (v5.0.0 — Edição Universal)

- **🧼 Edição Universal Limpa + Sessão Persistente** — O instalador sai 100% zerado para qualquer usuário final (sem contas, pool ou caminhos pré-carregados). Inclui botões de 1 clique **"Importar Logada no LoL"** e **"+ Fresh / Anti-Stress (Logada)"**, além de persistência completa do **Live Draft Coach** (mesmo ao entrar em partida), filtros, modelos Gemini e status de validação das chaves.
- **🔎 Escala Nativa do App & Overlay (`A-` / `A+`)** — Ajuste de zoom/fonte global no topo do app e nas Configurações, mais zoom nativo do Electron (`webFrame.setZoomFactor`) funcionando de verdade no Overlay in-game.
- **🏆 Builds Ao Vivo `MonoChamp (1-Trick)` & `Pro Players` (`173+ Campeões × 5 Rotas`)** — Além de **Meta Atual**, **Maior WR** e **Off-Meta**, agora busca dados reais verificados de **MonoChampions** (`Lolalytics tier=1trick`) e **Pro Players** (`ProBuilds.net` + feed de partidas recentes de pros com KDA, time, runas, feitiços e itens).
- **🌳 Jungle Command Estilo RiftKit + YouTube Clears (`< 2:55`) + Tracker 30s** — Mapa oficial **`map11.png`** com ferramentas de desenho, wards e pins de perigo; buscador automático no **YouTube** de clears do patch atual (`Start Red` / `Start Blue` / `Mais Rápido`); tempos calibrados para chegar antes do **Aronguejo (`2:55`)**; **Smite corrigido (`600 / 1000 / 1400`)**; e **Tracker sincronizado no Overlay** com alerta piscante + som **30s antes** de cada campo nascer!
- **🎯 Arena de Treino Estilo LoLDodgeGame** — Modos **Skillshot + Dodge**, **Dodge Only (AoE)**, **Kite** e **Smite Contest (`600/1000/1400`)** com movimentação fiel por **clique direito** (animação verde do LoL), **`S`** (Stop), **`Q`** (skillshot no cursor) e **`F/D`** (Flash).
- **🛠️ Simulador do Arsenal, Loja do LoL & Overlay Fixado** — Simule ouro total, atributos somados e stats do campeão do **Lv 1 ao 18**; filtre itens como na loja do LoL; **importe o arsenal direto na loja do LoL** (via LCU + `Recommended/*.json`); e **fixe o arsenal no Overlay** com checkmarks `✓` de itens já comprados!
- **🏅 Rift Scout · Elos de Seasons Anteriores Automáticos** — Consulta automática de histórico de seasons anteriores no **OP.GG** (`S2025`, `S2024`, etc.), além de **Jogo Ao Vivo (`Spectator-V5`)**, **Timeline Match-V5** (ouro minuto a minuto e mapa de eventos), radar **GPI** e tags táticas.
- **🧩 Ícones Oficiais de Fragmentos de Runas & Filtros Avançados** — Shards circulares oficiais da CommunityDragon, filtros na **Análise Estatística** (Campeão, Rota, Resultado, Tag) e **Codex (`Itens & Runas`)** com guias para todas as 5 rotas.
- **📰 Patch Notes Oficial Corrigido** — Busca automática atualizada para o novo formato de URLs oficiais da Riot (`league-of-legends-patch-XX-YY-notes`), com opção de resumo via IA e feedback tátil em todos os botões.
- **🔄 Atualização Automática & Executável Blindado** — Verifica novas releases no GitHub automaticamente, baixa com barra de progresso e instala com 1 clique. Build de produção sem sourcemaps e bundle Electron minificado (`-42%`).
- **🎯 Live Draft Coach (5 Rotas)** — Conecta automaticamente no Champ Select via LCU, detecta sua rota real, mantém a seleção salva ao iniciar a partida, exibe resumos completos sem corte e abre o **path de construção** de qualquer item ao clicar.
- **🤖 Inteligência Artificial Integrada (Google Gemini)** — Analise drafts, gere builds situacionais (4ª trilha da partida) e receba dicas ao vivo com fidelidade estrita ao modelo escolhido.
- **🪟 Overlay Transparente In-Game em 4 Abas (`Tático`, `Arsenal`, `Campos`, `Scout`)** — HUD `Always-on-Top` sobre a **Live Client Data API (`2999`)**, com atalhos **`Ctrl+Shift+O`** (mostrar/ocultar) e **`Ctrl+Shift+L`** (travar/destravar cliques).
- **🛡️ Session Profile Switcher & Command Center Anti-Tilt** — Troca segura via *"Manter Conectado"* do Riot Client, sistema *Leapfrog* multi-contas, *Stop-Loss* `0–2`, *Micro-Review* e **Backup JSON**.

---

## 💻 Requisitos & Instalação

1. Baixe o instalador **`RiftOS-Setup-5.0.0.exe`** na aba [**Releases**](https://github.com/dedsecker/riftos/releases/latest) *(quem já está na `v2.1.0+` recebe automaticamente dentro do app!)*.
2. Execute o instalador (cria atalho na Área de Trabalho e Menu Iniciar).
3. A partir da **`v2.1.0`**, todas as próximas atualizações aparecem automaticamente dentro do próprio app com notas da versão e download com 1 clique!
4. Para usar o **Overlay In-Game**, configure o LoL em: **Vídeo → Modo de Janela → `Sem Moldura` (Borderless)**.

> *Nota sobre o Windows SmartScreen:* Como o instalador pessoal ainda não possui certificado EV pago, o Windows pode exibir "O Windows protegeu o computador". Clique em **Mais informações → Executar assim mesmo**.

---

## Segurança & Vanguard

- **100% compatível com Riot Vanguard**: não lê nem modifica memória do jogo, não automatiza gameplay e não injeta senhas.
- Usa exclusivamente endpoints locais oficiais/tolerados (**LCU API** do cliente e **Live Client Data API** na porta `2999`) e a **Riot Developer API** quando configurada pelo usuário.

---

## Aviso Legal

RiftOS não é endossado pela Riot Games e não reflete as visões ou opiniões da Riot Games ou de qualquer pessoa oficialmente envolvida na produção ou gerenciamento de propriedades da Riot Games. Riot Games e League of Legends são marcas comerciais ou marcas registradas da Riot Games, Inc.
