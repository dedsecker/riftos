<div align="center">

# ⚡ RiftOS

**Tactical League of Legends Desktop OS — Todas as Rotas (Top, Jungle, Mid, ADC & Suporte)**

[![Latest Release](https://img.shields.io/github/v/release/dedsecker/riftos?style=for-the-badge&color=0ac8b9&labelColor=070b14)](https://github.com/dedsecker/riftos/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-c89b3c?style=for-the-badge&labelColor=070b14)](https://github.com/dedsecker/riftos/releases/latest)
[![Vanguard Safe](https://img.shields.io/badge/Vanguard-100%25%20Safe-10b981?style=for-the-badge&labelColor=070b14)](#segurança--vanguard)

[**⬇️ Baixar RiftOS Setup (Windows x64)**](https://github.com/dedsecker/riftos/releases/latest)

</div>

---

## ✨ Funcionalidades Principais (v5.5.0 — Edição Universal)

- **🧪 NOVO na `v5.5.0`: Aba `PBE Ao Vivo (VPBE)` em Patch Notes** — Busca automaticamente o changelog completo do servidor **PBE** direto da API oficial da **League of Legends Wiki (`VPBE`)**, separado em **Campeões** (com rota e destaque `Sua Pool`), **Itens**, **Runas** e **Sistemas**, com filtros por direção (`NOVO` / `BUFF` / `NERF` / `AJUSTE`), busca instantânea e botão **`Resumo & Tradução IA (PT-BR)`**!
- **👑 `v5.4.0`: Tier List Meta ao Vivo (Lolalytics + OP.GG)** — Ranking em tempo real separado por **todas as 5 rotas (`Todas`, `Top`, `Jungle`, `Mid`, `ADC`, `Suporte`)**, **14 elos** (de *Todos os Elos* e *Ferro* até *Esmeralda+*, *Mestre+* e *Desafiante*) e **5 regiões** (`Global`, `BR`, `KR`, `EUW`, `NA`). Alternância entre **Tabela detalhada** (WR, delta, WR dos Mains/OTP, PR, BR, jogos e top 3 counters clicáveis) e **Quadro Visual `S+` → `D` estilo Mobalytics**, filtro **`Minha Pool`** e botão **`Draft`** em 1 clique!
- **🔒 `v5.3.2`: Configurações Persistentes do LoL em 1 Clique (Modo Somente Leitura)** — Detecta automaticamente a pasta `Config` do League of Legends e permite **travar ou destravar** `PersistedSettings.json`, `game.cfg` e `input.ini` (juntos ou individualmente) direto em **Contas & Config**, mantendo câmera, voice, HUD e atalhos iguais em todas as contas — ou liberando para editar no Modo de Treino com 1 clique!
- **🛠️ `v5.3.1`: Auto-Updater Silencioso 100% Corrigido** — Substituído o launcher `powershell.exe` (que abortava silenciosamente ao iniciar em modo oculto) por **`wscript.exe` UTF-16LE nativo**, com encerramento seguro de processos presos, suporte completo a **pastas de instalação personalizadas (`/D=`)** e **caminhos Unicode**, log diagnóstico em `%TEMP%\riftos-updater.log` e fallback automático se o spawn falhar.
- **🎯 `v5.3.0`: Live Draft Coach com Lanes Determinísticas & Bans + IA** — Aliados e inimigos mapeados estritamente pela posição oficial da Riot (sem chutes por classe!), botões rápidos `[T][J][M][A][S]` para ajustar lane inimiga em Ranked Champ Select, barra de **Bans Aliados/Inimigos ao vivo** (com alerta *Banindo agora...*) enviada também para análise do Gemini AI e snap automático às posições oficiais quando a partida começa.
- **🤖 NOVO na `v5.3.0`: Overlay AI Modes (`Completa` | `Agora` | `Build` | `Fight`) + Itens Quebrados** — Escolha exatamente o foco da análise da IA (`actionNow` + `macroSteps`). Na aba **Arsenal**, checkmarks `✓` aparecem **apenas** para itens realmente no inventário em partida ao vivo, junto ao painel **"Itens Quebrados · Prioridade"** (componentes do próximo item com destaque dourado quando você tem ouro!).
- **🛡️ NOVO na `v5.3.0`: Itens de Ward de Suporte (`3865 → 3869/3870/3871/3876/3877`)** — Sempre visíveis no **Live Draft Coach**, **Arsenal Universal**, **Overlay**, exportação na loja do LoL (bloco `Ward Suporte`) e análise da IA quando estiver jogando de **Suporte**.
- **🏹 NOVO na `v5.3.0`: Módulo `ADC Command`** — Seletor Bot 2v2, **7 conceitos Challenger com diagramas** (*Triangulação, Harass, Tethering, Wave Control, Bounceback, Matchups 2v2 e Skirmishes*), mapa interativo RiftKit da Bot Lane, busca no YouTube de matchups `ADC vs ADC` / conceitos com miniplayer flutuante e Coach Gemini AI 2v2.
- **🎬 NOVO na `v5.3.0`: Replays Oficiais (`.rofl`) dentro do App** — Disponível tanto no **Jungle Command** quanto no **ADC Command**: consulte status, baixe e assista replays do patch atual direto pela API oficial do Cliente do LoL — **100% Vanguard Safe**.
- **🔎 NOVO na `v5.3.0`: Nicks Clicáveis no Scout & Critérios Calibrados (Mono / Smurf?)** — Clique em qualquer nick no **Overlay (`Scout`)**, placares de 10 jogadores, tabela de **Jogo Ao Vivo** ou **OP Score** para abrir direto no **Rift Scout**. **MonoChamp** apenas com **`>= 500k`** de maestria (`Main` entre `150k–499k`) e **Smurf?** apenas com **`>= 65% WR` em `>= 15` jogos** (ou conta `Lv <= 65` com **`>= 85% WR` em `>= 6` jogos**).
- **🛒 NOVO na `v5.3.0`: Correção de Dimensão do Arsenal na Loja do LoL** — Schema oficial Riot (`preferredItemSlots: []`, sem `priority: true`, títulos sanitizados sem emojis e remoção de duplicatas locais) para a loja ingame renderizar sem bugs.
- **⚡ Atualização Silenciosa em Segundo Plano + Notificação Automática** — Verificação automática ao iniciar, a cada 15 minutos e ao focar a janela, notificação nativa do Windows e instalação silenciosa (`/S`) com reinício automático! *(Downloads disponíveis exclusivamente a partir da **`v4.2.0+`**.)*
- **🔥 Feitiços Inimigos Sincronizados no Overlay (`Campos`) & Miniplayer YouTube Flexível (`P`/`M`/`G`)** — Ícones oficiais das 2 spells reais com cooldown exato, mapa RiftKit com 11 ícones oficiais da CommunityDragon e player flutuante arrastável e redimensionável.
- **🛡️ Executável Blindado & Vanguard Safe** — Bundle Electron minificado (`-42%`), zero sourcemaps e 100% compatível com Riot Vanguard.

---

## 💻 Requisitos & Instalação

1. Baixe o instalador **`RiftOS-Setup-5.5.0.exe`** na aba [**Releases**](https://github.com/dedsecker/riftos/releases/latest) *(versões anteriores à `v4.2.0` foram removidas; quem já está na **`v5.3.1+`** recebe esta **`v5.5.0`** automaticamente via auto-updater silencioso!)*.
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
