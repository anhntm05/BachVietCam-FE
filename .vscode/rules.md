# Project Rules & Architecture

## Tech Stack
- Frontend Framework: React 18+ with Vite
- UI Library: Ant Design (AntD) + Ant Design Icons
- Routing: React Router v6
- State Management: React Hooks (Context API for global state, custom hooks for logic encapsulation)
- Backend (Context for API calls): Node.js, Express, MongoDB (Mongoose for schemas/population)
- Styling:** AntD design tokens (Customized in a central theme file) + CSS Modules/Tailwind for custom layouts

## Folder Skeleton for frontend (Vite Standard)
The agent must strictly adhere to this structure when generating files:

```text
src/
├── assets/         # Audio samples, instrument images, icons
├── components/     # Reusable UI components (Navbar, Footer, AudioRecorder, FeedbackCard)
├── config/         # AntD theme config, constants, API endpoints
├── hooks/          # Custom React hooks (e.g., useAudioRecorder, useAIEvaluation)
├── layouts/        # Page wrappers (MainLayout for guests/users, AdminLayout)
├── pages/          # Route components
│   ├── Home/
│   ├── Instruments/
│   │   ├── DanBau/
│   │   ├── DanNhi/
│   │   ├── SaoTruc/
│   │   ├── TrongDanToc/
│   │   ├── DanNguyet/
│   │   ├── DanTranh/
│   │   └── DanTyBa/
│   ├── Auth/
│   └── Admin/
├── routes/         # React Router configuration
├── services/       # API call wrappers (Axios/Fetch)
├── types/          # (If using TypeScript) Interfaces and types
└── App.jsx         # Root component
```

## Front end logic handling code 
generate the FE logic code which fits the screens inputs/output with mock data (all mock data goes into 1 total file to be reused) so that when i implement real BE apis and logic, i just need to replaces the api url.

## Coding convention
1. Functional Components: Use functional components and React Hooks exclusively. No class components.
2. Ant Design First: Utilize AntD grid systems (Row, Col) and components (Card, Typography, Button, Upload) before writing custom CSS.
3. Component Modularity: Keep pages clean. Extract complex UI blocks (like the AI Audio Recorder) into the src/components folder.
4. Error Handling: Implement error boundaries and use AntD's message or notification for user feedback during API calls (especially for the AI audio evaluation).
5. Modern Syntax: Use ES6+ syntax, destructuring, and optional chaining.