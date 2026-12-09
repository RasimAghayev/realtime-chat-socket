# realtime-chat-socket

![Views](https://hits.sh/github.com/RasimAghayev/realtime-chat-socket.svg?label=views&color=ff6b35)

A real-time chat application with WebSocket support.

## Overview

This project provides a real-time chat server and client implementation using WebSockets (Socket.io). It supports multiple rooms, private messaging, user presence, and message history.

## Stack

- Node.js 20+
- Socket.io for WebSocket communication
- Express.js for HTTP server
- ESLint for linting
- npm for package management

## Project Structure

```
realtime-chat-socket/
├── src/
│   ├── server/             # WebSocket server
│   ├── client/             # Frontend client (optional)
│   └── shared/             # Shared types and utilities
├── package.json            # Node.js dependencies
├── .github/
│   ├── workflows/          # GitHub Actions CI/CD
│   ├── ISSUE_TEMPLATE/     # Issue templates
│   └── dependabot.yml      # Dependabot configuration
├── .gitlab-ci.yml          # GitLab CI configuration
└── README.md               # This file
```

## Getting Started

### Prerequisites

- Node.js 20+
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/realtime-chat-socket.git
cd realtime-chat-socket

# Install dependencies
npm install

# Start development server
npm run dev  # or npm start
```

### Running Tests

```bash
npm test
```

### Linting

```bash
npm run lint
```

## Features

- Real-time messaging via WebSockets
- Multiple chat rooms
- Private messaging
- User presence (online/offline)
- Message history
- Typing indicators
- Reconnection handling

## API Endpoints (HTTP)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /health | Health check |
| GET | /api/rooms | List chat rooms |
| POST | /api/rooms | Create a room |

## WebSocket Events

| Event | Direction | Description |
|-------|-----------|-------------|
| connection | Client → Server | Establish connection |
| join-room | Client → Server | Join a chat room |
| leave-room | Client → Server | Leave a chat room |
| message | Bidirectional | Send/receive messages |
| typing | Client → Server | Typing indicator |
| user-status | Server → Client | User online/offline |

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support options and resources.

## Security

See [SECURITY.md](SECURITY.md) for our security policy and vulnerability reporting process.