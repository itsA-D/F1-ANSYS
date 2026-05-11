# 🏎️ F1 Team-Based Car Design & Race Platform - Technical Documentation

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [How to Run](#how-to-run)
- [How Everything Works](#how-everything-works)
- [Key Features](#key-features)

---

## 🎯 Project Overview

A **real-time, team-driven car design and race simulation platform** built on a Discord-like architecture. This platform enables teams to collaboratively design Formula 1 cars using an interactive canvas-based system and compete in strategic race simulations.

**Core Philosophy:**
- Design trade-offs and team coordination over realistic physics
- Deterministic simulation with emergent risk properties
- Canvas-based visual design with structured JSON representation
- Real-time collaboration with voice communication

---

## 🏗️ Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Next.js Frontend]
        B[React 19 Components]
        C[Canvas Design System]
        D[LiveKit Voice Client]
    end
    
    subgraph "Communication Layer"
        E[Socket.io Client]
        F[LiveKit WebRTC]
        G[REST API Calls]
    end
    
    subgraph "Server Layer"
        H[Next.js API Routes]
        I[Socket.io Server]
        J[LiveKit Server SDK]
    end
    
    subgraph "Data Layer"
        K[Prisma ORM]
        L[PostgreSQL Database]
    end
    
    subgraph "External Services"
        M[Clerk Authentication]
        N[UploadThing File Storage]
        O[LiveKit Cloud]
    end
    
    A --> B
    B --> C
    A --> D
    A --> E
    A --> G
    
    E --> I
    D --> F
    G --> H
    F --> J
    
    H --> K
    I --> K
    J --> O
    K --> L
    
    A --> M
    A --> N
    D --> O
    
    style A fill:#4CAF50
    style L fill:#2196F3
    style M fill:#FF9800
    style O fill:#9C27B0
```

### Application Flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as Clerk Auth
    participant F as Frontend
    participant API as API Routes
    participant S as Socket.io
    participant LK as LiveKit
    participant DB as PostgreSQL
    
    U->>C: Login/Register
    C->>F: Auth Token
    F->>API: Create/Join Server
    API->>DB: Store Server Data
    F->>S: Connect WebSocket
    F->>LK: Join Voice Room
    
    U->>F: Design Car (Canvas)
    F->>S: Broadcast Design Updates
    S->>F: Sync to Team Members
    
    U->>F: Submit Design (Moderator)
    F->>API: POST Design
    API->>DB: Store Car Design
    
    U->>F: Start Race
    F->>API: Initialize Race
    API->>DB: Fetch Designs
    API->>F: Race Simulation Data
    F->>S: Broadcast Race Updates
```

---

## 🛠️ Tech Stack

### **Frontend Technologies**

| Technology | Version | Purpose |
|------------|---------|---------|
| **Next.js** | 16.1.1 | React framework with App Router, SSR, and API routes |
| **React** | 19.2.3 | UI component library with React Compiler enabled |
| **TypeScript** | ^5 | Type-safe development |
| **Tailwind CSS** | ^4 | Utility-first CSS framework |
| **Konva.js** | ^10.0.12 | Canvas-based car design system |
| **React Konva** | ^19.2.1 | React bindings for Konva |
| **Three.js** | ^0.182.0 | 3D car model rendering |
| **@react-three/fiber** | ^9.5.0 | React renderer for Three.js |
| **@react-three/drei** | ^10.7.7 | Three.js helpers and abstractions |

### **Real-Time Communication**

| Technology | Version | Purpose |
|------------|---------|---------|
| **LiveKit** | ^2.16.1 (client) | WebRTC-based voice and video communication |
| **@livekit/components-react** | ^2.9.17 | Pre-built LiveKit React components |
| **livekit-server-sdk** | ^2.15.0 | Server-side LiveKit integration |
| **Socket.io** | ^4.8.3 | Real-time bidirectional event-based communication |
| **socket.io-client** | ^4.8.3 | Client-side Socket.io |

### **Backend & Database**

| Technology | Version | Purpose |
|------------|---------|---------|
| **Prisma** | ^6.19.1 | Type-safe ORM for database operations |
| **PostgreSQL** | - | Relational database (via Prisma) |
| **@prisma/client** | ^6.19.1 | Auto-generated database client |

### **Authentication & File Upload**

| Technology | Version | Purpose |
|------------|---------|---------|
| **Clerk** | ^6.36.5 | User authentication and management |
| **@clerk/themes** | ^2.4.47 | Pre-built Clerk UI themes |
| **UploadThing** | ^7.7.4 | File upload service |
| **@uploadthing/react** | ^7.3.3 | React components for UploadThing |

### **UI Component Libraries**

| Technology | Purpose |
|------------|---------|
| **Radix UI** | Unstyled, accessible UI primitives (40+ components) |
| **Lucide React** | Icon library |
| **Shadcn/ui** | Re-usable components built on Radix UI |
| **Sonner** | Toast notifications |
| **Recharts** | Data visualization for race analytics |

### **State Management & Data Fetching**

| Technology | Version | Purpose |
|------------|---------|---------|
| **Zustand** | ^5.0.9 | Lightweight state management |
| **@tanstack/react-query** | ^5.90.16 | Server state management and caching |
| **React Hook Form** | ^7.69.0 | Form state management |
| **Zod** | ^4.2.1 | Schema validation |

### **Additional Libraries**

- **axios** - HTTP client
- **date-fns** - Date manipulation
- **emoji-mart** - Emoji picker
- **html-to-image** - Canvas export functionality
- **react-dropzone** - File drag-and-drop
- **react-resizable-panels** - Resizable layout panels
- **uuid** - Unique identifier generation

---

## 📁 Project Structure

```
F1-main/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Authentication routes
│   │   ├── sign-in/[[...sign-in]]/
│   │   └── sign-up/[[...sign-up]]/
│   ├── (invite)/                 # Server invite system
│   │   └── invite/[inviteCode]/
│   ├── (main)/                   # Main application
│   │   ├── servers/[serverId]/  # Server-specific pages
│   │   │   ├── channels/[channelId]/
│   │   │   └── conversations/[memberId]/
│   │   └── layout.tsx
│   ├── (setup)/                  # Initial user setup
│   │   └── page.tsx
│   ├── api/                      # API routes
│   │   ├── channels/             # Channel CRUD operations
│   │   ├── direct-messages/      # Direct messaging
│   │   ├── livekit/              # LiveKit token generation
│   │   ├── members/              # Member management
│   │   ├── messages/             # Channel messages
│   │   ├── servers/              # Server operations
│   │   └── uploadthing/          # File upload handlers
│   ├── globals.css               # Global styles
│   ├── layout.tsx                # Root layout
│   └── favicon.ico
│
├── components/                   # React components
│   ├── chat/                     # Chat-related components
│   │   ├── chat-header.tsx
│   │   ├── chat-input.tsx
│   │   ├── chat-item.tsx
│   │   ├── chat-messages.tsx
│   │   └── chat-video-button.tsx
│   ├── modals/                   # Modal dialogs (17 modals)
│   │   ├── create-server-modal.tsx
│   │   ├── create-channel-modal.tsx
│   │   ├── delete-server-modal.tsx
│   │   ├── edit-server-modal.tsx
│   │   ├── invite-modal.tsx
│   │   ├── members-modal.tsx
│   │   ├── message-file-modal.tsx
│   │   └── ...
│   ├── navigation/               # Navigation components
│   │   ├── navigation-action.tsx
│   │   ├── navigation-item.tsx
│   │   ├── navigation-sidebar.tsx
│   │   └── ...
│   ├── providers/                # Context providers
│   │   ├── modal-provider.tsx
│   │   ├── query-provider.tsx
│   │   ├── socket-provider.tsx
│   │   └── theme-provider.tsx
│   ├── server/                   # Server-specific components
│   │   ├── server-channel.tsx
│   │   ├── server-header.tsx
│   │   ├── server-member.tsx
│   │   ├── server-search.tsx
│   │   ├── server-section.tsx
│   │   └── server-sidebar.tsx
│   ├── ui/                       # Reusable UI components (55 components)
│   │   ├── button.tsx
│   │   ├── dialog.tsx
│   │   ├── input.tsx
│   │   ├── slider.tsx
│   │   └── ...
│   ├── DeveloperButton.tsx       # Developer utilities
│   ├── emoji-picker.tsx
│   ├── file-upload.tsx
│   ├── media-rooms.tsx           # LiveKit media rooms
│   ├── mobile-toggle.tsx
│   ├── socket-indicator.tsx
│   └── user-avatar.tsx
│
├── hooks/                        # Custom React hooks
│   ├── use-chat-query.ts         # Infinite scroll chat messages
│   ├── use-chat-scroll.ts        # Auto-scroll behavior
│   ├── use-chat-socket.ts        # Real-time message updates
│   ├── use-mobile.ts             # Mobile detection
│   ├── use-modal-store.ts        # Modal state management
│   └── use-origin.ts             # Get window origin
│
├── lib/                          # Utility functions
│   ├── conversation.ts           # Conversation helpers
│   ├── current-profile-pages.ts  # Profile fetching (Pages Router)
│   ├── current-profile.ts        # Profile fetching (App Router)
│   ├── db.ts                     # Prisma client singleton
│   ├── initial-profile.ts        # User initialization
│   ├── uploadthing.ts            # UploadThing configuration
│   └── utils.ts                  # General utilities
│
├── pages/                        # Pages Router (for Socket.io)
│   └── api/
│       └── socket/
│           ├── direct-messages/
│           ├── io.ts             # Socket.io server initialization
│           └── messages/
│
├── prisma/                       # Database schema
│   └── schema.prisma             # Prisma schema definition
│
├── public/                       # Static assets
│   ├── images/
│   └── ...
│
├── .gitignore
├── .npmrc
├── components.json               # Shadcn/ui configuration
├── eslint.config.mjs
├── next.config.ts                # Next.js configuration
├── package.json
├── postcss.config.mjs
├── prisma.config.ts
├── proxy.ts                      # Proxy configuration
├── tsconfig.json
├── types.ts                      # Global type definitions
├── Doc_h.md                      # This documentation file
└── README.md                     # Project README
```

---

## 🗄️ Database Schema

The application uses **PostgreSQL** with **Prisma ORM**. Here's the data model:

### Entity Relationship Diagram

```mermaid
erDiagram
    Profile ||--o{ Server : creates
    Profile ||--o{ Member : has
    Profile ||--o{ Channel : creates
    
    Server ||--o{ Member : contains
    Server ||--o{ Channel : has
    
    Member ||--o{ Message : sends
    Member ||--o{ DirectMessage : sends
    Member ||--o{ Conversation : initiates
    Member ||--o{ Conversation : receives
    
    Channel ||--o{ Message : contains
    
    Conversation ||--o{ DirectMessage : contains
    
    Profile {
        String id PK
        String userId UK
        String name
        String imageUrl
        String email
        DateTime createdAt
        DateTime updatedAt
    }
    
    Server {
        String id PK
        String name
        String imageUrl
        String inviteCode UK
        String profileId FK
        DateTime createdAt
        DateTime updatedAt
    }
    
    Member {
        String id PK
        MemberRole role
        String profileId FK
        String serverId FK
        DateTime createdAt
        DateTime updatedAt
    }
    
    Channel {
        String id PK
        String name
        ChannelType type
        String profileId FK
        String serverId FK
        DateTime createdAt
        DateTime updatedAt
    }
    
    Message {
        String id PK
        String content
        String fileUrl
        String memberId FK
        String channelId FK
        Boolean deleted
        DateTime createdAt
        DateTime updatedAt
    }
    
    Conversation {
        String id PK
        String memberOneId FK
        String memberTwoId FK
    }
    
    DirectMessage {
        String id PK
        String content
        String fileUrl
        String memberId FK
        String conversationId FK
        Boolean deleted
        DateTime createdAt
        DateTime updatedAt
    }
```

### Key Models

#### **Profile**
- Represents a user in the system
- Linked to Clerk authentication via `userId`
- Can create multiple servers and be a member of many

#### **Server**
- Discord-like team workspace
- Has unique invite code for joining
- Contains channels and members

#### **Member**
- Junction between Profile and Server
- Roles: `ADMIN`, `MODERATOR`, `GUEST`
- Only `MODERATOR` can submit car designs

#### **Channel**
- Communication channels within a server
- Types: `TEXT`, `AUDIO`, `VIDEO`
- Contains messages

#### **Message & DirectMessage**
- Text and file-based communication
- Soft delete support (`deleted` flag)
- Real-time updates via Socket.io

#### **Conversation**
- One-to-one direct messaging between members
- Unique constraint on member pairs

---

## 🚀 How to Run

### Prerequisites

Before running the project, ensure you have:

- **Node.js** (v18 or higher)
- **npm** or **pnpm** or **yarn**
- **PostgreSQL** database
- **Clerk** account (for authentication)
- **LiveKit** account (for voice/video)
- **UploadThing** account (for file uploads)

### Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/f1_database"

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/

# LiveKit
LIVEKIT_API_KEY=your_livekit_api_key
LIVEKIT_API_SECRET=your_livekit_api_secret
NEXT_PUBLIC_LIVEKIT_URL=wss://your-livekit-url

# UploadThing
UPLOADTHING_SECRET=sk_live_...
UPLOADTHING_APP_ID=your_app_id

# Application
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

### Installation Steps

1. **Clone the repository**
   ```bash
   cd "a:\shinobi no shuriken\github repo\F1-main\F1-main"
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up the database**
   ```bash
   # Generate Prisma client
   npx prisma generate
   
   # Run database migrations
   npx prisma db push
   
   # (Optional) Seed the database
   npx prisma db seed
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open the application**
   - Navigate to `http://localhost:3000`
   - Sign up/Sign in using Clerk authentication
   - Create your first server (team workspace)

### Build for Production

```bash
# Build the application
npm run build

# Start production server
npm start
```

### Database Management

```bash
# Open Prisma Studio (Database GUI)
npx prisma studio

# Reset database (WARNING: Deletes all data)
npx prisma migrate reset

# View database schema
npx prisma db pull
```

---

## ⚙️ How Everything Works

### 1. **Authentication Flow**

```mermaid
graph LR
    A[User Visits App] --> B{Authenticated?}
    B -->|No| C[Redirect to Clerk Sign-In]
    C --> D[User Signs In/Up]
    D --> E[Clerk Creates Session]
    E --> F[Create Profile in DB]
    F --> G[Redirect to Setup]
    G --> H[User Creates/Joins Server]
    
    B -->|Yes| I[Load User Profile]
    I --> J[Display Servers]
    
    style C fill:#FF9800
    style F fill:#2196F3
    style J fill:#4CAF50
```

**Process:**
1. User visits the application
2. Clerk middleware checks authentication status
3. If not authenticated, redirect to `/sign-in`
4. After successful authentication, `initial-profile.ts` creates a Profile record
5. User is redirected to `/setup` to create their first server
6. Once server is created, user enters the main application

### 2. **Server & Channel System**

The application follows a **Discord-like hierarchy**:

```
Server (Team Workspace)
├── Text Channels
│   ├── #general
│   ├── #design-discussion
│   └── #race-strategy
├── Audio Channels
│   ├── 🔊 Team Voice
│   └── 🔊 Race Commentary
├── Video Channels
│   └── 📹 Design Review
└── Members
    ├── Admin (Server Owner)
    ├── Moderators (Can submit designs)
    └── Guests (Team members)
```

**Key Operations:**
- **Create Server**: Admin creates a team workspace
- **Invite Members**: Generate unique invite code
- **Create Channels**: Organize communication by topic
- **Assign Roles**: Control permissions (only Moderators can submit car designs)

### 3. **Real-Time Communication**

#### **Socket.io for Messages**

```mermaid
sequenceDiagram
    participant U1 as User 1
    participant S as Socket.io Server
    participant DB as Database
    participant U2 as User 2
    
    U1->>S: Send Message
    S->>DB: Store Message
    DB->>S: Confirm
    S->>U1: Emit to Sender
    S->>U2: Broadcast to Channel
    U2->>U2: Display Message
```

**Implementation:**
- Socket.io server runs on `/pages/api/socket/io.ts`
- Messages are stored in PostgreSQL via Prisma
- Real-time broadcasting to all channel members
- Infinite scroll pagination with `@tanstack/react-query`

#### **LiveKit for Voice/Video**

```mermaid
graph TB
    A[User Joins Audio/Video Channel] --> B[Request LiveKit Token]
    B --> C[API Route: /api/livekit]
    C --> D[Generate JWT Token]
    D --> E[Return Token to Client]
    E --> F[Connect to LiveKit Room]
    F --> G[WebRTC Connection Established]
    G --> H[Voice/Video Streaming]
    
    style F fill:#9C27B0
    style H fill:#4CAF50
```

**Process:**
1. User clicks on audio/video channel
2. Frontend requests LiveKit token from `/api/livekit`
3. Server generates JWT token with room permissions
4. Client connects to LiveKit cloud using token
5. WebRTC peer-to-peer connection established
6. Real-time voice/video communication begins

### 4. **Car Design System**

#### **Canvas-Based Design Interface**

The car design system uses **Konva.js** for interactive canvas manipulation:

```mermaid
graph TB
    A[User Opens Design Canvas] --> B[Load Car Template]
    B --> C[Display 3D Model with Three.js]
    C --> D[Render Design Sliders]
    D --> E{User Adjusts Slider}
    E --> F[Update Canvas Visual]
    E --> G[Update JSON Design Data]
    F --> H[Real-time Preview]
    G --> I[Broadcast to Team via Socket.io]
    I --> J[Team Members See Updates]
    
    style C fill:#FF9800
    style G fill:#2196F3
    style J fill:#4CAF50
```

**Design Parameters (10 Sliders):**

1. **Grip ↔ Speed Balance**: Trade-off between cornering grip and straight-line speed
2. **Suspension Stiffness**: Affects handling stability
3. **Ride Height**: Ground clearance vs. aerodynamic efficiency
4. **Stability ↔ Agility**: Car responsiveness vs. predictability
5. **Tyre Wear Tendency**: Durability vs. performance
6. **Fuel Efficiency**: Range vs. power
7. **Straight-Line Acceleration**: Top speed bias
8. **Corner Exit Traction**: Acceleration out of corners
9. **Brake Aggressiveness**: Stopping power vs. control
10. **Reliability ↔ Performance**: Failure risk vs. speed

**Data Flow:**
```javascript
// Design is stored as structured JSON
{
  "gripSpeedBalance": 0.65,
  "suspensionStiffness": 0.8,
  "rideHeight": 0.4,
  "stabilityAgility": 0.55,
  "tyreWear": 0.7,
  "fuelEfficiency": 0.6,
  "acceleration": 0.75,
  "traction": 0.8,
  "braking": 0.7,
  "reliability": 0.5
}
```

**Submission Rules:**
- Only users with `MODERATOR` role can submit final design
- Design is locked after submission (parc fermé rule)
- One design per team per race
- Starting tyre compound must be selected

### 5. **Race Simulation Logic**

#### **Performance Calculation**

```mermaid
graph TB
    A[Car Design JSON] --> B[Calculate Base Performance]
    B --> C[Straight Speed Ceiling]
    B --> D[Corner Speed Ceiling]
    
    E[Track Segment] --> F{Segment Type?}
    F -->|Straight| G[Apply Straight Speed]
    F -->|Corner| H[Apply Corner Speed]
    
    I[Dynamic Factors] --> J[Tyre Degradation]
    I --> K[Fuel Load]
    I --> L[Weather Conditions]
    I --> M[Pit Stop Strategy]
    
    G --> N[Modify by Dynamic Factors]
    H --> N
    J --> N
    K --> N
    L --> N
    M --> N
    
    N --> O[Final Lap Time]
    
    style B fill:#FF9800
    style N fill:#2196F3
    style O fill:#4CAF50
```

**Simulation Steps:**

1. **Design Analysis**: Convert slider values to performance ceilings
   - `straightSpeed = f(acceleration, gripSpeed, reliability)`
   - `cornerSpeed = f(gripSpeed, suspension, stability)`

2. **Track Simulation**: Each track has segments (straights, corners, chicanes)
   - Apply appropriate speed ceiling per segment
   - Calculate theoretical lap time

3. **Dynamic Modifiers**:
   - **Tyres**: Degradation over laps reduces grip
   - **Fuel**: Heavy fuel load reduces speed
   - **Pit Stops**: Time penalty but fresh tyres/fuel
   - **Weather**: Rain affects grip and speed

4. **Incidents & Failures**:
   - Probabilistic events based on design instability
   - **NOT user-controlled** - system-derived from reliability parameter
   - Collision risk, mechanical failures, tyre blowouts

5. **Race Visualization**:
   - Cars represented as colored dots on top-down track view
   - Real-time position updates via Socket.io
   - Live commentary generated by AI (optional)

### 6. **AI Integration (Non-Physics)**

AI is used for **analysis and interpretation**, not core simulation:

```mermaid
graph LR
    A[Submitted Car Design] --> B[AI Vision Analysis]
    B --> C[Interpret Design Traits]
    C --> D[Estimate Risk Profile]
    D --> E[Generate Design Summary]
    
    F[Race Results] --> G[AI Commentary]
    G --> H[Post-Race Analysis]
    H --> I[Team Performance Report]
    
    style B fill:#9C27B0
    style G fill:#9C27B0
```

**AI Use Cases:**
- **Design Interpretation**: Analyze canvas design (optional vision step)
- **Risk Assessment**: Estimate low/medium/high risk profiles
- **Race Commentary**: Generate live race commentary
- **Post-Race Summaries**: Create team performance reports

> ⚠️ **Important**: AI does NOT calculate race results or car movement. All physics and simulation logic is deterministic and rule-based.

### 7. **State Management**

The application uses multiple state management strategies:

| State Type | Solution | Use Case |
|------------|----------|----------|
| **Server State** | @tanstack/react-query | API data fetching, caching, infinite scroll |
| **Client State** | Zustand | Modal state, UI preferences |
| **Form State** | React Hook Form + Zod | Form validation and submission |
| **Real-time State** | Socket.io + Custom Hooks | Live messages, race updates |
| **Auth State** | Clerk | User authentication and session |

**Example: Modal State with Zustand**
```typescript
// hooks/use-modal-store.ts
interface ModalStore {
  type: ModalType | null;
  data: ModalData;
  isOpen: boolean;
  onOpen: (type: ModalType, data?: ModalData) => void;
  onClose: () => void;
}

export const useModal = create<ModalStore>((set) => ({
  type: null,
  data: {},
  isOpen: false,
  onOpen: (type, data = {}) => set({ isOpen: true, type, data }),
  onClose: () => set({ type: null, isOpen: false })
}));
```

### 8. **File Upload System**

Uses **UploadThing** for seamless file uploads:

```mermaid
graph LR
    A[User Selects File] --> B[UploadThing Component]
    B --> C[Upload to UploadThing CDN]
    C --> D[Return File URL]
    D --> E[Store URL in Database]
    E --> F[Display in Chat/Profile]
    
    style C fill:#FF9800
    style E fill:#2196F3
```

**Supported Use Cases:**
- Server icons
- User avatars
- Message attachments
- Car design exports (canvas to image)

---

## 🎯 Key Features

### ✅ Implemented Features

1. **Discord-Like Team Workspaces**
   - Create/join servers with invite codes
   - Role-based permissions (Admin, Moderator, Guest)
   - Multiple channel types (Text, Audio, Video)

2. **Real-Time Communication**
   - Text messaging with file attachments
   - Voice communication via LiveKit
   - Video channels for team meetings
   - Direct messaging between members

3. **Canvas-Based Car Design**
   - Interactive design system with Konva.js
   - 3D car model preview with Three.js
   - 10 design parameters with visual feedback
   - Real-time collaboration

4. **Race Simulation**
   - Deterministic performance calculation
   - Dynamic factors (tyres, fuel, weather)
   - Probabilistic incidents
   - Top-down track visualization

5. **Authentication & Authorization**
   - Secure authentication via Clerk
   - Role-based access control
   - Protected API routes

6. **Responsive Design**
   - Mobile-friendly UI
   - Resizable panels
   - Dark/light theme support

### 🚧 Roadmap

- [ ] Advanced canvas visual feedback
- [ ] Multiple race formats (Sprint, Grand Prix, Championship)
- [ ] AI-generated race debriefs
- [ ] Spectator mode for non-participants
- [ ] Strategy presets per team
- [ ] Historical race analytics
- [ ] Team performance leaderboards

---

## 🎨 Design Philosophy

1. **Deterministic Simulation Over Realism**
   - Controlled parameters ensure fair competition
   - Abstracted values for playability
   - No real-world physics engine

2. **Risk as Emergent Property**
   - Risk is NOT a user-configurable setting
   - Derived from design choices and race context
   - System-calculated probabilities

3. **Team Decisions Matter**
   - Collaboration is key to success
   - Strategic trade-offs in design
   - Communication via voice channels

4. **Canvas is UI, Not Source of Truth**
   - Visual design is representation
   - Structured JSON is the actual data
   - Canvas provides intuitive interface

---

## 🧑‍💻 Development Notes

### React Compiler
- Enabled via `reactCompiler: true` in `next.config.ts`
- Automatic optimization of React components
- Requires Babel plugin `babel-plugin-react-compiler`

### TypeScript Configuration
- Build errors ignored: `ignoreBuildErrors: true`
- Allows rapid development iteration
- **Should be fixed before production**

### Image Optimization
- Remote patterns configured for UploadThing domains
- Supports `utfs.io`, `ufs.sh`, `uploadthing.com`

### Database Indexing
- Indexed foreign keys for performance
- Unique constraints on invite codes and user pairs
- Cascade deletes for data integrity

---

## 📝 Additional Resources

- **Clerk Documentation**: https://clerk.com/docs
- **LiveKit Documentation**: https://docs.livekit.io
- **Prisma Documentation**: https://www.prisma.io/docs
- **Next.js Documentation**: https://nextjs.org/docs
- **Konva.js Documentation**: https://konvajs.org/docs
- **Three.js Documentation**: https://threejs.org/docs

---

## 🧑‍💻 Author

Built by **Ankan** as a solo project.

---

## 📌 Disclaimer

This project is a **design and strategy simulator**, not a real-world physics engine. All values are normalized and abstracted for fairness and playability.

---

**Last Updated**: January 17, 2026
