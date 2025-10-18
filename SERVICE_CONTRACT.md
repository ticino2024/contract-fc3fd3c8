# Real-Time Chat Application - Service Contract

**Version:** 1.0  
**Date:** 2025-10-18  
**Status:** Draft  
**Service ID:** fc3fd3c8-f4a4-45f9-8a0c-8da55912ce79

---

## 1. Service Overview

### 1.1 Service Name
**ChatConnect** - Real-Time Messaging Platform

### 1.2 Service Description
ChatConnect is a modern, scalable real-time chat application that enables instant messaging, group conversations, and collaborative communication. Built with WebSocket technology, it provides low-latency message delivery, presence detection, and rich media sharing capabilities.

### 1.3 Business Objectives
- **Instant Communication**: Enable real-time messaging with sub-100ms latency
- **Scalability**: Support 10,000+ concurrent connections per server instance
- **Reliability**: Achieve 99.9% uptime with message delivery guarantees
- **User Experience**: Provide intuitive, responsive UI across all devices
- **Extensibility**: Support integration with third-party services and bots

### 1.4 Target Users
- **Primary Users**: Individual consumers seeking instant messaging
- **Business Users**: Teams requiring internal communication tools
- **Developers**: Third-party integrators building chat-enabled applications
- **Bot Developers**: Creators of automated assistants and notification systems

### 1.5 Key Features
- Real-time one-on-one messaging
- Group chat with up to 500 participants
- Message read receipts and typing indicators
- Rich media support (images, videos, files up to 100MB)
- Message search and history
- User presence and status management
- Push notifications for offline users
- End-to-end encryption for private conversations
- Message reactions and threading
- User authentication and authorization

---

## 2. System Architecture

### 2.1 Architecture Overview

```mermaid
graph TB
    subgraph "Client Layer"
        WebApp[Web Application<br/>React + TypeScript]
        MobileApp[Mobile App<br/>React Native]
    end
    
    subgraph "Load Balancer Layer"
        LB[Load Balancer<br/>Nginx/HAProxy]
    end
    
    subgraph "Application Layer"
        API[REST API Server<br/>Node.js + Express]
        WS[WebSocket Server<br/>Socket.io]
        Auth[Auth Service<br/>JWT + OAuth]
    end
    
    subgraph "Message Processing"
        Queue[Message Queue<br/>Redis Pub/Sub]
        Worker[Background Workers<br/>Bull Queue]
    end
    
    subgraph "Data Layer"
        PrimaryDB[(Primary Database<br/>PostgreSQL)]
        CacheDB[(Cache Layer<br/>Redis)]
        FileStore[File Storage<br/>AWS S3/MinIO]
        SearchDB[(Search Engine<br/>Elasticsearch)]
    end
    
    subgraph "External Services"
        Push[Push Notification<br/>Firebase FCM]
        Email[Email Service<br/>SendGrid]
        CDN[CDN<br/>CloudFlare]
    end
    
    WebApp --> LB
    MobileApp --> LB
    LB --> API
    LB --> WS
    API --> Auth
    WS --> Auth
    API --> PrimaryDB
    API --> CacheDB
    WS --> Queue
    Queue --> Worker
    Worker --> PrimaryDB
    Worker --> Push
    Worker --> Email
    API --> FileStore
    API --> SearchDB
    WS --> CacheDB
    FileStore --> CDN
```

### 2.2 Component Breakdown

#### 2.2.1 Frontend (Web Application)
- **Technology**: React 18+, TypeScript, Vite
- **UI Framework**: Tailwind CSS, shadcn/ui
- **State Management**: Zustand + React Query
- **WebSocket Client**: Socket.io-client
- **Routing**: React Router v6

#### 2.2.2 Backend (API Server)
- **Runtime**: Node.js 20 LTS
- **Framework**: Express.js 4.x
- **WebSocket**: Socket.io 4.x
- **ORM**: Prisma 5.x
- **Authentication**: JWT + Passport.js
- **Validation**: Zod

#### 2.2.3 Database Layer
- **Primary Database**: PostgreSQL 15+
- **Caching**: Redis 7.x
- **Search**: Elasticsearch 8.x
- **File Storage**: AWS S3 / MinIO

#### 2.2.4 Infrastructure
- **Containerization**: Docker + Docker Compose
- **Orchestration**: Kubernetes (production)
- **CI/CD**: GitHub Actions
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana)

### 2.3 Technology Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Frontend | React | 18.2+ | UI Framework |
| Frontend | TypeScript | 5.0+ | Type Safety |
| Frontend | Socket.io-client | 4.6+ | WebSocket Client |
| Frontend | Zustand | 4.4+ | State Management |
| Frontend | React Query | 5.0+ | Server State |
| Backend | Node.js | 20 LTS | Runtime |
| Backend | Express | 4.18+ | REST API Framework |
| Backend | Socket.io | 4.6+ | WebSocket Server |
| Backend | Prisma | 5.0+ | ORM |
| Backend | JWT | 9.0+ | Authentication |
| Database | PostgreSQL | 15+ | Primary Data Store |
| Cache | Redis | 7.2+ | Caching & Pub/Sub |
| Search | Elasticsearch | 8.0+ | Full-Text Search |
| Storage | AWS S3 | - | File Storage |
| Queue | Bull | 4.11+ | Job Processing |

---

## 3. Frontend Specifications

### 3.1 UI/UX Requirements

#### 3.1.1 Design Principles
- **Responsive Design**: Mobile-first approach, support for 320px to 4K displays
- **Accessibility**: WCAG 2.1 Level AA compliance
- **Performance**: First Contentful Paint < 1.5s, Time to Interactive < 3s
- **Dark Mode**: System preference detection with manual override
- **Internationalization**: Support for 10+ languages (i18n)

