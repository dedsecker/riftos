<div align="center">

# ⚡ RiftOS

**Tactical League of Legends Desktop OS — Todas as Rotas (Top, Jungle, Mid, ADC & Suporte)**

[![Latest Release](https://img.shields.io/github/v/release/dedsecker/riftos?style=for-the-badge&color=0ac8b9&labelColor=070b14)](https://github.com/dedsecker/riftos/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-c89b3c?style=for-the-badge&labelColor=070b14)](https://github.com/dedsecker/riftos/releases/latest)
[![Vanguard Safe](https://img.shields.io/badge/Vanguard-100%25%20Safe-10b981?style=for-the-badge&labelColor=070b14)](#segurança--vanguard)

[**⬇️ Baixar RiftOS Setup (Windows x64)**](https://github.com/dedsecker/riftos/releases/latest)

</div>

---

## ✨ Funcionalidades Principais

- **🔄 Atualização Automática & Notas da Versão** — Verifica automaticamente novas releases no GitHub ao abrir (e a cada 4h), exibe as notas da versão formatadas, baixa com barra de progresso e inicia o instalador com 1 clique.
- **🌳 Jungle Command (Novo Módulo!)** — Mapa tático interativo de Summoner's Rift com **melhores paths de clear**, **pet de selva ao vivo (OP.GG)**, **previsão da rota do jungler inimigo por minuto**, **dedução de camps pelo CS inimigo**, **timers clicáveis de respawn**, progressão de Smite (`600/900/1200`) e **Plano de Matchup via IA**.
- **🔴 Rift Scout · Jogo Ao Vivo (10 Jogadores)** — Puxa a partida ao vivo via **Riot Spectator-V5** com **bans**, **Elo médio dos times**, **2 feitiços**, **runas completas clicáveis**, **kit do campeão**, **Elo + PDL + WR%**, **maestria** e **tags táticas** (*Hot Streak*, *Mono*, *Main*, *Pouca Maestria*, *Smurf?*, *Alvo*) + análise 5v5 com IA.
- **🪟 Overlay In-Game com 3 Abas (`Tático` · `Scouting` · `Timers`)** — Inclui mini-card Jungle ao vivo, scouting dos 10 jogadores sem sair do jogo e **timers de 1 clique** para Flash/Spell dos 5 inimigos e objetivos épicos.
- **📈 Evolução Semanal de PDL & Backup JSON** — Gráfico histórico real de PDL acumulado semana a semana, **Relatório Semanal (7 dias)** com diagnóstico da IA, suporte rápido a **3ª conta Fresh / Anti-Stress** no Leapfrog e **Export/Import JSON** (sem exportar chaves de API).
- **🛡️ Executável Blindado** — Build de produção sem sourcemaps e bundle Electron minificado/blindado (`-41%`).
- **⚡ Meta Ao Vivo em Tempo Real (OP.GG Live · 173+ Campeões × 5 Rotas)** — As 3 trilhas principais (**Meta Atual**, **Maior Winrate** e **Off-Meta**) são buscadas ao vivo no patch atual com **Winrate**, **Pickrate**, **volume real de jogos**, **itens iniciais**, **1º recall**, **ordem de skills** e **counters reais** validados contra o Data Dragon oficial — atualiza automaticamente a cada patch!
- **🎯 Live Draft Coach (5 Rotas)** — Conecta automaticamente no Champ Select do LoL via LCU, detecta sua rota real (*Top, Jungle, Mid, ADC ou Suporte*), pontua sua pool e adapta **runas, feitiços e build de 6 slots + bota** em tempo real.
- **🤖 Inteligência Artificial Integrada (Google Gemini)** — Analise drafts, gere builds meta e receba dicas ao vivo dentro da partida com nomes reais dos itens, itens dos 5 inimigos, objetivos e suas **Regras Pessoais do Coach**.
- **🪟 Overlay Transparente In-Game** — HUD discreta (`Always-on-Top`) sobre a **Live Client Data API oficial da Riot (`2999`)**, mostrando CS/min, ouro, dragões/torres/barões, alertas de base/spike, inimigo mais forte e dicas rápidas da IA.
  - `Ctrl + Shift + O` → Mostrar / Ocultar Overlay (personalizável + fallback automático)
  - `Ctrl + Shift + L` → Travar / Destravar cliques (Click-Through)
- **📊 Rastreador Automático de PDL Real** — Compara seu PDL antes e depois de cada ranqueada automaticamente e atualiza a média real de MMR da conta sem digitação.
- **🔍 Rift Scout — Raio-X, Radar GPI & Tags Táticas** — Radar hexagonal **GPI** estilo Mobalytics, **tags dinâmicas** estilo League of Graphs/Porofessor, distribuição por rota, parceiros frequentes (Duo), tabela completa de campeões, **teste direto da Riot API Key** com fallback LCU e placar completo de 10 jogadores (MVP/ACE, dano, visão, maestrias e partida ao vivo).
- **🌳 Árvore de Runas Completa Aberta** — Edite qualquer runa primária, secundária ou fragmento com o visual completo do cliente e exporte com **1 clique** pro LoL.
- **⚔️ Arsenal Universal (173+ campeões)** — Configure runas, feitiços e builds para qualquer campeão em qualquer rota.
- **🛡️ Session Profile Switcher (Troca de Contas Segura)** — Alterne entre suas contas usando apenas os snapshots oficiais *"Manter Conectado"* do Riot Client (zero armazenamento ou injeção de senhas).
- **🧭 Command Center & Anti-Tilt** — Sistema *Leapfrog* para múltiplas contas, teto diário de jogos, trava de *Stop-Loss* em `0–2` e *Micro-Review* de 30s.

---

## 💻 Requisitos & Instalação

1. Baixe o instalador **`RiftOS-Setup-4.0.0.exe`** na aba [**Releases**](https://github.com/dedsecker/riftos/releases/latest) *(quem já está na `v2.1.0+` recebe automaticamente dentro do app!)*.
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
