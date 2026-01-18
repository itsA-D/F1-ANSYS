# 🏎️ F1 Team Collaboration & Race Simulation Platform

A **real-time, team-driven Formula 1 car design and race simulation platform** built with modern web technologies. This project combines collaborative design tools, live voice communication, and strategic race simulation in a Discord-inspired architecture.

![Next.js](https://img.shields.io/badge/Next.js-16.1.1-black?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-19.2.3-61DAFB?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql)
![Prisma](https://img.shields.io/badge/Prisma-6.19.1-2D3748?style=for-the-badge&logo=prisma)

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Database Schema](#-database-schema)
- [Getting Started](#-getting-started)
- [How It Works](#-how-it-works)
- [Design Philosophy](#-design-philosophy)
- [Roadmap](#-roadmap)

---

## 🎯 Overview

This platform enables teams to collaboratively design Formula 1 cars and compete in strategic race simulations. Unlike traditional racing games focused on realistic physics, this project emphasizes **design trade-offs, team coordination, and strategic decision-making**.

### Core Concept

- **Team-Based Design**: Multiple users collaborate in real-time to design a race car
- **Canvas-Driven Interface**: Interactive canvas with 3D visualization for car design
- **Role-Based Permissions**: Only team moderators can submit final designs
- **Strategic Simulation**: Race outcomes determined by design choices, not player skill
- **Live Communication**: Integrated voice/video chat powered by WebRTC

---

## ✨ Key Features

### 🎨 **Collaborative Car Design System**

- **Interactive Canvas**: Built with Konva.js for real-time design manipulation
- **3D Visualization**: Three.js integration for realistic car model rendering
- **10 Design Parameters**: Fine-tune grip, speed, suspension, aerodynamics, and more
- **Real-Time Sync**: Design changes broadcast instantly to all team members via Socket.io
- **Visual Feedback**: Dynamic canvas updates reflect design modifications

<img width="1920" height="963" alt="Car Design Interface" src="https://github.com/user-attachments/assets/7337bd23-9ef2-46c1-8aad-d9d0d4af5356" />

### 🏁 **Race Simulation Engine**

- **Performance Calculation**: Design parameters determine speed ceilings (straight-line & cornering)
- **Dynamic Modifiers**: Tire degradation, fuel load, weather conditions, pit stop strategy
- **Emergent Risk**: Incidents and failures derived from design instability (not user-controlled)
- **Top-Down Visualization**: Cars represented as colored dots on track layout
- **Real-Time Updates**: Live race progression broadcast to all spectators

<img width="1920" height="1080" alt="Race Simulation" src="https://github.com/user-attachments/assets/f6ced2dd-4397-43fc-a110-788d17aff619" />

### 💬 **Discord-Like Communication**

- **Server-Based Architecture**: Create team workspaces (servers) with multiple channels
- **Channel Types**: Text, Audio, and Video channels for different communication needs
- **Real-Time Messaging**: Instant message delivery with infinite scroll pagination
- **Direct Messages**: Private one-on-one conversations between team members
- **Voice/Video Chat**: LiveKit-powered WebRTC for high-quality audio/video
- **File Sharing**: Upload and share images, documents, and design files

### 👥 **Team Management**

- **Role System**: Admin, Moderator, and Guest roles with different permissions
- **Invite System**: Unique invite codes for secure team joining
- **Member Management**: Kick, ban, and role assignment capabilities
- **Profile System**: User profiles with avatars and authentication via Clerk

---

## 🏗️ Architecture

### High-Level System Design

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Next.js    │  │    Canvas    │  │   LiveKit    │      │
│  │   Frontend   │  │  Design UI   │  │ Voice Client │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                   Communication Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Socket.io   │  │   REST API   │  │    WebRTC    │      │
│  │   WebSocket  │  │    Calls     │  │   (LiveKit)  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                       Server Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Next.js    │  │  Socket.io   │  │   LiveKit    │      │
│  │  API Routes  │  │    Server    │  │  Server SDK  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↕
┌─────────────────────────────────────────────────────────────┐
│                        Data Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Prisma ORM  │  │  PostgreSQL  │  │    Clerk     │      │
│  │              │  │   Database   │  │     Auth     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow Architecture

**1. Authentication Flow**
```
User → Clerk Auth → Profile Creation → Server Setup → Main App
```

**2. Real-Time Messaging**
```
User Input → Socket.io Client → Server → Database → Broadcast → All Clients
```

**3. Voice/Video Communication**
```
User → Request Token → API Route → LiveKit SDK → WebRTC Connection → Peer-to-Peer
```

**4. Car Design Collaboration**
```
Canvas Update → Socket.io → Broadcast → Team Members → Sync Canvas State
```

---

## 🛠️ Tech Stack

### **Frontend**

| Technology             | Version  | Purpose                                              |
| ---------------------- | -------- | ---------------------------------------------------- |
| **Next.js**            | 16.1.1   | React framework with App Router, SSR, and API routes |
| **React**              | 19.2.3   | UI library with React Compiler for optimization      |
| **TypeScript**         | ^5       | Type-safe development                                |
| **Tailwind CSS**       | ^4       | Utility-first CSS framework                          |
| **Konva.js**           | ^10.0.12 | Canvas-based interactive design system               |
| **React Konva**        | ^19.2.1  | React bindings for Konva                             |
| **Three.js**           | ^0.182.0 | 3D rendering engine                                  |
| **@react-three/fiber** | ^9.5.0   | React renderer for Three.js                          |
| **@react-three/drei**  | ^10.7.7  | Three.js helpers and utilities                       |

### **Real-Time Communication**

| Technology                    | Version | Purpose                               |
| ----------------------------- | ------- | ------------------------------------- |
| **LiveKit**                   | ^2.16.1 | WebRTC-based voice and video          |
| **@livekit/components-react** | ^2.9.17 | Pre-built LiveKit UI components       |
| **livekit-server-sdk**        | ^2.15.0 | Server-side LiveKit integration       |
| **Socket.io**                 | ^4.8.3  | Real-time bidirectional communication |
| **socket.io-client**          | ^4.8.3  | Client-side Socket.io                 |

### **Backend & Database**

| Technology         | Version | Purpose                        |
| ------------------ | ------- | ------------------------------ |
| **Prisma**         | ^6.19.1 | Type-safe ORM                  |
| **PostgreSQL**     | -       | Relational database            |
| **@prisma/client** | ^6.19.1 | Auto-generated database client |

### **Authentication & Storage**

| Technology      | Version | Purpose                            |
| --------------- | ------- | ---------------------------------- |
| **Clerk**       | ^6.36.5 | Authentication and user management |
| **UploadThing** | ^7.7.4  | File upload and storage            |

### **UI Components**

- **Radix UI**: 40+ accessible, unstyled UI primitives
- **Shadcn/ui**: Re-usable component library built on Radix
- **Lucide React**: Modern icon library
- **Sonner**: Toast notifications
- **Recharts**: Data visualization

### **State Management**

| Technology          | Version  | Purpose                             |
| ------------------- | -------- | ----------------------------------- |
| **Zustand**         | ^5.0.9   | Lightweight state management        |
| **TanStack Query**  | ^5.90.16 | Server state management and caching |
| **React Hook Form** | ^7.69.0  | Form state management               |
| **Zod**             | ^4.2.1   | Schema validation                   |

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
│   │   └── servers/[serverId]/
│   │       ├── channels/[channelId]/
│   │       └── conversations/[memberId]/
│   ├── (setup)/                  # Initial user setup
│   ├── api/                      # API routes
│   │   ├── channels/             # Channel CRUD
│   │   ├── direct-messages/      # DM endpoints
│   │   ├── livekit/              # LiveKit token generation
│   │   ├── members/              # Member management
│   │   ├── messages/             # Message endpoints
│   │   ├── servers/              # Server operations
│   │   └── uploadthing/          # File upload handlers
│   ├── globals.css
│   └── layout.tsx
│
├── components/                   # React components
│   ├── chat/                     # Chat UI components
│   ├── modals/                   # Modal dialogs (17 modals)
│   ├── navigation/               # Navigation components
│   ├── providers/                # Context providers
│   ├── server/                   # Server-specific components
│   └── ui/                       # Reusable UI components (55+)
│
├── hooks/                        # Custom React hooks
│   ├── use-chat-query.ts         # Infinite scroll messages
│   ├── use-chat-scroll.ts        # Auto-scroll behavior
│   ├── use-chat-socket.ts        # Real-time message updates
│   ├── use-mobile.ts             # Mobile detection
│   └── use-modal-store.ts        # Modal state management
│
├── lib/                          # Utility functions
│   ├── conversation.ts           # Conversation helpers
│   ├── current-profile.ts        # Profile fetching
│   ├── db.ts                     # Prisma client singleton
│   ├── initial-profile.ts        # User initialization
│   └── utils.ts                  # General utilities
│
├── pages/                        # Pages Router (Socket.io)
│   └── api/socket/
│       ├── io.ts                 # Socket.io server
│       ├── messages/             # Message socket handlers
│       └── direct-messages/      # DM socket handlers
│
├── prisma/
│   └── schema.prisma             # Database schema
│
├── public/                       # Static assets
├── .env                          # Environment variables
├── next.config.ts                # Next.js configuration
├── tailwind.config.ts            # Tailwind configuration
├── tsconfig.json                 # TypeScript configuration
└── package.json                  # Dependencies
```

---

## 🗄️ Database Schema

### Entity Relationship Overview

The database uses **PostgreSQL** with **Prisma ORM**, featuring 7 interconnected models:

```
Profile (User)
    ↓
    ├─→ Server (Team Workspace)
    │       ↓
    │       ├─→ Channel (Communication)
    │       │       ↓
    │       │       └─→ Message
    │       │
    │       └─→ Member (User in Server)
    │               ↓
    │               ├─→ Message
    │               └─→ Conversation
    │                       ↓
    │                       └─→ DirectMessage
```

### Key Models

#### **Profile**
- Represents a user in the system
- Linked to Clerk authentication via `userId`
- Can create multiple servers and join as member

#### **Server**
- Discord-like team workspace
- Unique invite code for joining
- Contains channels and members
- Owner has admin privileges

#### **Member**
- Junction between Profile and Server
- Roles: `ADMIN`, `MODERATOR`, `GUEST`
- Only `MODERATOR` can submit car designs

#### **Channel**
- Communication channels within server
- Types: `TEXT`, `AUDIO`, `VIDEO`
- Contains messages and supports file uploads

#### **Message & DirectMessage**
- Text and file-based communication
- Soft delete support (deleted flag)
- Real-time updates via Socket.io

#### **Conversation**
- One-to-one direct messaging
- Unique constraint on member pairs

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v18 or higher)
- **npm** or **pnpm** or **yarn**
- **PostgreSQL** database
- **Clerk** account ([clerk.com](https://clerk.com))
- **LiveKit** account ([livekit.io](https://livekit.io))
- **UploadThing** account ([uploadthing.com](https://uploadthing.com))

### Environment Variables

Create a `.env` file in the root directory:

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

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd F1-main
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up the database**
   ```bash
   # Generate Prisma client
   npx prisma generate
   
   # Push schema to database
   npx prisma db push
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open the application**
   - Navigate to `http://localhost:3000`
   - Sign up/Sign in using Clerk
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
```

---

## ⚙️ How It Works

### Car Design Parameters

Teams control 10 design parameters via sliders:

1. **Grip ↔ Speed Balance**: Trade-off between cornering grip and straight-line speed
2. **Suspension Stiffness**: Affects handling stability and responsiveness
3. **Ride Height**: Ground clearance vs. aerodynamic efficiency
4. **Stability ↔ Agility**: Car predictability vs. responsiveness
5. **Tire Wear Tendency**: Durability vs. performance
6. **Fuel Efficiency**: Range vs. power output
7. **Straight-Line Acceleration**: Top speed bias
8. **Corner Exit Traction**: Acceleration out of corners
9. **Brake Aggressiveness**: Stopping power vs. control
10. **Reliability ↔ Performance**: Failure risk vs. speed

> ⚠️ **Important**: Collision risk, instability, and mechanical failures are **not user-controlled**. These are derived automatically by the system based on design parameters.

### Design Workflow

```
1. Team creates server (workspace)
2. Admin assigns Moderator role to design lead
3. Team collaborates on canvas design
4. Design changes sync in real-time
5. Moderator submits final design
6. Design locks (parc fermé rule)
7. Team selects starting tire compound
8. Race begins
```

### Race Simulation Logic

**Performance Calculation:**
```
Design Parameters → Base Performance Ceilings
    ↓
straightSpeed = f(acceleration, gripSpeed, reliability)
cornerSpeed = f(gripSpeed, suspension, stability)
```

**Dynamic Modifiers:**
- **Tire Degradation**: Reduces grip over laps
- **Fuel Load**: Heavy fuel reduces speed
- **Pit Stops**: Time penalty but fresh tires/fuel
- **Weather**: Rain affects grip and visibility
- **Incidents**: Probabilistic based on design instability

**Race Visualization:**
- Top-down track view
- Cars as colored dots
- Real-time position updates
- Live commentary (AI-generated)

---

## 🧠 Design Philosophy

### Core Principles

1. **Deterministic Simulation Over Realism**
   - Controlled parameters ensure fairness
   - Outcomes are predictable and strategic
   - Not a physics engine, but a strategy game

2. **Risk as Emergent Property**
   - Users don't set risk levels
   - Risk emerges from design choices
   - System calculates failure probability

3. **Team Decisions Matter**
   - Collaboration is key to success
   - Communication tools integrated
   - Role-based permissions enforce structure

4. **Canvas is UI, Not Source of Truth**
   - Visual representation of JSON data
   - Design stored as structured parameters
   - Canvas provides intuitive interface

### Design Trade-Offs

Every slider represents a **trade-off**:
- More speed → Less grip
- More performance → Less reliability
- More agility → Less stability

Teams must balance these trade-offs based on:
- Track characteristics
- Race strategy
- Weather conditions
- Tire selection

---

## 🛣️ Roadmap

### Planned Features

- [ ] **Advanced Canvas Feedback**: Real-time aerodynamic visualization
- [ ] **Multiple Race Formats**: Sprint races, endurance races, time trials
- [ ] **AI Race Debriefs**: Post-race analysis and recommendations
- [ ] **Spectator Mode**: Watch races without participating
- [ ] **Strategy Presets**: Save and load design configurations
- [ ] **Leaderboards**: Track team performance across seasons
- [ ] **Replay System**: Review past races
- [ ] **Mobile App**: React Native companion app
- [ ] **Analytics Dashboard**: Performance metrics and insights
- [ ] **Tournament System**: Organized competitions

### Future Enhancements

- **Machine Learning**: Predict optimal designs based on track
- **Weather System**: Dynamic weather changes during race
- **Damage Model**: Visual and performance impact of incidents
- **Team Radio**: In-race communication system
- **Telemetry Data**: Real-time car performance metrics

---

## 📌 Technical Highlights

### Performance Optimizations

- **React Compiler**: Automatic optimization of React components
- **Infinite Scroll**: Efficient message pagination with TanStack Query
- **WebSocket Pooling**: Optimized Socket.io connections
- **Database Indexing**: Strategic indexes on foreign keys
- **Image Optimization**: Next.js automatic image optimization
- **Code Splitting**: Route-based code splitting with App Router

### Security Features

- **Clerk Authentication**: Industry-standard OAuth and session management
- **Role-Based Access Control**: Granular permissions system
- **Input Validation**: Zod schema validation on all forms
- **SQL Injection Protection**: Prisma ORM parameterized queries
- **XSS Prevention**: React's built-in XSS protection
- **CSRF Protection**: Next.js CSRF tokens

### Scalability Considerations

- **Stateless API Routes**: Horizontal scaling capability
- **Database Connection Pooling**: Efficient PostgreSQL connections
- **CDN-Ready**: Static assets optimized for CDN delivery
- **WebRTC P2P**: Reduces server load for voice/video
- **Caching Strategy**: React Query caching for API responses

---

## 📄 License

This project is a personal portfolio project and is not licensed for commercial use.

---

## 🙏 Acknowledgments

Built with modern web technologies and best practices in full-stack development. This project demonstrates expertise in:

- ✅ Real-time web applications
- ✅ WebRTC and WebSocket communication
- ✅ Complex state management
- ✅ Database design and optimization
- ✅ Canvas and 3D graphics programming
- ✅ TypeScript and type-safe development
- ✅ Modern React patterns and Next.js App Router

---

**Built with ❤️ using Next.js, React, TypeScript, and PostgreSQL**