#### 3.1.2 Core User Flows
1. **Registration/Login**: Email/password, OAuth (Google, GitHub)
2. **Chat Discovery**: Search users, create groups, browse channels
3. **Messaging**: Send/receive messages, media upload, reactions
4. **Profile Management**: Update profile, privacy settings, preferences
5. **Notifications**: In-app, push, email preferences

### 3.2 Page Structure

```
/
├── /auth
│   ├── /login
│   ├── /register
│   └── /reset-password
├── /chat
│   ├── /direct/:userId
│   ├── /group/:groupId
│   └── /new
├── /profile
│   ├── /me
│   └── /:userId
├── /settings
│   ├── /account
│   ├── /privacy
│   ├── /notifications
│   └── /appearance
└── /search
```

### 3.3 Component Hierarchy

```
App
├── Layout
│   ├── Navbar
│   │   ├── UserMenu
│   │   ├── NotificationBell
│   │   └── SearchBar
│   └── Sidebar
│       ├── ConversationList
│       │   └── ConversationItem
│       └── CreateChatButton
└── Routes
    ├── ChatView
    │   ├── ChatHeader
    │   ├── MessageList
    │   │   └── Message
    │   │       ├── MessageContent
    │   │       ├── MessageActions
    │   │       └── MessageReactions
    │   └── MessageInput
    │       ├── TextEditor
    │       ├── MediaUploader
    │       └── EmojiPicker
    ├── ProfileView
    │   ├── ProfileHeader
    │   ├── ProfileInfo
    │   └── ProfileActions
    └── SettingsView
        └── SettingsPanel
```

### 3.4 State Management

#### 3.4.1 Global State (Zustand)
```typescript
interface AppStore {
  // User state
  currentUser: User | null;
  isAuthenticated: boolean;
  
  // UI state
  theme: 'light' | 'dark' | 'system';
  sidebarOpen: boolean;
  activeConversation: string | null;
  
  // Connection state
  wsConnected: boolean;
  reconnecting: boolean;
  
  // Notifications
  notifications: Notification[];
  unreadCount: number;
}
```

#### 3.4.2 Server State (React Query)
- User data caching
- Conversation history pagination
- Optimistic updates for messages
- Background refetching for presence
- Infinite scroll for message history

### 3.5 WebSocket Integration

#### 3.5.1 Connection Management
```typescript
// Socket initialization
const socket = io('wss://api.chatconnect.com', {
  auth: { token: authToken },
  reconnection: true,
  reconnectionDelay: 1000,
  reconnectionAttempts: 5,
});

// Event listeners
socket.on('connect', handleConnect);
socket.on('disconnect', handleDisconnect);
socket.on('message:new', handleNewMessage);
socket.on('message:updated', handleMessageUpdate);
socket.on('typing:start', handleTypingStart);
socket.on('typing:stop', handleTypingStop);
socket.on('presence:update', handlePresenceUpdate);
```

#### 3.5.2 Event Handling
- **Connection Events**: connect, disconnect, reconnect
- **Message Events**: new, updated, deleted, read
- **Typing Events**: typing_start, typing_stop
- **Presence Events**: user_online, user_offline, user_away
- **Group Events**: member_joined, member_left, group_updated

---

## 4. Backend Specifications

### 4.1 API Architecture

#### 4.1.1 REST API Structure
```
/api/v1
├── /auth
│   ├── POST /register
│   ├── POST /login
│   ├── POST /logout
│   ├── POST /refresh-token
│   └── POST /reset-password
├── /users
│   ├── GET /:id
│   ├── PUT /:id
│   ├── GET /search
│   └── GET /:id/conversations
├── /conversations
│   ├── POST /
│   ├── GET /:id
│   ├── PUT /:id
│   ├── DELETE /:id
│   └── GET /:id/messages
├── /messages
│   ├── POST /
│   ├── GET /:id
│   ├── PUT /:id
│   ├── DELETE /:id
│   └── POST /:id/reactions
└── /media
    ├── POST /upload
    └── GET /:id
```

#### 4.1.2 WebSocket Events

**Client → Server**
- `message:send` - Send new message
- `message:edit` - Edit existing message
- `message:delete` - Delete message
- `message:read` - Mark message as read
- `typing:start` - User started typing
- `typing:stop` - User stopped typing
- `conversation:join` - Join conversation room
- `conversation:leave` - Leave conversation room

**Server → Client**
- `message:new` - New message received
- `message:updated` - Message was edited
- `message:deleted` - Message was deleted
- `message:read` - Message read by recipient
- `typing:start` - Other user typing
- `typing:stop` - Other user stopped typing
- `presence:update` - User presence changed
- `error` - Error occurred

### 4.2 Authentication & Authorization

#### 4.2.1 Authentication Strategy
```typescript
// JWT Token Structure
interface JWTPayload {
  userId: string;
  email: string;
  role: 'user' | 'admin';
  iat: number;
  exp: number;
}

// Token Configuration
const TOKEN_CONFIG = {
  accessTokenExpiry: '15m',
  refreshTokenExpiry: '7d',
  algorithm: 'RS256',
  issuer: 'chatconnect.com',
};
```

#### 4.2.2 Authorization Levels
- **Public**: Registration, login
- **Authenticated**: All chat operations
- **Owner**: Edit/delete own messages, update own profile
- **Admin**: User management, moderation, system configuration

#### 4.2.3 Security Measures
- Password hashing: bcrypt (salt rounds: 12)
- Rate limiting: 100 requests/minute per IP
- CORS: Whitelist specific origins
- XSS Protection: Content Security Policy headers
- SQL Injection: Parameterized queries via Prisma
- WebSocket Authentication: JWT token validation

