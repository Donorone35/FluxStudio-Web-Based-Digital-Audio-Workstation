# FluxStudio - Web-Based Digital Audio Workstation (DAW)

A full-stack, browser-based Digital Audio Workstation (DAW) built with React and Supabase that enables users to create, edit, and manage multi-track audio projects with real-time interaction, waveform visualization, and cloud persistence.

---

<p align="center">
  <img src="https://raw.githubusercontent.com/Donorone35/FluxStudio-Web-Based-Digital-Audio-Workstation/main/assets/Workstation_img.png" width="900"/>
</p>

## 📖 Overview

FluxStudio is a modern web DAW designed to bring core music production workflows directly into the browser. It combines a real-time audio engine powered by the Web Audio API with a full-stack architecture for authentication, project management, and persistent storage.

Unlike basic UI demos, FluxStudio implements a functional clip-based editing system with waveform rendering, timeline interaction, and audio file handling.

---

## ✨ Features

### 🎧 DAW Studio Engine
- Multi-track audio editing system  
- Clip-based timeline (not just tracks)  
- Real-time playback using Web Audio API  
- Play, pause, stop, and recording controls  
- Timeline with playhead and time tracking  
- Zoomable timeline with precision control  
- Drag, move, and resize audio clips  
- Clip splitting and editing tools  
- Waveform rendering using AudioBuffer  
- Snap-to-grid functionality (beat-based)  
- BPM control with time calculations (bars & beats)  

---

### 🔊 Audio Engine
- Web Audio API based processing  
- AudioBuffer decoding and playback scheduling  
- Track-level audio routing system  
- Gain control (track + master volume)  
- Stereo panning support  
- Effects chain per track:
  - EQ (Low, Mid, High)
  - Delay
  - Reverb (Convolver)
  - Compression  
- Real-time audio graph construction  

---

### 📦 Audio File Storage (Supabase)
- Upload audio files to Supabase Storage  
- Public URL generation for playback  
- Persistent mapping of clips → audio files  
- Audio reloading from storage on project load  
- Secure upload and delete policies  
- Supported formats: MP3, WAV, OGG, FLAC, AAC  

---

### 🧠 Editing & Interaction System
- Undo / Redo history system  
- Keyboard shortcuts (playback, delete, duplicate, save)  
- Clip selection and editing tools  
- Drag state management system  
- Debounced auto-save system  
- Timeline snapping and grid logic  

---

### 📁 Project Management System
- Create new projects  
- Load and edit saved projects  
- Auto-save (debounced + interval-based)  
- Store full DAW state (tracks + clips + metadata)  

---

### 🔐 Authentication System
- User signup and login  
- Session management via Supabase Auth  
- Protected routes  
- Per-user project isolation (RLS policies)  

---

## 🧠 System Architecture

```
User Interaction (UI)
│
├── React Components (Frontend)
├── State Management (Hooks + Context API)
├── Web Audio API (Audio Engine)
├── Supabase Client (API Layer)
├── Database (PostgreSQL - Projects Table)
├── Supabase Storage (Audio Files)
└── Persistent Storage & Retrieval
```

---

## 🏗️ Project Structure

```
FluxStudio/
│── src/
│   │── components/
│   │   │── Layout.tsx
│   │   │── ProtectedRoute.tsx
│   │
│   │── contexts/
│   │   │── AuthContext.tsx
│   │
│   │── lib/
│   │   │── supabase.ts
│   │
│   │── pages/
│   │   │── Dashboard.tsx
│   │   │── Studio.tsx        ⭐ Core DAW Engine
│   │   │── Projects.tsx
│   │   │── Login.tsx
│   │   │── Settings.tsx
│   │
│   │── App.tsx
│   │── main.tsx
│   │── index.css
│
│── supabase/
│   │── migrations/
│   │   │── create_projects_table.sql
│
│── index.html
│── package.json
│── README.md
```

---

## 🌐 Routes

- `/login` – Authentication  
- `/dashboard` – Project overview  
- `/studio` – DAW workspace  
- `/projects` – Project list  
- `/settings` – Preferences  

---

## 🛠️ Technologies Used

### Frontend
- React (Vite)  
- TypeScript  
- Tailwind CSS  
- React Router  

### Audio Processing
- Web Audio API  

### Backend / Database
- Supabase (PostgreSQL + Auth + Storage)  

---

## 🗄️ Database Design

### Projects Table
- `id` – Unique project identifier  
- `user_id` – Owner of the project  
- `name` – Project name  
- `bpm` – Beats per minute  
- `created_at` – Creation timestamp  
- `updated_at` – Last modified timestamp  
- `data` – JSON field storing:
  - Tracks  
  - Clips metadata  
  - Audio file references  
  - DAW state  

---

## 🔄 Application Workflow

```
User Login
│
├── Dashboard Access
├── Create / Load Project
├── Load Audio Files (Supabase Storage)
├── Open DAW Studio
├── Edit Tracks & Clips
├── Real-time Audio Playback
├── Auto-save (debounced + interval)
└── Persist State to Database
```

---

## ⚙️ Installation and Setup

### 🔹 Clone the Repository
```bash
git clone https://github.com/your-username/fluxstudio.git
cd fluxstudio
```

### 🔹 Install Dependencies
```bash
npm install
```

### 🔹 Environment Variables
Create a `.env` file:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_key
```

### 🔹 Run Development Server
```bash
npm run dev
```

---

## 📌 Running Services & Ports

| Service         | Port  | Description               |
|-----------------|-------|---------------------------|
| Frontend (Vite) | 5173  | Main application UI       |
| Supabase        | Cloud | Database + Auth + Storage |

---

## 🚀 Future Enhancements
- Real-time collaboration (multi-user DAW)  
- MIDI support and virtual instruments  
- Advanced automation (volume, effects)  
- Plugin architecture (VST-like system)  
- Export tracks (MP3/WAV rendering)  
- Live recording improvements  
- AI-assisted music generation  

---

## 💡 Use Cases
- Browser-based music production  
- Learning DAW concepts  
- Rapid prototyping of audio ideas  
- Lightweight alternative to traditional DAWs  

---

## ⚡ Getting Started
```bash
npm install
npm run dev
```

---

## 🏗️ Build for Production
```bash
npm run build
```

---

## 👨‍💻 Author
**Trayambak Rai**

---

## 📬 Contact
- 🐙 GitHub: [Donorone35](https://github.com/Donorone35)
- 🔗 LinkedIn: [Trayambak Rai](https://www.linkedin.com/in/trayambak-rai-314606278/)

---

**⭐ If you like this project, give it a star! 🚀**