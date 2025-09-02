# Chat AI App

A modern AI-powered chat application built with **Stream Chat**, **OpenAI**, and web search capabilities. This full-stack application provides an intelligent writing assistant that helps with content creation, research, real-time collaboration, and video content handling.

---

## 🚀 Features

* **Real-time Chat**: Powered by GetStream.io for seamless messaging
* **AI Writing Assistant**: OpenAI GPT-4 integration for intelligent content generation
* **Web Search**: Live web search using Tavily API for current information
* **Video Support**: Send, receive, and preview video messages in chat
* **Modern UI**: Beautiful React interface with dark/light theme support
* **Writing Prompts**: Categorized prompts for business, content, communication, and creative tasks
* **Agent Management**: Dynamic AI agent lifecycle management
* **Secure Authentication**: JWT-based token authentication
* **Responsive Design**: Mobile-first design with Tailwind CSS

---

## 🎬 Demo

https://github.com/user-attachments/assets/c9f0b8d2-6586-4ff4-9ef6-3da33467438c

Watch the Chat AI App in action!


* Real-time chat with AI assistant
* Web search integration
* Video message sending & preview
* Threaded conversation support

---

## 🏗️ Architecture

### Backend (`nodejs-ai-assistant/`)

* Node.js / Express server
* Stream Chat server-side integration
* OpenAI API for AI responses
* Tavily API for web search functionality
* Video message handling (upload and streaming support)
* Agent management system with automatic cleanup

### Frontend (`react-stream-ai-assistant/`)

* React with TypeScript
* Stream Chat React components with video message support
* Tailwind CSS + shadcn/ui for modern styling
* Vite for fast development and building

---

## 📋 Prerequisites

* Node.js v20+
* npm or yarn
* GetStream.io account (free tier available)
* OpenAI API account
* Tavily API account

---

## 🛠️ Setup Instructions

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd chat-ai-app
```

### 2. Backend Setup

```bash
cd nodejs-ai-assistant
npm install
cp .env.example .env
```

Configure your `.env`:

```env
# GetStream credentials
STREAM_API_KEY=your_stream_api_key
STREAM_API_SECRET=your_stream_api_secret

# OpenAI API key
OPENAI_API_KEY=your_openai_api_key

# Tavily API key
TAVILY_API_KEY=your_tavily_api_key
```

### 3. Frontend Setup

```bash
cd ../react-stream-ai-assistant
npm install
cp .env.example .env
```

Configure your `.env`:

```env
VITE_STREAM_API_KEY=your_stream_api_key
VITE_BACKEND_URL=http://localhost:3000
```

---

## 4. Running the Application

### Backend

```bash
cd nodejs-ai-assistant
npm run dev
```

* Runs on [http://localhost:3000](http://localhost:3000)

### Frontend

```bash
cd react-stream-ai-assistant
npm run dev
```

* Runs on [http://localhost:8080](http://localhost:8080)

---

## 📖 How GetStream.io Works

* **Stream Chat Client**: Handles chat operations & real-time updates
* **Channels**: Chat rooms for messages, videos, and threaded conversations
* **Users & Messages**: Text, files, videos, reactions, and custom data
* **JWT Tokens**: Secure authentication
* **Webhooks**: Server-side event handling

---

## 🤖 AI Agent System

* **Lifecycle**: Creation → Initialization → Message Handling → Web Search → Video Processing → Cleanup
* **Capabilities**:

  * Content writing and creative assistance
  * Web research for current information
  * Video summarization / AI-based video suggestions
  * Context-aware responses
  * Customizable prompts

---

## 🎨 UI Components

* Radix UI
* Tailwind CSS
* shadcn/ui components
* Lucide React icons
* Dark Mode support
* Video preview component in chat

---

## 📡 API Endpoints

### Backend Routes

| Method | Endpoint          | Description                         |
| ------ | ----------------- | ----------------------------------- |
| GET    | `/`               | Health check                        |
| POST   | `/start-ai-agent` | Initialize AI agent for a channel   |
| POST   | `/stop-ai-agent`  | Stop and cleanup AI agent           |
| GET    | `/agent-status`   | Check AI agent status               |
| POST   | `/token`          | Generate user authentication tokens |

---

## 🔒 Security Features

* JWT Authentication
* Environment variable protection
* CORS configuration
* Input validation
* Automatic token refresh

---

## 🚀 Deployment

### Backend

* Set environment variables on hosting platform
* Run `npm run start`

### Frontend

* Run `npm run build`
* Deploy `dist` folder to static hosting
* Configure environment variables

---

## 🛠️ Development

### Backend

```bash
cd nodejs-ai-assistant
npm run dev
```

### Frontend

```bash
cd react-stream-ai-assistant
npm run dev
```

### Production Build

```bash
# Backend
cd nodejs-ai-assistant
npm run start

# Frontend
cd react-stream-ai-assistant
npm run build
```

---

## 📚 Technologies Used

**Backend:** Node.js, Express, Stream Chat, OpenAI, Axios, CORS, TypeScript
**Frontend:** React, TypeScript, Vite, Tailwind CSS, Radix UI, shadcn/ui, Lucide React, Video support

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

---