### 4.3 Database Schema

#### 4.3.1 Prisma Schema
```prisma
// User Model
model User {
  id            String         @id @default(uuid())
  email         String         @unique
  username      String         @unique
  passwordHash  String
  displayName   String?
  avatarUrl     String?
  status        UserStatus     @default(OFFLINE)
  lastSeenAt    DateTime?
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt
  
  // Relations
  sentMessages      Message[]           @relation("SentMessages")
  conversations     ConversationMember[]
  messageReactions  MessageReaction[]
  
  @@index([email])
  @@index([username])
}

// Conversation Model
model Conversation {
  id          String              @id @default(uuid())
  type        ConversationType    // DIRECT, GROUP
  name        String?             // For group chats
  avatarUrl   String?
  createdAt   DateTime            @default(now())
  updatedAt   DateTime            @updatedAt
  
  // Relations
  members     ConversationMember[]
  messages    Message[]
  
  @@index([type])
  @@index([createdAt])
}

// ConversationMember Model
model ConversationMember {
  id              String       @id @default(uuid())
  conversationId  String
  userId          String
  role            MemberRole   @default(MEMBER) // ADMIN, MEMBER
  joinedAt        DateTime     @default(now())
  lastReadAt      DateTime?
  notificationsEnabled Boolean  @default(true)
  
  // Relations
  conversation    Conversation @relation(fields: [conversationId], references: [id], onDelete: Cascade)
  user            User         @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  @@unique([conversationId, userId])
  @@index([conversationId])
  @@index([userId])
}

// Message Model
model Message {
  id              String          @id @default(uuid())
  conversationId  String
  senderId        String
  content         String          @db.Text
  type            MessageType     @default(TEXT) // TEXT, IMAGE, VIDEO, FILE
  metadata        Json?           // File size, dimensions, etc.
  replyToId       String?
  editedAt        DateTime?
  deletedAt       DateTime?
  createdAt       DateTime        @default(now())
  
  // Relations
  conversation    Conversation    @relation(fields: [conversationId], references: [id], onDelete: Cascade)
  sender          User            @relation("SentMessages", fields: [senderId], references: [id], onDelete: Cascade)
  replyTo         Message?        @relation("MessageReplies", fields: [replyToId], references: [id])
  replies         Message[]       @relation("MessageReplies")
  reactions       MessageReaction[]
  readReceipts    ReadReceipt[]
  
  @@index([conversationId, createdAt])
  @@index([senderId])
  @@index([replyToId])
}

// MessageReaction Model
model MessageReaction {
  id         String   @id @default(uuid())
  messageId  String
  userId     String
  emoji      String
  createdAt  DateTime @default(now())
  
  // Relations
  message    Message  @relation(fields: [messageId], references: [id], onDelete: Cascade)
  user       User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  @@unique([messageId, userId, emoji])
  @@index([messageId])
}

// ReadReceipt Model
model ReadReceipt {
  id        String   @id @default(uuid())
  messageId String
  userId    String
  readAt    DateTime @default(now())
  
  // Relations
  message   Message  @relation(fields: [messageId], references: [id], onDelete: Cascade)
  
  @@unique([messageId, userId])
  @@index([messageId])
  @@index([userId])
}

// Enums
enum UserStatus {
  ONLINE
  OFFLINE
  AWAY
  DO_NOT_DISTURB
}

enum ConversationType {
  DIRECT
  GROUP
}

enum MemberRole {
  ADMIN
  MEMBER
}

enum MessageType {
  TEXT
  IMAGE
  VIDEO
  FILE
  SYSTEM
}
```

### 4.4 Caching Strategy

#### 4.4.1 Redis Cache Patterns
```typescript
// User presence cache
const PRESENCE_KEY = `presence:${userId}`;
const PRESENCE_TTL = 300; // 5 minutes

// Active conversations cache
const CONVERSATIONS_KEY = `conversations:${userId}`;
const CONVERSATIONS_TTL = 600; // 10 minutes

// Message cache (recent messages)
const MESSAGES_KEY = `messages:${conversationId}`;
const MESSAGES_TTL = 3600; // 1 hour

// Typing indicators (ephemeral)
const TYPING_KEY = `typing:${conversationId}:${userId}`;
const TYPING_TTL = 5; // 5 seconds
```

#### 4.4.2 Cache Invalidation
- **User Updates**: Invalidate user profile cache
- **New Messages**: Append to conversation cache, invalidate unread counts
- **Member Changes**: Invalidate conversation member list
- **Presence Updates**: Update presence cache with TTL refresh

### 4.5 Background Job Processing

#### 4.5.1 Job Types
```typescript
// Push notification job
interface PushNotificationJob {
  userId: string;
  title: string;
  body: string;
  data: Record<string, any>;
}

// Email notification job
interface EmailNotificationJob {
  to: string;
  subject: string;
  template: string;
  data: Record<string, any>;
}

// Media processing job
interface MediaProcessingJob {
  fileId: string;
  type: 'image' | 'video';
  operations: {
    resize?: { width: number; height: number };
    compress?: { quality: number };
    thumbnail?: boolean;
  };
}
```

#### 4.5.2 Job Scheduling
- **Immediate**: Push notifications, real-time alerts
- **Delayed**: Email digests (configurable delay)
- **Scheduled**: Cleanup jobs (daily), analytics aggregation (hourly)
- **Recurring**: Database backups (daily), cache warmup (every 6 hours)

---

## 5. Data Models

### 5.1 Entity Definitions

