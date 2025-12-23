# Changelogs - Bolão Online

## [23/12/2025] - Início do Projeto

### Adicionado
- Estrutura inicial do projeto
- Pasta `docs` para documentação
- Pasta `assets/images` para assets visuais
- PRD do sistema completo
- Arquivo de changelogs
- Fluxo Mermaid do sistema
- Esquema Prisma inicial
- **Tela Inicial (Landing Page)**:
  - Arquivo `index.html` com design premium
  - Integração Tailwind CSS via CDN
  - Tema dark habilitado por padrão
  - Tipografia Plus Jakarta Sans + Material Icons
  - Background com padrão de pontos e gradiente
  - Logo animado com ícone de futebol
  - Hero image com elementos decorativos flutuantes (troféu, +500pts)
  - Animações: hover, rotate, bounce, pulse
  - Botões CTA: "Criar minha conta" (primário) e "Já tenho conta" (secundário)
  - Login social: Google e Apple com ícones
  - Responsividade mobile-first
  - SEO otimizado com meta tags

### Planejado
- Sistema de autenticação funcional
- Dashboard principal
- Gestão de ligas

### Corrigido (23/12/2025 11:25)
- **Scroll da página**: Removido `overflow-hidden` do body e alterado `h-full` para `min-h-screen` no main, permitindo scroll quando o conteúdo exceder a altura da tela

### Removido (23/12/2025 11:33)
- **Login social**: Removida seção de cadastro rápido com Google e Apple ("Ou entre com")

## [23/12/2025 11:39] - Tela de Cadastro

### Adicionado
- **Tela de Cadastro (`cadastro.html`)**:
  - Formulário completo com campos: nome, email, senha e confirmação
  - Validação JavaScript para senhas correspondentes
  - Toggle de visibilidade de senha (ícone de olho)
  - Design premium com tema dark consistente
  - Avatars decorativos e badge "+5" para vibe social
  - Header com botão "Voltar" para navegação
  - Link para página de login
  - Gradientes decorativos no background (desktop)
  - Responsividade mobile-first
  - Scroll customizado (hidden scrollbar)
- **Navegação**:
  - Link "Criar minha conta" na tela inicial direcionando para `cadastro.html`
  - Link "Já tenho conta" direcionando para `login.html` (placeholder)

## [23/12/2025 12:32] - Página Esqueci Senha

### Adicionado
- **Página de Recuperação (`esqueci-senha.html`)**:
  - Design limpo e focado com ícone decorativo (lock_reset + mail)
  - Título "Esqueceu a senha?" com texto explicativo
  - Campo único de e-mail com validação
  - Botão "Enviar Instruções" com ícone de envio
  - Link "Voltar para o Login"
  - Header com botão "Voltar"
  - Implementação JavaScript para feedback ao usuário
  - Tema dark consistente
  - Layout responsivo mobile-first

## [23/12/2025 12:36] - Página de Login e Navegação Completa

### Adicionado
- **Página de Login (`login.html`)**:
  - Formulário com email e senha
  - Toggle de visibilidade de senha
  - Link "Esqueceu a senha?" direcionando para `esqueci-senha.html`
  - Badge "Bem-vindo de volta!" com ícone de futebol
  - Botão "Entrar" com validação
  - Link "Cadastre-se" para `cadastro.html`
  - Header com botão "Voltar" para `index.html`
  - JavaScript para feedback de login
  - Design consistente com tema dark

### Navegação Completa Implementada
Todas as páginas estão agora interconectadas:

**index.html → outras páginas:**
- "Criar minha conta" → `cadastro.html`
- "Já tenho conta" → `login.html`

**cadastro.html → outras páginas:**
- Botão "Voltar" (header) → `index.html`
- "Faça Login" → `login.html`

**login.html → outras páginas:**
- Botão "Voltar" (header) → `index.html`
- "Esqueceu a senha?" → `esqueci-senha.html`
- "Cadastre-se" → `cadastro.html`

**esqueci-senha.html → outras páginas:**
- Botão "Voltar" (header) → `login.html`
- "Voltar para o Login" → `login.html`

## [23/12/2025 12:49] - Dashboard Principal (Usuário Logado)

### Adicionado
- **Dashboard Principal (`dashboard.html`)**:
  - **Header:**
    - Avatar do usuário com indicador online (bolinha verde)
    - Título "Meus Bolões"
    - Botão de notificações
  - **Filtros horizontais** (scroll):
    - Todos (ativo)
    - Ativos
    - Finalizados
    - Convites (com badge "2")
  - **Lista de Bolões:**
    - 2 bolões ativos (Brasileirão 2024, Champions League)
      - Imagem do bolão com hover scale
      - Status ativo com indicador verde
      - Informações: participantes, próximo jogo
    - 2 bolões finalizados (Copa do Mundo 2022, Libertadores 2023)
      - Imagens em grayscale (coloridas no hover)
      - Status finalizado
      - Informações de ranking/vencedor
  - **FAB (Floating Action Button):**
    - Botão verde "+" fixo no canto inferior direito
    - Para criar novo bolão
  - **Bottom Navigation:**
    - Meus Bolões (ativo)
    - Explorar
    - Ranking
    - Perfil
  - **Design:**
    - Cards com hover/active effects
    - Gradiente decorativo no topo
    - Tema dark consistente
    - Responsivo mobile-first

