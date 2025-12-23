# PRD - Bolão Online dos Amigos

## 1. Visão Geral do Produto

### 1.1 Objetivo
Criar uma plataforma web de bolão online que permite usuários criarem ligas privadas, fazerem palpites em eventos esportivos e competirem com amigos através de rankings.

### 1.2 Público-Alvo
- Grupos de amigos que desejam tornar eventos esportivos mais divertidos
- Fãs de esportes que querem competir em palpites
- Usuários entre 18-45 anos com familiaridade tecnológica média/alta

## 2. Funcionalidades

### 2.1 Autenticação e Cadastro
- **Cadastro Manual**: Email e senha
- **Login Social**: Google e Apple
- **Recuperação de Senha**: Via email
- **Termos de Uso**: Aceite obrigatório no cadastro

### 2.2 Gestão de Ligas
- Criar ligas privadas/públicas
- Convidar amigos via link ou código
- Visualizar membros da liga
- Rankings por liga

### 2.3 Sistema de Palpites
- Visualizar eventos disponíveis
- Fazer palpites com prazo limite
- Pontuação baseada em acertos
- Histórico de palpites

### 2.4 Rankings
- Ranking geral da liga
- Estatísticas individuais
- Sistema de conquistas/badges
- Histórico de desempenho

## 3. Requisitos Técnicos

### 3.1 Frontend
- HTML5, CSS3, JavaScript
- Tailwind CSS para estilização
- Design responsivo (mobile-first)
- Tema dark/light
- Animações e micro-interações

### 3.2 Backend (Futuro)
- API RESTful
- Autenticação JWT
- OAuth2 para login social
- PostgreSQL/MySQL para dados

### 3.3 Hospedagem
- Frontend: Vercel/Netlify
- Backend: AWS/Azure/Heroku
- CDN para assets estáticos

## 4. Design System

### 4.1 Cores
- **Primary**: `#13ec37` (Verde vibrante)
- **Background Light**: `#f6f8f6`
- **Background Dark**: `#102213`
- **Text Dark**: `#102213`
- **Text Light**: `#ffffff`

### 4.2 Tipografia
- **Font Family**: Plus Jakarta Sans
- **Tamanhos**: 
  - Títulos: 24px - 48px
  - Body: 14px - 18px
  - Small: 12px

### 4.3 Componentes UI
- Glassmorphism effects
- Rounded corners (0.5rem - 2rem)
- Shadow effects
- Hover animations
- Material Icons

## 5. Fluxo de Usuário

### 5.1 Onboarding
1. Landing page (tela inicial)
2. Escolha de método de cadastro
3. Preenchimento de dados
4. Confirmação de email (se aplicável)
5. Tutorial inicial

### 5.2 Uso Principal
1. Login
2. Dashboard com ligas ativas
3. Seleção de liga
4. Visualização de eventos
5. Realização de palpites
6. Visualização de rankings

## 6. Métricas de Sucesso
- Taxa de conversão de cadastro
- Engajamento (palpites por usuário)
- Retenção de usuários
- Tempo médio de sessão
- NPS (Net Promoter Score)

## 7. Roadmap

### Fase 1: MVP (Atual)
- [x] Tela inicial/landing page
- [ ] Sistema de autenticação
- [ ] Dashboard básico
- [ ] Criação de ligas
- [ ] Sistema de palpites simples

### Fase 2: Melhorias
- [ ] Notificações push
- [ ] Chat entre membros
- [ ] Múltiplos esportes
- [ ] Sistema de recompensas

### Fase 3: Avançado
- [ ] App mobile nativo
- [ ] Integração com APIs de estatísticas
- [ ] Sistema de apostas com prêmios
- [ ] IA para sugestão de palpites

## 8. Riscos e Mitigações

| Risco | Impacto | Mitigação |
|-------|---------|-----------|
| Baixa adesão inicial | Alto | Marketing e incentivos iniciais |
| Problemas de performance | Médio | Cache e otimização |
| Complexidade de integração social | Médio | Usar SDKs oficiais |
| Dados incorretos de jogos | Alto | Múltiplas fontes de dados |

## 9. Requisitos Legais
- LGPD compliance
- Termos de uso claros
- Política de privacidade
- Disclaimer sobre apostas (se aplicável)