#### 5.1.1 User Entity
```typescript
interface User {
  id: string;                    // UUID
  email: string;                 // Unique, validated
  username: string;              // Unique, 3-30 chars, alphanumeric + underscore
  passwordHash: string;          // bcrypt hash
  displayName?: string;          // Optional, 1-50 chars
  avatarUrl?: string;           // S3 URL or null
  status: UserStatus;           // ONLINE | OFFLINE | AWAY | DO_NOT_DISTURB
  lastSeenAt?: Date;            // Last activity timestamp
  createdAt: Date;              // Registration date
  updatedAt: Date;              // Last profile update
}

// Validation Rules
const UserValidation = {
  email: z.string().email(),
  username: z.string().min(3).max(30).regex(/^[a-zA-Z0-9_]+$/),
  password: z.string().min(8).max(128).regex(/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/),
  displayName: z.string().min(1).max(50).optional(),
};
```

#### 5.1.2 Conversation Entity
```typescript
interface Conversation {
  id: string;                   // UUID
  type: ConversationType;       // DIRECT | GROUP
  name?: string;                // Required for GROUP, null for DIRECT
  avatarUrl?: string;           // Group avatar
  createdAt: Date;              // Creation timestamp
  updatedAt: Date;              // Last message timestamp
}

// Validation Rules
const ConversationValidation = {
  type: z.enum(['DIRECT', 'GROUP']),
  name: z.string().min(1).max(100).optional(),
};
```

#### 5.1.3 Message Entity
```typescript
interface Message {
  id: string;                   // UUID
  conversationId: string;       // Foreign key to Conversation
  senderId: string;             // Foreign key to User
  content: string;              // Message text or metadata
  type: MessageType;            // TEXT | IMAGE | VIDEO | FILE | SYSTEM
  metadata?: MessageMetadata;   // Additional data based on type
  replyToId?: string;           // Foreign key to parent Message
  editedAt?: Date;              // Last edit timestamp
  deletedAt?: Date;             // Soft delete timestamp
  createdAt: Date;              // Send timestamp
}

interface MessageMetadata {
  // For media messages
  fileName?: string;
  fileSize?: number;
  mimeType?: string;
  width?: number;
  height?: number;
  duration?: number;
  thumbnailUrl?: string;
  
  // For system messages
  systemAction?: 'member_joined' | 'member_left' | 'group_renamed';
  systemData?: Record<string, any>;
}

// Validation Rules
const MessageValidation = {
  content: z.string().min(1).max(10000),
  type: z.enum(['TEXT', 'IMAGE', 'VIDEO', 'FILE', 'SYSTEM']),
};
```

#### 5.1.4 ConversationMember Entity
```typescript
interface ConversationMember {
  id: string;                       // UUID
  conversationId: string;           // Foreign key to Conversation
  userId: string;                   // Foreign key to User
  role: MemberRole;                 // ADMIN | MEMBER
  joinedAt: Date;                   // Join timestamp
  lastReadAt?: Date;                // Last read message timestamp
  notificationsEnabled: boolean;    // Push notification preference
}

// Computed Fields
interface ConversationMemberExtended extends ConversationMember {
  unreadCount: number;              // Computed from messages
}
```

### 5.2 Relationships

```mermaid
erDiagram
    USER ||--o{ MESSAGE : sends
    USER ||--o{ CONVERSATION_MEMBER : "is member of"
    USER ||--o{ MESSAGE_REACTION : creates
    CONVERSATION ||--o{ CONVERSATION_MEMBER : has
    CONVERSATION ||--o{ MESSAGE : contains
    MESSAGE ||--o{ MESSAGE_REACTION : has
    MESSAGE ||--o{ READ_RECEIPT : has
    MESSAGE ||--o{ MESSAGE : "replies to"
    
    USER {
        uuid id PK
        string email UK
        string username UK
        string passwordHash
        string displayName
        string avatarUrl
        enum status
        timestamp lastSeenAt
        timestamp createdAt
        timestamp updatedAt
    }
    
    CONVERSATION {
        uuid id PK
        enum type
        string name
        string avatarUrl
        timestamp createdAt
        timestamp updatedAt
    }
    
    CONVERSATION_MEMBER {
        uuid id PK
        uuid conversationId FK
        uuid userId FK
        enum role
        timestamp joinedAt
        timestamp lastReadAt
        boolean notificationsEnabled
    }
    
    MESSAGE {
        uuid id PK
        uuid conversationId FK
        uuid senderId FK
        text content
        enum type
        json metadata
        uuid replyToId FK
        timestamp editedAt
        timestamp deletedAt
        timestamp createdAt
    }
    
    MESSAGE_REACTION {
        uuid id PK
        uuid messageId FK
        uuid userId FK
        string emoji
        timestamp createdAt
    }
    
    READ_RECEIPT {
        uuid id PK
        uuid messageId FK
        uuid userId FK
        timestamp readAt
    }
```

### 5.3 Indexes

```sql
-- User indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_status ON users(status);

-- Conversation indexes
CREATE INDEX idx_conversations_type ON conversations(type);
CREATE INDEX idx_conversations_updated_at ON conversations(updated_at DESC);

-- ConversationMember indexes
CREATE INDEX idx_conversation_members_conversation ON conversation_members(conversation_id);
CREATE INDEX idx_conversation_members_user ON conversation_members(user_id);
CREATE UNIQUE INDEX idx_conversation_members_unique ON conversation_members(conversation_id, user_id);

-- Message indexes
CREATE INDEX idx_messages_conversation_created ON messages(conversation_id, created_at DESC);
CREATE INDEX idx_messages_sender ON messages(sender_id);
CREATE INDEX idx_messages_reply_to ON messages(reply_to_id);
CREATE INDEX idx_messages_type ON messages(type);

-- MessageReaction indexes
CREATE INDEX idx_message_reactions_message ON message_reactions(message_id);
CREATE UNIQUE INDEX idx_message_reactions_unique ON message_reactions(message_id, user_id, emoji);

-- ReadReceipt indexes
CREATE INDEX idx_read_receipts_message ON read_receipts(message_id);
CREATE INDEX idx_read_receipts_user ON read_receipts(user_id);
CREATE UNIQUE INDEX idx_read_receipts_unique ON read_receipts(message_id, user_id);
```