### Modificado
- **login.html**: Após login bem-sucedido, redireciona automaticamente para `dashboard.html`

## [23/12/2025 13:14] - Tela de Perfil/Configurações

### Adicionado
- **Página de Perfil (`perfil.html`)**:
  - **Header**: Botão voltar para dashboard e título "Configurações"
  - **Perfil**:
    - Avatar grande (132x132px) com botão camera para alterar foto
    - Campo "Nome de Exibição" editável
    - Campo "Frase de Efeito" editável
  - **Seção Notificações** com toggles:
    - Lembretes de Jogos (ativo)
    - Resultados da Rodada (ativo)
    - Convites de Amigos
  - **Seção Conta**:
    - Alterar E-mail
    - Alterar Senha
  - **Seção Sobre**:
    - Termos de Uso
    - Versão do App (1.0.2 Build 44)
  - **Danger Zone**:
    - Botão "Sair da Conta" (vermelho)
  - **Botão Fixo**: "Salvar Alterações" no bottom
  - JavaScript para salvar e logout
  - Layout mobile-first com largura máxima
  - Scrollbar customizada
  - Design consistente dark theme

### Modificado
- **dashboard.html**: Link "Perfil" no bottom navigation agora direciona para `perfil.html`

## [23/12/2025 13:18] - Tela de Criar Bolão

### Adicionado
- **Página Criar Bolão (`criar-bolao.html`)**:
  - **Header**: Botão fechar (volta ao dashboard) e título
  - **Seção Informações Básicas**:
    - Upload de imagem do grupo (placeholder com ícone camera)
    - Campo "Nome do Grupo"
  - **Seção Modalidade**:
    - Cards horizontal scroll com 4 opções:
      - Futebol (selecionado)
      - Basquete
      - Fórmula 1
      - Tênis
    - Link "Ver todas"
  - **Seção Regras de Pontuação**:
    - Opção "Clássico" (selecionada) - badge "Popular"
      - Placar exato: 10 pts
      - Vencedor + saldo: 5 pts
    - Opção "Simples (1x2)"
      - Apenas vencedor: 3 pts
  - **Seção Convidar Galera** (opcional):
    - Botão "Adicionar"
    - Lista horizontal de amigos
    - Estados: convidado (verde), não convidado (grayscale)
  - **Footer Fixo**:
    - Info "Total Estimado: R$ 0,00 / Grátis"
    - Botão "Criar Bolão" com seta
  - JavaScript para validação e criação
  - Layout mobile-first
  - Scroll horizontal customizado
  - Tema dark consistente

### Modificado
- **dashboard.html**: FAB (botão +) agora é um link para `criar-bolao.html`

## [23/12/2025 13:26] - Telas de Ranking e Explorar

### Adicionado
- **Página Ranking (`ranking.html`)**:
  - **Header**: Título e botão filtro
  - **Pódio**:
    - Top 3 com avatares diferentes tamanhos
    - 1º lugar com coroa e borda verde
    - 2º lugar com borda prata
    - 3º lugar com borda bronze
  - **Lista de Classificação**:
    - Posições 4-8
    - Usuário em 5º (destacado com badge "SEU RANK")
    - Pontuação de cada participante
  - Bottom navigation conectado
  - Layout mobile-first

- **Página Explorar (`explorar.html`)**:
  - **Header**: Título e barra de busca
  - **Filtros por categoria**:
    - Todos (selecionado)
    - Futebol, Basquete, F1, Popular
  - **Seção "Em Alta"** 🔥:
    - Card destaque (Brasileirão 2024)
    - 256 participantes
    - Badge "ABERTO" e "Grátis"
  - **Seção "Recomendados para Você"**:
    - 3 cards de bolões:
      - Champions League (Premium)
      - NBA 2024-25 (Gratuito)
      - Libertadores 2024 (Gratuito)
    - Info de participantes e amigos
  - Bottom navigation conectado
  - Scroll horizontal nos filtros
  - Layout mobile-first

## [23/12/2025 13:42] - Tela de Detalhes do Bolão

### Adicionado
- **Página de Detalhes (`detalhes-bolao.html`)**:
  - **Header**: Título "Sorteio #..." e status "Em andamento"
  - **Stats Cards**:
    - Ranking (4º Lugar)
    - Acertos (4/10)
  - **Abas de Navegação**:
    - Classificação, Apostas (ativa), Participantes
  - **Resultado do Sorteio (Live)**:
    - Card com gradiente dark e números sorteados
    - Destaque para números acertados (amarelo) e pendentes (?)
    - Feedback visual de acertos: "Você acertou 4 números até agora!"
  - **Grid de Palpites**:
    - Matriz 5x5 de números (1-25)
    - Estados visuais: selecionado (verde), acertado (amarelo com estrela), normal
    - Resumo da aposta no rodapé
  - **Botão Flutuante**: "Registrar Palpite" fixo no bottom
  - Layout otimizado para mobile (max-w-lg)

### Modificado
- **dashboard.html**: Cards da lista "Meus Bolões" agora clicáveis, redirecionando para `detalhes-bolao.html`

### Modificado
- **dashboard.html**: Links "Explorar" e "Ranking" no bottom navigation conectados às novas páginas
- **criar-bolao.html**: Modalidade "Sorteio" agora é a opção pré-selecionada (ao invés de Futebol)

- Implementação da tela inicial (landing page)
- Sistema de autenticação
- Dashboard principal
