# Multiplayer Tic-Tac-Toe Game

A real-time multiplayer Tic-Tac-Toe game built with React and Node.js, featuring Socket.IO for live gameplay interactions.

## 🎮 Features

- Real-time multiplayer gameplay
- Modern React-based UI
- WebSocket communication for instant updates
- Responsive design that works on desktop and mobile
- Visual feedback for game states
- Player turn indicators

## 🛠️ Tech Stack

### Client
- React (Vite)
- CSS3 for styling
- Socket.IO client for real-time communication

### Server
- Node.js
- Socket.IO for WebSocket connections

## 📁 Project Structure

```
Multiplayer-Tic-Tac-Toe-Game/
├── Client/                     # Frontend React application
│   ├── public/                 # Static assets
│   ├── src/
│   │   ├── assets/            # Images and other assets
│   │   ├── Square/            # Game square component
│   │   │   ├── Square.css     # Square styling
│   │   │   └── Square.jsx     # Square component logic
│   │   ├── App.css            # Main application styles
│   │   ├── App.jsx            # Main application component
│   │   ├── index.css          # Global styles
│   │   └── main.jsx          # Application entry point
│   ├── index.html             # HTML entry point
│   ├── vite.config.js         # Vite configuration
│   └── package.json           # Frontend dependencies
│
└── Server/                     # Backend Node.js server
    ├── Server.js              # Express and Socket.IO server
    └── package.json           # Backend dependencies
```

## 🚀 Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Multiplayer-Tic-Tac-Toe-Game
```

2. Install Client dependencies:
```bash
cd Client
npm install
```

3. Install Server dependencies:
```bash
cd ../Server
npm install
```

### Running the Application

1. Start the server:
```bash
cd Server
npm start
```

2. In a new terminal, start the client:
```bash
cd Client
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

## 🎯 How to Play

1. Open the game in two different browser windows
2. First player makes their move by clicking on any square
3. Second player follows with their move
4. Players alternate turns until someone wins or the game ends in a draw

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).