---

## 6. API Specifications

### 6.1 REST API Endpoints

#### 6.1.1 Authentication Endpoints

**POST /api/v1/auth/register**
```typescript
// Request
{
  email: string;
  username: string;
  password: string;
  displayName?: string;
}

// Response (201 Created)
{
  user: {
    id: string;
    email: string;
    username: string;
    displayName: string | null;
    avatarUrl: string | null;
    createdAt: string;
  };
  tokens: {
    accessToken: string;
    refreshToken: string;
  };
}

// Errors
400 Bad Request - Invalid input
409 Conflict - Email or username already exists
```

**POST /api/v1/auth/login**
```typescript
// Request
{
  email: string;
  password: string;
}

// Response (200 OK)
{
  user: User;
  tokens: {
    accessToken: string;
    refreshToken: string;
  };
}

// Errors
400 Bad Request - Invalid input
401 Unauthorized - Invalid credentials
429 Too Many Requests - Rate limit exceeded
```

**POST /api/v1/auth/refresh-token**
```typescript
// Request
{
  refreshToken: string;
}

// Response (200 OK)
{
  accessToken: string;
  refreshToken: string;
}

// Errors
401 Unauthorized - Invalid or expired refresh token
```

#### 6.1.2 User Endpoints

**GET /api/v1/users/:id**
```typescript
// Headers
Authorization: Bearer <accessToken>

// Response (200 OK)
{
  id: string;
  email: string;
  username: string;
  displayName: string | null;
  avatarUrl: string | null;
  status: UserStatus;
  lastSeenAt: string | null;
  createdAt: string;
}

// Errors
401 Unauthorized - Missing or invalid token
404 Not Found - User does not exist
```

**PUT /api/v1/users/:id**
```typescript
// Headers
Authorization: Bearer <accessToken>

// Request
{
  displayName?: string;
  avatarUrl?: string;
  status?: UserStatus;
}

// Response (200 OK)
{
  user: User;
}

// Errors
401 Unauthorized - Not the user or admin
403 Forbidden - Cannot update another user
422 Unprocessable Entity - Validation errors
```

**GET /api/v1/users/search?q={query}&limit={limit}**
```typescript
// Headers
Authorization: Bearer <accessToken>

// Query Parameters
q: string;          // Search query
limit?: number;     // Max results (default: 20, max: 100)

// Response (200 OK)
{
  users: User[];
  total: number;
}

// Errors
401 Unauthorized
400 Bad Request - Invalid query parameters
```

#### 6.1.3 Conversation Endpoints

**POST /api/v1/conversations**
```typescript
// Headers
Authorization: Bearer <accessToken>

// Request
{
  type: 'DIRECT' | 'GROUP';
  memberIds: string[];          // User IDs to add
  name?: string;                // Required for GROUP
}

// Response (201 Created)
{
  conversation: Conversation & {
    members: ConversationMember[];
  };
}

// Errors
401 Unauthorized
400 Bad Request - Invalid input
409 Conflict - Direct conversation already exists
```

**GET /api/v1/conversations/:id**
```typescript
// Headers
Authorization: Bearer <accessToken>

// Response (200 OK)
{
  id: string;
  type: ConversationType;
  name: string | null;
  avatarUrl: string | null;
  members: Array<{
    id: string;
    userId: string;
    user: User;
    role: MemberRole;
    joinedAt: string;
  }>;
  createdAt: string;
  updatedAt: string;
}

// Errors
401 Unauthorized
403 Forbidden - Not a member
404 Not Found
```

**GET /api/v1/conversations/:id/messages?before={cursor}&limit={limit}**
```typescript
// Headers
Authorization: Bearer <accessToken>

// Query Parameters
before?: string;    // Message ID cursor for pagination
limit?: number;     // Max results (default: 50, max: 100)

// Response (200 OK)
{
  messages: Message[];
  hasMore: boolean;
  nextCursor: string | null;
}

// Errors
401 Unauthorized
403 Forbidden - Not a member
404 Not Found
```

#### 6.1.4 Message Endpoints

**POST /api/v1/messages**
```typescript
// Headers
Authorization: Bearer <accessToken>

// Request
{
  conversationId: string;
  content: string;
  type: MessageType;
  replyToId?: string;
  metadata?: MessageMetadata;
}

// Response (201 Created)
{
  message: Message;
}

// Errors
401 Unauthorized
403 Forbidden - Not a member
400 Bad Request - Invalid input
413 Payload Too Large - Content exceeds limit
```

**PUT /api/v1/messages/:id**
```typescript
// Headers
Authorization: Bearer <accessToken>

// Request
{
  content: string;
}

// Response (200 OK)
{
  message: Message;
}

// Errors
401 Unauthorized
403 Forbidden - Not the sender
404 Not Found
410 Gone - Message deleted
```

**DELETE /api/v1/messages/:id**
```typescript
// Headers
Authorization: Bearer <accessToken>

// Response (204 No Content)

// Errors
401 Unauthorized
403 Forbidden - Not the sender or admin
404 Not Found
```

