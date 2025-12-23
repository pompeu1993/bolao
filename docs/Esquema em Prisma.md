# Esquema Prisma - Bolão Online

```prisma
// This is your Prisma schema file for Bolão Online

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ============================================
// AUTENTICAÇÃO E USUÁRIOS
// ============================================

model User {
  id            String    @id @default(cuid())
  email         String    @unique
  name          String
  avatar        String?
  passwordHash  String?   // Null para login social
  
  // OAuth
  googleId      String?   @unique
  appleId       String?   @unique
  
  // Metadata
  emailVerified Boolean   @default(false)
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  lastLoginAt   DateTime?
  
  // Relações
  leagueMemberships LeagueMember[]
  predictions       Prediction[]
  achievements      UserAchievement[]
  
  @@index([email])
  @@map("users")
}

// ============================================
// LIGAS
// ============================================

model League {
  id          String   @id @default(cuid())
  name        String
  description String?
  code        String   @unique // Código para entrada
  isPublic    Boolean  @default(false)
  
  // Configurações
  maxMembers  Int      @default(50)
  sport       String   @default("soccer") // soccer, basketball, etc
  
  // Metadata
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  createdById String
  
  // Relações
  members     LeagueMember[]
  events      Event[]
  
  @@index([code])
  @@map("leagues")
}

model LeagueMember {
  id        String   @id @default(cuid())
  userId    String
  leagueId  String
  role      String   @default("member") // owner, admin, member
  points    Int      @default(0)
  
  joinedAt  DateTime @default(now())
  
  // Relações
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  league    League   @relation(fields: [leagueId], references: [id], onDelete: Cascade)
  
  @@unique([userId, leagueId])
  @@index([leagueId, points])
  @@map("league_members")
}

// ============================================
// EVENTOS E PALPITES
// ============================================

model Event {
  id          String    @id @default(cuid())
  leagueId    String
  
  // Informações do evento
  title       String
  description String?
  sport       String
  
  // Times/Competidores
  homeTeam    String
  awayTeam    String
  
  // Timestamps
  eventDate   DateTime
  lockDate    DateTime  // Data limite para palpites
  
  // Resultado
  homeScore   Int?
  awayScore   Int?
  status      String    @default("pending") // pending, in_progress, finished, cancelled
  
  // Pontuação
  pointsCorrectResult   Int @default(3)
  pointsCorrectWinner   Int @default(1)
  
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
  
  // Relações
  league      League    @relation(fields: [leagueId], references: [id], onDelete: Cascade)
  predictions Prediction[]
  
  @@index([leagueId, eventDate])
  @@index([status])
  @@map("events")
}

model Prediction {
  id          String   @id @default(cuid())
  userId      String
  eventId     String
  
  // Palpite
  homeScore   Int
  awayScore   Int
  
  // Pontuação
  points      Int      @default(0)
  isCorrect   Boolean  @default(false)
  
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  
  // Relações
  user        User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  event       Event    @relation(fields: [eventId], references: [id], onDelete: Cascade)
  
  @@unique([userId, eventId])
  @@index([eventId])
  @@map("predictions")
}

// ============================================
// CONQUISTAS E GAMIFICAÇÃO
// ============================================

model Achievement {
  id          String   @id @default(cuid())
  name        String
  description String
  icon        String
  
  // Critérios
  type        String   // correct_predictions, streak, points_milestone
  threshold   Int      // Quantidade necessária
  
  createdAt   DateTime @default(now())
  
  // Relações
  users       UserAchievement[]
  
  @@map("achievements")
}

model UserAchievement {
  id            String   @id @default(cuid())
  userId        String
  achievementId String
  
  unlockedAt    DateTime @default(now())
  
  // Relações
  user          User        @relation(fields: [userId], references: [id], onDelete: Cascade)
  achievement   Achievement @relation(fields: [achievementId], references: [id], onDelete: Cascade)
  
  @@unique([userId, achievementId])
  @@map("user_achievements")
}
```

## Explicação do Schema

### Tabela `users`
Armazena informações dos usuários, incluindo autenticação manual e social (Google, Apple).

### Tabela `leagues`
Representa as ligas criadas. Cada liga tem um código único para entrada e configurações específicas.

### Tabela `league_members`
Relaciona usuários com ligas, armazenando pontuação e papel (owner, admin, member).

### Tabela `events`
Eventos esportivos vinculados a ligas. Inclui times, datas, resultados e status.

### Tabela `predictions`
Palpites dos usuários para eventos específicos, incluindo pontuação calculada.

### Tabela `achievements` e `user_achievements`
Sistema de conquistas/badges para gamificação.

## Índices

Foram criados índices estratégicos para otimizar consultas frequentes:
- Email de usuários
- Código de ligas
- Rankings (leagueId + points)
- Eventos por liga e data
- Status de eventos
