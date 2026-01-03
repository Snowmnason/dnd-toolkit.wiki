| **Phase**                         | **Feature / Task**               | **Description**                                                                            | **Status**        |
| --------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------ | ----------------- |
| **1️⃣ Core UI Foundation**        | Style Playground                 | Create **stylemobile** and **styledesktop** screens to preview all components              | 🧩 In Progress    |
| **2️⃣ Personalization & Theming** | Theming + Personalization System | User-specific theme saving and custom palette editor                                       | 🚧 Planned        |
|                                   | Memory Optimization              | Evaluate theme preloading impact and optimize memory usage                                 | 🧩 To Investigate |
| **4️⃣ Access & Auth**             | Fix userID storage               | Move userID to **AsyncStorage** during login/signup instead of URL — reduces DB calls      | 🆕 Planned        |
| **6️⃣ Navigation & Layout**       | Desktop Sidebar Navigation       | Introduce persistent sidebar nav for desktop view                                          | 🚧 Planned        |
| **7️⃣ Performance & Stability**   | Optimize Data Fetching           | Reduce unnecessary re-renders and optimize hooks                                           | 🚧 Planned        |
|                                   | Lazy Asset Loading               | Load large resources (maps, art, audio) only when required                                 | 🆕 Planned        |
|                                   | Error Boundaries                 | Graceful fallback UI for component-level failures                                          | 🚧 Planned        |
| **8️⃣ Deployment & Distribution** | Prepare Downloadable App         | Research Expo build targets (iOS/Android) for local app download; package prep and testing | 🆕 Planned        |
| **9️⃣ Realtime & Analytics**      | Realtime Editing / Syncing       | Enable collaborative editing and live updates across users                                 | 🆕 Planned        |
|                                   | Analytics Layer                  | Add usage tracking (opt-in) for feature insights and performance                           | 🆕 Planned        |
| **🔟 DM & Player Systems**        | DM/Player Aware Main Screens     | Adaptive interface based on player vs DM role                                              | 🚧 Planned        |
| **Future Vision**                 | Plugin Marketplace               | Modular system for other TTRPGs (Pathfinder, etc.)                                         | 🧭 Future Vision  |



# 🧭 D&D Toolkit — Development Roadmap

This file outlines the upcoming and in-progress features for the D&D Toolkit project.  
These are large-scale or high-impact systems that shape the app’s architecture, performance, and user experience.

---

## 1️⃣ Core UI Foundation
### 🧩 Style Playground  
A dedicated visual testing area for both mobile and desktop layouts.  
Used internally to preview buttons, modals, inputs, typography, and token changes in real time.

---

## 2️⃣ Personalization & Theming
### 🎨 Theming + Personalization System  
Allows users to create and save their own theme variants (colors, fonts, accents).  
Themes will be stored per account and synchronized between sessions.

### ⚙️ Memory Optimization  
Investigate and refine how theming data is loaded and cached.  
Goal: minimize startup times and memory use when switching between worlds or views.

---

## 4️⃣ Access & Auth
### 🔑 Fix userID Storage  
Shift userID handling to **AsyncStorage** on login/signup.  
Reduces unnecessary database calls and simplifies URL parameters during routing.

---

## 6️⃣ Navigation & Layout
### 🧭 Desktop Sidebar Navigation  
Introduce a full desktop sidebar layout for easier world navigation and quick feature access.  
Includes collapsible panels, world shortcuts, and theme awareness.

---

## 7️⃣ Performance & Stability
### ⚡ Optimize Data Fetching  
Audit hooks and queries to reduce redundant re-renders and network requests.  
Implement smart caching and dependency trimming where possible.

### 🪶 Lazy Asset Loading  
Load heavy resources such as world art, maps, and audio only when viewed.  
Significantly improves performance on startup and limited-memory devices.

### 🧩 Error Boundaries  
Implement safe fallback UIs to handle unexpected errors gracefully.  
Prevents full crashes and keeps users within the app context.

---

## 8️⃣ Deployment & Distribution
### 📦 Prepare Downloadable App  
Transition from web-only to downloadable builds via Expo (Android/iOS).  
Focus: local packaging, native navigation behavior, and testing stability.

---

## 9️⃣ Realtime & Analytics
### 🔁 Realtime Editing / Syncing  
Enable live collaboration within worlds — multiple users editing or viewing updates simultaneously.  
Foundation for shared session tools and dynamic DM/Player dashboards.

### 📊 Analytics Layer  
Integrate a lightweight analytics system to track usage, performance, and retention.  
All metrics will be **opt-in** and anonymized for transparency.

---

## 🔟 DM & Player Systems
### 🎭 DM/Player Aware Main Screens  
Introduce adaptive UI that recognizes the user’s role (DM or Player).  
Changes visible tools, permissions, and dashboard content dynamically.

---

## 🌌 Future Vision
### 🧩 Plugin Marketplace  
Long-term goal: support modular add-ons for other tabletop systems (Pathfinder, Call of Cthulhu, etc.).  
Creates a foundation for community-driven expansions and shared assets.

---



## ASAP
-- change most things to elements to background light, can leave surfaces/cards alone
-- fix hover logic with light mode
-- fix card