**POST /api/v1/messages/:id/reactions**
```typescript
// Headers
Authorization: Bearer <accessToken>

// Request
{
  emoji: string;  // Unicode emoji
}

// Response (201 Created)
{
  reaction: MessageReaction;
}

// Errors
401 Unauthorized
403 Forbidden - Not a conversation member
404 Not Found - Message does not exist
409 Conflict - Reaction already exists
```

#### 6.1.5 Media Endpoints

**POST /api/v1/media/upload**
```typescript
// Headers
Authorization: Bearer <accessToken>
Content-Type: multipart/form-data

// Request (Form Data)
file: File;                    // Max 100MB
conversationId: string;

// Response (201 Created)
{
  id: string;
  url: string;
  thumbnailUrl?: string;
  fileName: string;
  fileSize: number;
  mimeType: string;
  metadata: {
    width?: number;
    height?: number;
    duration?: number;
  };
}

// Errors
401 Unauthorized
403 Forbidden - Not a conversation member
413 Payload Too Large - File exceeds 100MB
415 Unsupported Media Type - Invalid file type
```

### 6.2 WebSocket Event Specifications

#### 6.2.1 Connection

**Event: connect**
```typescript
// Client sends auth token
socket.auth = { token: string };

// Server responds
socket.emit('authenticated', { userId: string });

// Or on error
socket.emit('error', { message: 'Authentication failed' });
```

#### 6.2.2 Messaging Events

**Event: message:send**
```typescript
// Client → Server
{
  conversationId: string;
  content: string;
  type: MessageType;
  replyToId?: string;
  tempId: string;  // Client-generated temporary ID
}

// Server → Client (acknowledgment)
{
  tempId: string;
  message: Message;
}

// Server → All Members
{
  event: 'message:new',
  data: Message;
}
```

**Event: message:edit**
```typescript
// Client → Server
{
  messageId: string;
  content: string;
}

// Server → All Members
{
  event: 'message:updated',
  data: Message;
}
```

**Event: message:delete**
```typescript
// Client → Server
{
  messageId: string;
}

// Server → All Members
{
  event: 'message:deleted',
  data: {
    messageId: string;
    conversationId: string;
  };
}
```

**Event: message:read**
```typescript
// Client → Server
{
  messageIds: string[];
}

// Server → Sender
{
  event: 'message:read',
  data: {
    messageIds: string[];
    readBy: string;  // User ID
    readAt: string;  // ISO timestamp
  };
}
```

#### 6.2.3 Typing Indicators

**Event: typing:start**
```typescript
// Client → Server
{
  conversationId: string;
}

// Server → Other Members
{
  event: 'typing:start',
  data: {
    conversationId: string;
    userId: string;
    username: string;
  };
}
```

**Event: typing:stop**
```typescript
// Client → Server
{
  conversationId: string;
}

// Server → Other Members
{
  event: 'typing:stop',
  data: {
    conversationId: string;
    userId: string;
  };
}
```

#### 6.2.4 Presence Events

**Event: presence:update**
```typescript
// Server → All Connected Users
{
  event: 'presence:update',
  data: {
    userId: string;
    status: UserStatus;
    lastSeenAt: string | null;
  };
}
```

### 6.3 Error Handling

#### 6.3.1 HTTP Error Response Format
```typescript
interface ErrorResponse {
  error: {
    code: string;              // Machine-readable error code
    message: string;           // Human-readable message
    details?: Record<string, any>;  // Additional context
    requestId: string;         // Trace ID for debugging
  };
}

// Example
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": {
      "fields": {
        "email": "Invalid email format",
        "password": "Password must be at least 8 characters"
      }
    },
    "requestId": "req_abc123"
  }
}
```

#### 6.3.2 Standard Error Codes
| Code | HTTP Status | Description |
|------|-------------|-------------|
| UNAUTHORIZED | 401 | Missing or invalid authentication |
| FORBIDDEN | 403 | Insufficient permissions |
| NOT_FOUND | 404 | Resource does not exist |
| CONFLICT | 409 | Resource already exists |
| VALIDATION_ERROR | 400 | Invalid input data |
| RATE_LIMIT_EXCEEDED | 429 | Too many requests |
| INTERNAL_ERROR | 500 | Server error |
| SERVICE_UNAVAILABLE | 503 | Service temporarily unavailable |

#### 6.3.3 WebSocket Error Events
```typescript
socket.on('error', (error: {
  code: string;
  message: string;
  details?: any;
}) => {
  // Handle error
});

// Common WebSocket errors
const WS_ERRORS = {
  AUTH_FAILED: 'Authentication failed',
  NOT_MEMBER: 'Not a conversation member',
  MESSAGE_TOO_LARGE: 'Message exceeds size limit',
  RATE_LIMITED: 'Too many messages',
};
```

---

## 7. Non-Functional Requirements

### 7.1 Performance Requirements

#### 7.1.1 Response Time Targets
| Operation | Target | Max |
|-----------|--------|-----|
| API Response (P95) | < 200ms | < 500ms |
| Message Delivery | < 100ms | < 300ms |
| Page Load (TTI) | < 3s | < 5s |
| WebSocket Connection | < 500ms | < 1s |
| Database Query (P95) | < 50ms | < 200ms |
| File Upload (10MB) | < 5s | < 15s |

#### 7.1.2 Throughput Targets
- **Concurrent Users**: 10,000+ per server instance
- **Messages/Second**: 5,000+ system-wide
- **API Requests/Second**: 10,000+ system-wide
- **WebSocket Connections**: 50,000+ per server instance (with clustering)

#### 7.1.3 Scalability
- **Horizontal Scaling**: Stateless API servers, WebSocket servers with Redis adapter
- **Database Scaling**: Read replicas for queries, connection pooling
- **File Storage**: CDN for media delivery, lazy loading
- **Caching**: Multi-level (browser, CDN, Redis)

