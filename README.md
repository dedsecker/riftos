<div align="center">

# ⚡ RiftOS

**Tactical League of Legends Desktop OS — Todas as Rotas (Top, Jungle, Mid, ADC & Suporte)**

[![Latest Release](https://img.shields.io/github/v/release/dedsecker/riftos?style=for-the-badge&color=0ac8b9&labelColor=070b14)](https://github.com/dedsecker/riftos/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-c89b3c?style=for-the-badge&labelColor=070b14)](https://github.com/dedsecker/riftos/releases/latest)
[![Vanguard Safe](https://img.shields.io/badge/Vanguard-100%25%20Safe-10b981?style=for-the-badge&labelColor=070b14)](#segurança--vanguard)

[**⬇️ Baixar RiftOS Setup (Windows x64)**](https://github.com/dedsecker/riftos/releases/latest)

</div>

---

## ✨ Funcionalidades Principais (v5.1.0 — Edição Universal)

- **🔥 NOVO na `v5.1.0`: Grade Completa (`173+` campeões) & Nicks Clicáveis p/ Rift Scout** — Live Draft Coach e Jungle Command exibem todos os campeões sem precisar buscar. Nicks de **Pro Players (`ProBuilds.net`)** e **MonoChampions (`Lolalytics Leaderboard`)** são clicáveis e abrem direto no **Rift Scout**, com visualização da **última partida real do OTP** (KDA, CS/m, itens e oponente).
- **🎬 NOVO na `v5.1.0`: Jungle Command Matchup YouTube + Miniplayer Embutido** — Vídeos filtrados pelo matchup (**Seu Jungler vs Jungler Inimigo**), divididos entre **Clear da Jungle** e **Gameplay Completo**, com **miniplayer YouTube acoplado ou flutuante (PiP)** direto no app!
- **🗺️ NOVO na `v5.1.0`: Ícones Oficiais de Buffs/Mobs + Pins de Campeões no Mapa** — Mapa oficial `map11.png` e timers de respawn (Jungle Command + Overlay) agora usam os ícones circulares oficiais da CommunityDragon (**Blue, Red, Grompe, Lobos, Raptors, Krugs, Aronguejo, Dragão, Arauto, Larvas e Barão**), além de ferramenta **`+ Campeão`** para colar, arrastar e remover ícones de campeões aliados/inimigos no mapa de estudo.
- **🕵️ NOVO na `v5.1.0`: Estatísticas do Jungler Inimigo via Riot API no Overlay** — Busca automática da fila, Elo, WR%, maestria, KDA/CS médio dos últimos 5 jogos, sequência (W/L) e tags táticas do Jungler inimigo direto no **Overlay In-Game** (para todas as rotas) e no **Jungle Command**.
- **🧼 Edição Universal Limpa + Sessão Persistente** — O instalador sai 100% zerado para qualquer usuário final (sem contas, pool ou caminhos pré-carregados). Inclui botões de 1 clique **"Importar Logada no LoL"** e **"+ Fresh / Anti-Stress (Logada)"**, além de persistência completa do **Live Draft Coach**.
- **🔎 Escala Nativa do App & Overlay (`A-` / `A+`)** — Ajuste de zoom/fonte global no topo do app e nas Configurações, mais zoom nativo do Electron (`webFrame.setZoomFactor`) no Overlay in-game.
- **🏆 Builds Ao Vivo `MonoChamp (1-Trick)` & `Pro Players` (`173+ Campeões × 5 Rotas`)** — Trilhas reais verificadas de **Meta Atual**, **Maior WR**, **Off-Meta**, **MonoChampions** (`Lolalytics tier=1trick`) e **Pro Players** (`ProBuilds.net`).
- **🎯 Arena de Treino Estilo LoLDodgeGame** — Modos **Skillshot + Dodge**, **Dodge Only (AoE)**, **Kite** e **Smite Contest (`600/1000/1400`)** com movimentação fiel por **clique direito**, **`S`**, **`Q`** e **`F/D`**.
- **🛠️ Simulador do Arsenal, Loja do LoL & Overlay Fixado** — Simule ouro total e stats do **Lv 1 ao 18**; filtre itens como na loja do LoL; **importe direto na loja do LoL** (LCU + `Recommended/*.json`); e **fixe o arsenal no Overlay** com checkmarks `✓`.
- **🏅 Rift Scout · Elos de Seasons Anteriores + Jogo Ao Vivo + Timeline Match-V5** — Histórico automático via **OP.GG** (`S2025`, `S2024`, etc.), **Spectator-V5**, **Timeline** e radar **GPI**.
- **🔄 Atualização Automática & Executável Blindado** — Verifica novas releases no GitHub automaticamente, baixa com barra de progresso e instala com 1 clique.

---

## 💻 Requisitos & Instalação

1. Baixe o instalador **`RiftOS-Setup-5.1.0.exe`** na aba [**Releases**](https://github.com/dedsecker/riftos/releases/latest) *(quem já está na `v2.1.0+` recebe automaticamente dentro do app!)*.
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
