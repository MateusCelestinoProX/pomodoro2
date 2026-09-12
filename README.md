# ⏱️ POMODORO 2 — XXX TIME

> **Aplicativo Pomodoro Ultra-Minimalista de Alta Fidelidade**  
> Inspirado na estética visual do **XXX OS Liquid Glassmorphism**, motor de ciclos do **Pomatez** e inteligência de analytics e sincronização em tempo real herdada do **Time OS / Supabase Cloud**.

---

## 🌟 Destaques & Funcionalidades

### 1. 🩸 Design System & Central Cromática
- **Visual Obsidian & Vidro Ultra-Translúcido**: Design refinado com reflexos especulares, desfoque dinâmico e saturação calibrada.
- **Destaque Neon Blood Sanguine Red (`#ff1037`)**: Acento padrão com anel gradiente carmesim (`#880012`) e emanação de luz neon.
- **Central Cromática Embutida**:
  - **8 Presets Curados**: Neon Blood Sanguine, Cyber Violet, Electric Cyan, Emerald Matrix, Solar Flare Amber, Imperial Gold, Neon Sakura e Titanium Obsidian.
  - **Estúdio Fine-Tuning**: Controles independentes de cor hexadecimal para Modo Foco, Pausa Curta e Pausa Longa.
  - **Sliders de Iluminação**: Intensidade de Neon Glow (0% a 100%) e Saturação do Vidro (100% a 250%).
  - **Pré-Visualização ao Vivo & Restauração 1-Clique**: Permite testar cores antes de aplicar e restaurar o padrão oficial com um clique.

### 2. 🌀 Fundos Dinâmicos & WebGL OGL Shaders
- **13 Shaders OGL Interativos**: Strands Neon, Soft Aurora Borealis, Plasma Wave, Ferrofluid Magnético, Side Rays, Dither Wave, Light Tunnel, Dark Veil, Acid Squares, Web Threads, Balatro Hypnotic, Molten Metal e Topography.
- **Galerias Temáticas HD**: Gen X Soft Club (20 papéis de parede), Minimal & Foco (10), Flores & Natureza (8), Iron Gym & Disciplina (11).
- **Rotação Automática com Timer**: Alternância suave entre fundos da categoria ativa com intervalo personalizável (5s a 120s), controle de desfoque e escurecimento.

### 3. ☕ Botão Break & Métricas Reais
- **Interrupção Consciente**: O botão **Break** pausa a sessão de foco, anota os segundos transcorridos com precisão e inicia imediatamente a pausa curta.
- **Zero Mock Data**: Painéis analíticos estritamente reais — se nenhuma sessão foi iniciada, a tela permanece limpa sem dados fictícios.

### 4. 📊 Dashboard Fullscreen de Vidro Claro
- **Visibilidade Total**: Vidro translúcido cristalino (`rgba(5, 8, 16, 0.25)`) que preserva o background vivo e shaders ao fundo.
- **Desktop Zero-Scroll ($\ge 1024\text{px}$)**: Exibição completa em 100vh sem rolagem vertical.
- **KPIs Executivos**: Tempo de Foco, Sessões Iniciadas, Ciclos Concluídos, Interrupções por Break, Streak de Consistência e Horário de Pico.
- **Curva de Produtividade SVG & Cápsulas 24 Horas**: Gráfico de tendência reativo às cores do tema e distribuição horária.
- **Heatmap de Consistência**: Matriz no estilo GitHub (16 semanas) com níveis de intensidade de foco.
- **Linha do Tempo de Sessões**: Histórico cronológico completo com filtro de busca em tempo real e limpeza segura.

### 5. ☁️ Sincronização Supabase Cloud & Local
- **Persistência Dupla**: Salva localmente em arquivos JSON (`/data/history.json` e `/data/sessions.json`) e sincroniza com a nuvem Supabase (`time_os_sessions` e `time_os_history`).
- **Resiliência Offline**: Continua operando normalmente caso a conexão com a internet oscile.

### 6. 📱 Otimização Mobile Web
- **Touch Targets $\ge 44\text{px}$**: Todos os botões respeitam diretrizes ergonômicas tácteis.
- **Safe-Area Insets**: Adaptação para bordas arredondadas e barras de navegação em iOS e Android.

---

## 🚀 Como Executar Localmente

### Pré-requisitos
- [Node.js](https://nodejs.org/) (versão 18 ou superior)

### Inicialização Rápida

```bash
# Clone o repositório
git clone https://github.com/MateusCelestinoProX/pomodoro2.git

# Acesse o diretório
cd pomodoro2

# Inicie o servidor local
npm start
# ou
node serve.js
```

O aplicativo estará disponível em:
👉 **http://localhost:3033**

---

## ⌨️ Teclas de Atalho

- `Espaço`: Iniciar / Pausar temporizador
- `R` / `r`: Reiniciar ciclo atual
- `S` / `s`: Pular para a próxima fase
- `B` / `b`: Interromper com Break
- `Esc`: Fechar modais / painéis abertos

---

## 📁 Estrutura do Repositório

```
pomodoro2/
├── index.html           # Interface principal e modais
├── styles.css           # Design system Liquid Glassmorphism e responsividade
├── app.js               # Motor do temporizador, Central Cromática e Analytics
├── serve.js             # Servidor HTTP nativo com API REST local
├── package.json         # Metadados e scripts do projeto
├── assets/              # Shaders OGL, wallpapers HD e sintetizador de áudio
│   ├── images/
│   ├── js/
│   └── sounds/
├── data/                # Armazenamento JSON local das sessões e histórico
│   ├── history.json
│   └── sessions.json
└── README.md            # Documentação do projeto
```

---

## 🔒 Licença & Autoria
Desenvolvido sob o ecossistema **MateusCelestinoProX**.