### 7.2 Security Requirements

#### 7.2.1 Authentication & Authorization
- **Password Policy**: Min 8 chars, uppercase, lowercase, number
- **Token Security**: JWT with RS256, short-lived access tokens (15min)
- **Session Management**: Refresh token rotation, device tracking
- **OAuth 2.0**: Support for Google, GitHub providers

#### 7.2.2 Data Protection
- **Encryption at Rest**: AES-256 for sensitive data
- **Encryption in Transit**: TLS 1.3 for all connections
- **End-to-End Encryption**: Optional for private conversations (future)
- **PII Protection**: Hash/salt passwords, encrypt emails

#### 7.2.3 API Security
- **Rate Limiting**: 100 req/min per user, 1000 req/min per IP
- **CORS**: Whitelist specific origins
- **Input Validation**: Sanitize all inputs, parameterized queries
- **CSRF Protection**: SameSite cookies, CSRF tokens
- **XSS Protection**: CSP headers, output encoding

#### 7.2.4 Monitoring & Auditing
- **Audit Logs**: Track authentication, authorization, data access
- **Security Events**: Failed logins, unusual activity
- **Vulnerability Scanning**: Weekly automated scans
- **Penetration Testing**: Quarterly external audits

### 7.3 Reliability & Availability

#### 7.3.1 Uptime Targets
- **System Availability**: 99.9% (< 8.76 hours downtime/year)
- **Planned Maintenance**: < 4 hours/month, off-peak hours
- **Recovery Time Objective (RTO)**: < 1 hour
- **Recovery Point Objective (RPO)**: < 15 minutes

#### 7.3.2 Fault Tolerance
- **Load Balancing**: Active-active with health checks
- **Database**: Multi-AZ deployment, automated failover
- **Message Queue**: Persistent messages, acknowledgment-based delivery
- **Circuit Breakers**: Prevent cascade failures

#### 7.3.3 Backup & Recovery
- **Database Backups**: Daily full, hourly incremental
- **File Backups**: Versioning enabled, 90-day retention
- **Configuration Backups**: Version-controlled infrastructure as code
- **Disaster Recovery**: Multi-region replication (production)

### 7.4 Monitoring & Observability

#### 7.4.1 Metrics Collection
```typescript
// Application Metrics
const metrics = {
  // Performance
  'http.request.duration': Histogram,
  'ws.message.latency': Histogram,
  'db.query.duration': Histogram,
  
  // Business
  'messages.sent': Counter,
  'users.active': Gauge,
  'conversations.created': Counter,
  
  // Infrastructure
  'cpu.usage': Gauge,
  'memory.usage': Gauge,
  'disk.io': Gauge,
  
  // Errors
  'errors.total': Counter,
  'errors.by_type': Counter,
};
```

#### 7.4.2 Logging Strategy
```typescript
// Log Levels
enum LogLevel {
  ERROR = 'error',     // System errors, exceptions
  WARN = 'warn',       // Degraded performance, retries
  INFO = 'info',       // Important events (login, message sent)
  DEBUG = 'debug',     // Detailed debugging (development only)
}

// Log Format (JSON)
interface LogEntry {
  timestamp: string;
  level: LogLevel;
  message: string;
  service: string;
  requestId?: string;
  userId?: string;
  metadata?: Record<string, any>;
  stack?: string;
}
```

#### 7.4.3 Alerting Rules
| Alert | Condition | Severity | Notification |
|-------|-----------|----------|--------------|
| High Error Rate | > 1% errors in 5min | Critical | PagerDuty |
| Slow Response | P95 > 1s for 10min | High | Slack |
| High CPU | > 80% for 15min | Medium | Email |
| Database Lag | Replication lag > 10s | High | Slack |
| Low Disk Space | < 20% free | Medium | Email |
| WebSocket Failures | > 5% failures in 5min | Critical | PagerDuty |

#### 7.4.4 Dashboards
- **System Overview**: CPU, memory, disk, network
- **Application**: Request rate, latency, error rate
- **Business**: Active users, messages sent, conversations created
- **WebSocket**: Connections, message latency, errors
- **Database**: Query performance, connection pool, replication lag

### 7.5 Testing Requirements

#### 7.5.1 Unit Testing
- **Coverage Target**: > 80% code coverage
- **Framework**: Jest (backend), Vitest (frontend)
- **Scope**: Individual functions, components, utilities
- **Execution**: On every commit (CI/CD)

#### 7.5.2 Integration Testing
- **Framework**: Supertest (API), Playwright (E2E)
- **Scope**: API endpoints, database interactions, WebSocket events
- **Test Data**: Isolated test database, fixtures
- **Execution**: On pull requests

#### 7.5.3 End-to-End Testing
- **Framework**: Playwright
- **Scope**: Critical user flows (login, send message, create group)
- **Environment**: Staging
- **Execution**: Before production deployment

#### 7.5.4 Performance Testing
- **Framework**: k6, Artillery
- **Scope**: Load testing, stress testing, spike testing
- **Scenarios**:
  - 10,000 concurrent WebSocket connections
  - 5,000 messages/second
  - 1 million messages stored
- **Execution**: Weekly, before major releases

#### 7.5.5 Security Testing
- **Static Analysis**: SonarQube, ESLint security plugins
- **Dependency Scanning**: npm audit, Snyk
- **Penetration Testing**: Quarterly by security firm
- **Vulnerability Assessment**: Weekly automated scans

---

## 8. Deployment & Operations

### 8.1 Deployment Architecture

#### 8.1.1 Environment Strategy
```
Development → Staging → Production
```

| Environment | Purpose | Infrastructure |
|-------------|---------|----------------|
| Development | Local development | Docker Compose |
| Staging | Pre-production testing | Single cluster |
| Production | Live service | Multi-region, HA |

