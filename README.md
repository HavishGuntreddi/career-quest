# Career Quest - React + Vite Edition

A fully functional career exploration game built with React and Vite for the FBLA 2025-2026 Computer Game & Simulation Programming competition.

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ installed
- npm or yarn package manager

## Running Application
- Clone repository to local machine
- Run 'npm -v' or 'npm --version' to make sure npm is installed
- Run 'npm i' to install dependencies
- 'npm run dev' to start dev server
- open localhost:3000

## 📦 Project Structure

```
career-quest-react/
├── public/              # Static assets
├── src/
│   ├── components/      # React components
│   │   ├── TitleScreen.jsx
│   │   ├── Stars.jsx
│   │   ├── HUD.jsx
│   │   ├── HubWorld.jsx
│   │   ├── MiniGame.jsx
│   │   └── CompletionScreen.jsx
│   ├── data/
│   │   └── careers.js   # Career data and questions
│   ├── App.jsx          # Main app component
│   ├── App.css          # All styles
│   └── main.jsx         # Entry point
├── index.html
├── package.json
└── vite.config.js
```

## 🎮 Features

- **React State Management**: Uses React hooks (useState, useEffect) for game state
- **Component Architecture**: Modular, reusable components
- **Vite Build System**: Fast HMR (Hot Module Replacement) and optimized builds
- **Keyboard Controls**: WASD and Arrow key movement
- **Responsive Design**: Works on desktop, tablet, and mobile

## 🛠️ Available Scripts

- `npm run dev` - Start development server

## 🎯 Game Components

### TitleScreen
Entry point with start button and branding

### Stars
Animated star field background for atmosphere

### HUD
Heads-up display showing score and completed careers

### HubWorld
Central navigation area with character movement and portals

### MiniGame
Interactive career challenges with questions and feedback

### CompletionScreen
Final screen showing total score and play again option

## 📱 Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

### Adding New Careers

Edit `src/data/careers.js` to add more career options:

```javascript
newCareer: {
  title: '🎯 Career Name',
  color: '#hexcolor',
  scenario: { ... },
  challenge: { ... },
  skills: [ ... ]
}
```

## 🤝 Technology Stack

- **React** - UI library
- **Vite** - Build tool and dev server
- **CSS** - Styling with animations
- **JavaScript** - Modern JavaScript for React

## 🎓 Educational Value

Players learn about:
- Software Engineering (debugging, code review, technical decisions)
- Nursing (patient care, emergency triage, medical safety)
- Business Analysis (data analysis, stakeholder management, strategy)
- Law (legal reasoning, ethics, contract analysis)

---
