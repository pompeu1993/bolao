# Fluxo do Sistema - Bolão Online

## Fluxo de Autenticação

```mermaid
graph TD
    A[Tela Inicial] --> B{Usuário tem conta?}
    B -->|Sim| C[Login]
    B -->|Não| D[Cadastro]
    
    C --> E{Método de Login}
    E -->|Email/Senha| F[Validar Credenciais]
    E -->|Google| G[OAuth Google]
    E -->|Apple| H[OAuth Apple]
    
    D --> I{Método de Cadastro}
    I -->|Email/Senha| J[Criar Conta Manual]
    I -->|Google| G
    I -->|Apple| H
    
    F --> K{Credenciais Válidas?}
    K -->|Sim| L[Dashboard]
    K -->|Não| M[Erro de Login]
    M --> C
    
    J --> N[Enviar Email Confirmação]
    N --> L
    
    G --> L
    H --> L
```

## Fluxo de Ligas e Palpites

```mermaid
graph TD
    A[Dashboard] --> B{Ação do Usuário}
    B -->|Criar Liga| C[Formulário Nova Liga]
    B -->|Entrar em Liga| D[Buscar/Código Liga]
    B -->|Visualizar Liga| E[Detalhes da Liga]
    
    C --> F[Liga Criada]
    F --> G[Convidar Amigos]
    
    D --> H{Liga Encontrada?}
    H -->|Sim| I[Entrar na Liga]
    H -->|Não| J[Erro - Liga Não Encontrada]
    
    E --> K[Ver Eventos Disponíveis]
    K --> L{Evento Selecionado}
    L --> M[Fazer Palpite]
    M --> N[Confirmar Palpite]
    N --> O[Palpite Registrado]
    
    E --> P[Ver Rankings]
    P --> Q[Visualizar Estatísticas]
```

## Fluxo de Pontuação

```mermaid
graph TD
    A[Evento Finalizado] --> B[Sistema Coleta Resultado]
    B --> C[Comparar com Palpites]
    C --> D{Palpite Correto?}
    D -->|Sim| E[Adicionar Pontos]
    D -->|Não| F[Sem Pontos]
    
    E --> G[Atualizar Ranking]
    F --> G
    
    G --> H[Notificar Usuários]
    H --> I{Conquista Desbloqueada?}
    I -->|Sim| J[Exibir Badge]
    I -->|Não| K[Fim]
    J --> K
```

## Arquitetura do Sistema

```mermaid
graph LR
    A[Cliente Web] --> B[API Gateway]
    B --> C[Serviço Auth]
    B --> D[Serviço Ligas]
    B --> E[Serviço Palpites]
    B --> F[Serviço Rankings]
    
    C --> G[(Database)]
    D --> G
    E --> G
    F --> G
    
    E --> H[API Esportes Externos]
    
    I[Background Jobs] --> E
    I --> F
```