#### 8.1.2 Container Configuration
```dockerfile
# Backend Dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
RUN npm prune --production

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package.json ./
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

#### 8.1.3 Kubernetes Deployment
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chatconnect-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: chatconnect-api
  template:
    metadata:
      labels:
        app: chatconnect-api
    spec:
      containers:
      - name: api
        image: chatconnect/api:latest
        ports:
        - containerPort: 3000
        env:
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: db-credentials
              key: url
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
```

### 8.2 CI/CD Pipeline

#### 8.2.1 Pipeline Stages
```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main, staging]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm run lint
      - run: npm run test
      - run: npm run test:e2e
  
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: docker/build-push-action@v4
        with:
          push: true
          tags: chatconnect/api:${{ github.sha }}
  
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - uses: azure/k8s-deploy@v4
        with:
          manifests: k8s/
          images: chatconnect/api:${{ github.sha }}
```

### 8.3 Operational Procedures

#### 8.3.1 Rollback Strategy
- **Automated**: Rollback on failed health checks (< 95% success rate)
- **Manual**: One-click rollback to previous version
- **Database**: Backward-compatible migrations, no data loss

#### 8.3.2 Scaling Policies
```yaml
# Horizontal Pod Autoscaler
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: chatconnect-api-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: chatconnect-api
  minReplicas: 3
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

#### 8.3.3 Maintenance Windows
- **Scheduled**: Sunday 2-6 AM UTC
- **Notification**: 48 hours advance notice
- **Duration**: < 4 hours
- **Rollback Plan**: Always available

---

## 9. Success Criteria

### 9.1 Technical Success Metrics
- [ ] All APIs respond within 200ms (P95)
- [ ] Message delivery latency < 100ms (P95)
- [ ] System uptime > 99.9%
- [ ] Zero data loss events
- [ ] < 0.1% error rate
- [ ] Support 10,000+ concurrent users
- [ ] Database queries < 50ms (P95)
- [ ] Unit test coverage > 80%

### 9.2 Business Success Metrics
- [ ] User registration flow completion > 80%
- [ ] Daily active users growth
- [ ] Average session duration > 10 minutes
- [ ] Message delivery success rate > 99.99%
- [ ] User retention rate > 60% (30-day)
- [ ] Feature adoption rate > 50%

### 9.3 Security Success Metrics
- [ ] Zero critical security vulnerabilities
- [ ] All data encrypted in transit and at rest
- [ ] Password policy enforcement 100%
- [ ] Successful security audit with no high-risk findings
- [ ] Incident response time < 1 hour

---

## 10. Assumptions & Constraints

### 10.1 Assumptions
- Users have modern browsers (Chrome 90+, Firefox 88+, Safari 14+)
- Stable internet connection (minimum 1 Mbps)
- Users accept cookies and local storage
- Mobile devices running iOS 14+ or Android 10+
- Average message size < 1KB (text messages)
- Average file upload size < 10MB

### 10.2 Technical Constraints
- WebSocket connections limited by server resources
- File uploads capped at 100MB
- Message history limited to 1 year (archived after)
- Group chat limited to 500 participants
- API rate limits: 100 requests/minute per user
- Message content limited to 10,000 characters

### 10.3 Business Constraints
- Budget: Infrastructure costs < $5,000/month (initial)
- Timeline: MVP delivery in 12 weeks
- Team: 3-5 developers
- Compliance: GDPR, CCPA compliance required
- Support: 24/7 on-call rotation for critical issues

---

## 11. Future Enhancements

### 11.1 Roadmap (3-6 months)
- [ ] Voice calling (WebRTC)
- [ ] Video calling (1-on-1)
- [ ] Screen sharing
- [ ] Message translation (auto-detect)
- [ ] Custom emoji and stickers
- [ ] Message scheduling
- [ ] Advanced search (semantic)

### 11.2 Roadmap (6-12 months)
- [ ] End-to-end encryption (all conversations)
- [ ] Self-destructing messages
- [ ] Public channels and communities
- [ ] Bot marketplace
- [ ] Workflow automation
- [ ] Analytics dashboard for admins
- [ ] Mobile apps (native iOS/Android)

### 11.3 AI/Agent Integration
- [ ] Smart reply suggestions
- [ ] Message summarization
- [ ] Sentiment analysis
- [ ] Spam detection and filtering
- [ ] Chatbot framework for developers
- [ ] Voice-to-text transcription
- [ ] Content moderation

---

## 12. Appendices

### 12.1 Glossary
- **WebSocket**: Full-duplex communication protocol over TCP
- **JWT**: JSON Web Token for stateless authentication
- **Presence**: User's online/offline/away status
- **Read Receipt**: Confirmation that message was read
- **Typing Indicator**: Shows when user is typing
- **Message Threading**: Replying to specific messages
- **Rate Limiting**: Throttling requests to prevent abuse

### 12.2 References
- [WebSocket Protocol (RFC 6455)](https://tools.ietf.org/html/rfc6455)
- [JWT Best Practices](https://tools.ietf.org/html/rfc8725)
- [OWASP Security Guidelines](https://owasp.org/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Redis Documentation](https://redis.io/documentation)
- [Socket.io Documentation](https://socket.io/docs/)
- [React Documentation](https://react.dev/)

### 12.3 Contact Information
- **Product Owner**: [To be assigned]
- **Tech Lead**: [To be assigned]
- **DevOps Lead**: [To be assigned]
- **Security Lead**: [To be assigned]

---

## Document Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | | | |
| Tech Lead | | | |
| Engineering Manager | | | |
| Security Lead | | | |

---

**End of Service Contract**
