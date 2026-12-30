<div align="center">

# ⚡ RiftOS

**Tactical League of Legends Desktop OS — Todas as Rotas (Top, Jungle, Mid, ADC & Suporte)**

[![Latest Release](https://img.shields.io/github/v/release/dedsecker/riftos?style=for-the-badge&color=0ac8b9&labelColor=070b14)](https://github.com/dedsecker/riftos/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-c89b3c?style=for-the-badge&labelColor=070b14)](https://github.com/dedsecker/riftos/releases/latest)
[![Vanguard Safe](https://img.shields.io/badge/Vanguard-100%25%20Safe-10b981?style=for-the-badge&labelColor=070b14)](#segurança--vanguard)

[**⬇️ Baixar RiftOS Setup (Windows x64)**](https://github.com/dedsecker/riftos/releases/latest)

</div>

---

## ✨ Funcionalidades Principais (v5.2.0 — Edição Universal)

- **⚡ NOVO na `v5.2.0`: Atualização Silenciosa em Segundo Plano + Notificação Automática** — O app verifica novas versões automaticamente ao iniciar (2,5s), a cada 15 minutos e ao voltar o foco para a janela, dispara notificação nativa do Windows e, ao clicar em **"Atualizar em Segundo Plano"**, baixa, instala silenciosamente (`/S`) e reinicia o RiftOS sozinho! *(Downloads disponíveis exclusivamente a partir da **`v4.2.0+`**.)*
- **🔥 NOVO na `v5.2.0`: Feitiços Inimigos Sincronizados no Overlay (`Campos`)** — Cada inimigo exibe os **ícones oficiais das 2 spells reais** da partida com cooldown exato (`Flash 5:00`, `TP 5:00`, `Curar/Fantasma/Purificar/Exaust 4:00`, `Barreira/Ignite 3:00`, `Golpear 1:30`, `Marca 1:20`) e aviso de `~15s`.
- **🎬 NOVO na `v5.2.0`: Miniplayer YouTube Flexível (Arrastar, Redimensionar & Expandir)** — Player embutido de **Clear da Jungle** e **Gameplay Completo (Matchup)** agora pode ser **movido pela tela**, **redimensionado livremente** no canto inferior direito e alternado entre os presets **`P` / `M` / `G`**.
- **🔍 NOVO na `v5.2.0`: Rift Scout Carregando via Riot API por Padrão** — Ao abrir a aba Rift Scout, já consulta automaticamente sua conta pela Riot API (sem depender do histórico local estático).
- **📋 Grade Completa (`173+` campeões) & Nicks Clicáveis p/ Rift Scout** — Live Draft Coach e Jungle Command exibem todos os campeões sem limite; nicks de **Pro Players (`ProBuilds.net`)** e **MonoChampions (`Lolalytics Leaderboard`)** abrem direto no **Rift Scout** com a última partida real do OTP.
- **🗺️ Mapa RiftKit + Ícones Oficiais de Buffs/Mobs + Pins de Campeões** — Ícones circulares oficiais da CommunityDragon (**Blue, Red, Grompe, Lobos, Raptors, Krugs, Aronguejo, Dragão, Arauto, Larvas e Barão**) no mapa `map11.png` e nos timers do app e Overlay, mais ferramenta **`+ Campeão`** arrastável.
- **🕵️ Estatísticas do Jungler Inimigo via Riot API no Overlay** — Elo, LP, WR%, maestria, KDA/CS médio dos últimos 5 jogos, streak e tags táticas direto no **Overlay In-Game** e no **Jungle Command**.
- **🧼 Edição Universal Limpa + Sessão Persistente + Escala Nativa (`A-` / `A+`)** — Instalador zerado para distribuição, importação em 1 clique do LoL, persistência completa do Draft Coach e zoom nativo no app e Overlay.
- **🎯 Arena de Treino Estilo LoLDodgeGame + Simulador do Arsenal + Loja do LoL** — Treine *Skillshot + Dodge*, *Kite* e *Smite `600/1000/1400`*; simule ouro/stats Lv `1..18`, importe direto na loja do LoL e fixe no Overlay.
- **🛡️ Executável Blindado & Vanguard Safe** — Bundle Electron minificado (`-42%`), zero sourcemaps e 100% compatível com Riot Vanguard.

---

## 💻 Requisitos & Instalação

1. Baixe o instalador **`RiftOS-Setup-5.2.0.exe`** na aba [**Releases**](https://github.com/dedsecker/riftos/releases/latest) *(versões anteriores à `v4.2.0` foram removidas; quem já está na `v4.2.0+` recebe atualização automática silenciosa!)*.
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
