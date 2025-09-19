# Ruggine Chat Application 🦀

A modern, real-time chat application built with **Rust** backend and **React** frontend, featuring group management and user invitations.

![Rust](https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=for-the-badge&logo=sqlite&logoColor=white)

## 🚀 Features

- **Real-time Messaging**: Live chat with automatic message updates
- **Group Management**: Create and manage chat groups
- **User Invitations**: Invite users to groups with acceptance/rejection system
- **User Authentication**: Secure login and registration system
- **Username Display**: Smart username resolution with ID fallback
- **Responsive UI**: Modern React interface with custom styling
- **API-First Design**: RESTful API architecture

## 🏗️ Project Structure

```
├── src/                    # Rust Backend
│   ├── main.rs            # Application entry point
│   ├── server.rs          # Server configuration
│   ├── config/            # Database configuration
│   ├── controllers/       # HTTP request handlers
│   ├── models/            # Data models (User, Group, Message, Invitation)
│   ├── repositories/      # Database access layer
│   ├── routes/            # API route definitions
│   ├── services/          # Business logic layer
│   └── utils/             # Utility functions
├── frontend/              # React Frontend
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── hooks/         # Custom React hooks
│   │   └── services/      # API service layer
│   └── public/            # Static assets
├── data/                  # SQLite database
└── target/                # Rust build artifacts
```

## 🛠️ Technology Stack

### Backend (Rust)
- **Axum**: Modern web framework for Rust
- **SQLx**: Async SQL toolkit with compile-time verification
- **SQLite**: Lightweight, embedded database
- **Tokio**: Asynchronous runtime
- **Serde**: Serialization/deserialization framework
- **bcrypt**: Password hashing
- **Tower-HTTP**: CORS and middleware support

### Frontend (React)
- **React 18**: Modern React with hooks
- **JavaScript ES6+**: Modern JavaScript features
- **Custom Hooks**: Reusable state logic
- **CSS3**: Custom styling with Flexbox/Grid
- **Fetch API**: HTTP client for API communication

## ⚡ Quick Start

### Prerequisites
- Rust (latest stable version)
- Node.js (16+)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/marcodonatucci/ruggine.git
   cd ruggine
   ```

2. **Set up the backend**
   ```bash
   # Install Rust dependencies and run
   cargo run
   ```
   The server will start on `http://localhost:8000`

3. **Set up the frontend**
   ```bash
   cd frontend
   npm install
   npm start
   ```
   The React app will start on `http://localhost:3000`

### First Run
1. Register a new user account
2. Create your first group
3. Invite other users by their ID
4. Start chatting!

## 📡 API Endpoints

### Authentication
- `POST /auth/register` - User registration
- `POST /auth/login` - User login

### Users
- `GET /users/user/:id` - Get user information

### Groups
- `GET /groups/user/:user_id` - Get user's groups
- `POST /groups` - Create new group

### Messages
- `GET /messages/:group_id` - Get group messages
- `POST /messages` - Send message

### Invitations
- `GET /invitations/user/:user_id` - Get user invitations
- `POST /invitations` - Create invitation
- `PUT /invitations/:id/accept` - Accept invitation
- `PUT /invitations/:id/reject` - Reject invitation

## 🎨 Key Features Implementation

### Real-time Updates
- Messages: Polling every 3 seconds
- Invitations: Polling every 5 seconds (optimized to prevent UI glitches)
- Groups: Dynamic updates on invitation acceptance

### Username Resolution
- Custom React hook (`useUsernames`) for efficient username caching
- Smart fallback to user ID when username unavailable
- Preloading of usernames for better performance

### Responsive Design
- Two-column layout with groups management and chat
- Mobile-friendly responsive design
- Custom CSS with Rust-themed orange color scheme

### Database Schema
- **Users**: Authentication and profile data
- **Groups**: Chat group information
- **Messages**: Chat messages with timestamps
- **Invitations**: Group invitation system

## 🔒 Security Features

- Password hashing with bcrypt
- CORS configuration for secure frontend-backend communication
- Input validation and sanitization
- Error handling and user feedback

## 🚧 Development Notes

### Code Organization
- **Repository Pattern**: Clean separation of data access
- **Service Layer**: Business logic abstraction
- **Controller Pattern**: HTTP request handling
- **Custom Hooks**: Reusable React state management

### Performance Optimizations
- Database connection pooling with SQLx
- React component memoization
- Efficient polling strategies to minimize server load
- Username caching to reduce API calls

## 📝 Future Enhancements

- [ ] WebSocket implementation for true real-time messaging
- [ ] File sharing capabilities
- [ ] User presence indicators
- [ ] Message search functionality
- [ ] Push notifications
- [ ] Message encryption
- [ ] User roles and permissions

## 👥 Contributing

This project was developed as part of a university course on distributed systems. Contributions and suggestions are welcome!

## 📄 License

This project is for educational purposes. Please check with the original authors for licensing information.

---

**Built with ❤️ using Rust and React**