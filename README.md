# Mobile Phone Shopping Chatbot 🤖📱

An AI-powered chatbot that helps users find the best mobile phones in the Indian market. Built with Node.js, Express, Google Gemini AI, and MongoDB.

## 🚀 Quick Start Guide

### Prerequisites
- **Node.js** v18 or higher - [Download](https://nodejs.org/)
- **MongoDB Atlas** account (FREE) - [Sign up](https://www.mongodb.com/cloud/atlas/register)
- **Google Gemini API** key - [Get it here](https://makersuite.google.com/app/apikey)

### Step 1: Clone & Install
```bash
# Navigate to project directory
cd d:\c++\copilot\chatbot

# Install all dependencies
npm install
```

### Step 2: Setup Environment Variables
Create a `.env` file in the root directory:
```env
# Required: Google Gemini AI API Key
GEMINI_API_KEY=your_actual_gemini_api_key_here

# Server Configuration
PORT=3000
NODE_ENV=development

# Optional: MongoDB Connection String (get from MongoDB Atlas)
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/chatbot?retryWrites=true&w=majority
```

**Note:** The app works WITHOUT MongoDB (fallback mode), but chat history won't persist across restarts.

### Step 3: Setup MongoDB Atlas (Optional but Recommended)
1. Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas/register)
2. Create **FREE M0 Cluster** (512MB storage)
3. Create database user:
   - Username: `your_username`
   - Password: `your_password`
4. Network Access:
   - Add IP: `0.0.0.0/0` (allow from anywhere)
5. Get connection string:
   - Click "Connect" → "Connect your application"
   - Copy connection string
   - Replace `<username>` and `<password>`
6. Add to `.env` file as `MONGODB_URI`

### Step 4: Run the Application

**Development Mode** (with auto-restart):
```bash
npm run dev
```

**Production Mode**:
```bash
npm start
```

### Step 5: Open in Browser
Navigate to: **http://localhost:3000**

---

## 🌟 Features

- 💬 **Intelligent Conversations** - Powered by Google Gemini 2.5 Flash
- 📱 **Phone Recommendations** - Real-time price and specification searches
- 💾 **Persistent Chat History** - MongoDB integration with session management
- 📁 **Archive System** - Stores last 10 chat sessions
- 📊 **Export Functionality** - Download chat history as text files
- 🎨 **Modern UI** - Purple gradient theme with responsive design
- 🔄 **Auto-Cleanup** - Automatically maintains last 10 sessions
- 🔄 **Fallback Mode** - Works in-memory if MongoDB is unavailable

## 🏗️ Project Architecture

### MVC Structure
```
chatbot/
├── server.js                  # Express server & route definitions
├── controllers/
│   └── chatController.js      # Business logic & request handling
├── services/
│   ├── geminiService.js       # Google Gemini AI integration
│   └── databaseService.js     # MongoDB operations with fallback
├── public/                    # Static frontend files
│   ├── index.html             # Chat UI
│   ├── app.js                 # Frontend JavaScript logic
│   └── styles.css             # Styling (purple gradient theme)
├── .env                       # Environment variables
└── package.json               # Dependencies & scripts
```

### Key Components

#### 1️⃣ **Server Layer** (`server.js`)
- **Express.js** web server
- Serves static files from `public/` directory
- Defines API routes for chat operations
- Handles graceful shutdown with database cleanup

#### 2️⃣ **Controller Layer** (`controllers/chatController.js`)
- **ChatController** class manages all chat operations
- Handles HTTP requests and responses
- Coordinates between Gemini AI and Database services
- Auto-cleanup of old sessions every 6 hours
- **Key Methods:**
  - `handleChat()` - Process user messages
  - `getHistory()` - Retrieve chat history
  - `getSummary()` - Get conversation summary
  - `getRecentSessions()` - List last 10 sessions
  - `deleteSession()` - Remove specific chat
  - `clearHistory()` - Start new conversation

#### 3️⃣ **Service Layer**

**`services/geminiService.js`** - AI Integration
- **GoogleGenAI** client wrapper
- Uses `gemini-2.5-flash` model
- **System Prompt:** Focuses AI on mobile phone shopping for Indian market
- **Key Methods:**
  - `chat(userMessage, conversationSummary)` - Generate AI responses
  - `generateSummary(userMessage, aiResponse, previousSummary)` - Create conversation summaries

**`services/databaseService.js`** - Data Persistence
- **MongoDB Atlas** integration with fallback
- Singleton pattern for connection management
- **In-Memory Fallback:** Uses `Map()` if MongoDB unavailable
- **Auto-Indexing:** Creates indexes on connection
- **Key Methods:**
  - `saveSession()` - Store/update session metadata
  - `saveMessage()` - Store individual messages
  - `getSessionHistory()` - Retrieve all messages
  - `getRecentSessions()` - Get last N sessions
  - `cleanupOldSessions()` - Keep only last 10 sessions

#### 4️⃣ **Frontend Layer** (`public/app.js`)
- **Session Management:** Generates unique session IDs
- **LocalStorage:** Persists session across page reloads
- **Real-time Chat:** Async fetch API calls
- **History Features:** View, load, export, delete chats
- **Message Formatting:** Markdown-style bold, italic, prices
- **Auto-resize textarea** & character counter (1000 max)

## 🔄 Application Flow

### 1. **Server Startup Flow**
```
1. Load environment variables (.env)
2. Initialize Express server
3. Setup middleware (JSON, URL-encoded)
4. DatabaseService connects to MongoDB
   ├─ Success: Create indexes, enable persistence
   └─ Failure: Fallback to in-memory mode
5. Register API routes
6. Serve static files from public/
7. Start listening on PORT 3000
8. Log connection status
```

### 2. **Chat Message Flow**
```
User Types Message → Frontend (app.js)
          ↓
    POST /api/chat
          ↓
ChatController.handleChat()
          ↓
    ┌─────────────────┐
    │ 1. Validate     │
    │ 2. Get Session  │──→ DatabaseService
    │ 3. Call Gemini  │──→ GeminiService (with conversation summary)
    │ 4. Save Messages│──→ DatabaseService (user + assistant)
    │ 5. Generate     │──→ GeminiService (update summary)
    │    Summary      │
    │ 6. Update       │──→ DatabaseService (session metadata)
    │    Session      │
    └─────────────────┘
          ↓
    JSON Response
          ↓
    Frontend displays message
```

### 3. **Database Flow**

**With MongoDB (Normal Mode):**
```
Request → DatabaseService
    ↓
Check if client connected
    ↓
Perform MongoDB operation
    ├─ sessions collection (metadata)
    └─ messages collection (chat history)
    ↓
Return data
```

**Without MongoDB (Fallback Mode):**
```
Request → DatabaseService
    ↓
Check if client === null
    ↓
Use in-memory Map()
    ├─ inMemorySessions (Map)
    └─ inMemoryMessages (Map)
    ↓
Return data (lost on restart)
```

### 4. **Session Management Flow**
```
1. User opens chatbot
   └─ Check localStorage for sessionId
      ├─ Found: Use existing session
      └─ Not found: Generate new session_timestamp_random
2. Load chat history from database
3. User sends messages (linked to sessionId)
4. User clicks "Clear Chat"
   └─ Generate new sessionId
   └─ Previous session saved in database
5. User clicks "History"
   └─ Fetch last 10 sessions from database
   └─ Can load/delete/export any session
6. Auto-cleanup runs every 6 hours
   └─ Keep only last 10 sessions
   └─ Delete older sessions and messages
```

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Runtime** | Node.js v18+ | JavaScript runtime |
| **Framework** | Express.js | Web server & routing |
| **AI Model** | Google Gemini 2.5 Flash | Conversational AI |
| **Database** | MongoDB Atlas | Cloud NoSQL database |
| **Frontend** | Vanilla JavaScript | Client-side logic |
| **Styling** | Custom CSS3 | Modern gradient UI |
| **Environment** | dotenv | Config management |

## 📦 Dependencies

```json
{
  "dependencies": {
    "@google/genai": "^1.30.0",    // Google Gemini AI SDK
    "dotenv": "^16.6.1",            // Environment variables
    "express": "^4.18.2",           // Web framework
    "mongodb": "^7.0.0"             // MongoDB driver
  },
  "devDependencies": {
    "nodemon": "^3.0.1"             // Auto-restart in dev mode
  }
}
```

## 📡 API Documentation

### Chat Endpoints

| Method | Endpoint | Description | Request Body/Query |
|--------|----------|-------------|-------------------|
| `POST` | `/api/chat` | Send message to chatbot | `{ message: string, sessionId: string }` |
| `GET` | `/api/chat/history` | Get session chat history | `?sessionId=xxx` |
| `GET` | `/api/chat/summary` | Get conversation summary | `?sessionId=xxx` |
| `GET` | `/api/chat/sessions` | Get recent sessions | `?limit=10` |
| `DELETE` | `/api/chat/session` | Delete specific session | `{ sessionId: string }` |
| `POST` | `/api/chat/clear` | Clear/start new session | `{ sessionId: string }` |

### Example API Usage

**1. Send Message**
```javascript
POST http://localhost:3000/api/chat
Content-Type: application/json

{
  "message": "Best phone under 20000 rupees?",
  "sessionId": "session_1234567890"
}

// Response
{
  "success": true,
  "message": "Here are the best phones under ₹20,000...",
  "sessionId": "session_1234567890",
  "metadata": {
    "messageCount": 4,
    "conversationSummary": "User looking for budget phones..."
  }
}
```

**2. Get Chat History**
```javascript
GET http://localhost:3000/api/chat/history?sessionId=session_1234567890

// Response
{
  "success": true,
  "history": [
    {
      "role": "user",
      "content": "Best phone under 20000?",
      "timestamp": 1701234567890
    },
    {
      "role": "assistant",
      "content": "Here are the best phones...",
      "timestamp": 1701234568900
    }
  ],
  "summary": "User asked about phones under 20k...",
  "messageCount": 2,
  "startTime": 1701234567890
}
```

**3. Get Recent Sessions**
```javascript
GET http://localhost:3000/api/chat/sessions?limit=10

// Response
{
  "success": true,
  "sessions": [
    {
      "session_id": "session_1234567890",
      "created_at": 1701234567890,
      "last_activity": 1701234590000,
      "message_count": 10,
      "summary": "Discussion about budget phones..."
    }
  ]
}
```

## 🎯 Key Features Explained

### 1. **Intelligent Conversation Context**
- Each message includes a conversation summary
- Gemini AI maintains context across multiple messages
- Summaries are auto-generated after each exchange

### 2. **Session Persistence**
- Unique session IDs stored in browser localStorage
- Load previous conversations from history
- Continue old conversations seamlessly

### 3. **Database Collections**

**sessions** collection:
```javascript
{
  _id: ObjectId,
  session_id: "session_1234567890",  // Unique identifier
  created_at: 1701234567890,         // Unix timestamp
  last_activity: 1701234590000,      // Last message time
  message_count: 10,                 // Total messages
  summary: "User looking for..."     // AI-generated summary
}
```

**messages** collection:
```javascript
{
  _id: ObjectId,
  session_id: "session_1234567890",  // Links to session
  role: "user" | "assistant",        // Message sender
  content: "Best phone under 20k?",  // Message text
  timestamp: 1701234567890           // Unix timestamp
}
```

### 4. **Auto-Cleanup System**
- Runs every 6 hours automatically
- Keeps last 10 sessions only
- Deletes older sessions and messages
- Prevents database bloat

### 5. **Fallback Mode**
- If MongoDB connection fails, switches to in-memory storage
- Uses JavaScript `Map()` objects
- Data lost on server restart
- No code changes required

## 📊 Database Schema & Indexes

**Indexes for Performance:**
```javascript
// sessions collection
{ session_id: 1 }      // Unique index
{ last_activity: -1 }  // Sort by recent

// messages collection
{ session_id: 1, timestamp: 1 }  // Compound index for history queries
```

## 🎨 Frontend Features

### Chat Interface
- ✅ Real-time messaging
- ✅ Auto-scroll to latest message
- ✅ Loading indicators
- ✅ Character counter (1000 max)
- ✅ Auto-resizing textarea
- ✅ Enter to send, Shift+Enter for newline

### History Management
- **📜 History Button** - View last 10 archived chats
- **🔄 Load Archive** - Continue old conversations
- **💾 Export Chat** - Download as `.txt` file
- **🗑️ Delete Session** - Remove specific chats
- **🆕 Clear Chat** - Start new conversation

### Message Formatting
- **Bold:** `**text**` → **text**
- **Italic:** `*text*` → *text*
- **Price Highlight:** `₹20000` → <span style="color: gold;">₹20000</span>
- **Line breaks** preserved
- **Bullet points** converted to HTML lists

## 🐛 Troubleshooting

### Server Won't Start
```bash
# Check if port 3000 is already in use
netstat -ano | findstr :3000

# Kill the process using the port (replace PID)
taskkill /PID <PID> /F

# Or use a different port
$env:PORT=3001; npm start
```

### MongoDB Connection Fails
**Symptoms:** "Running in MEMORY-ONLY mode" message

**Solutions:**
1. Verify `MONGODB_URI` in `.env` file
2. Check MongoDB Atlas Network Access (allow `0.0.0.0/0`)
3. Verify database user credentials
4. Check if cluster is active (not paused)

**Note:** App still works in fallback mode!

### Gemini API Errors
**Error:** "Failed to get response from AI"

**Solutions:**
1. Check `GEMINI_API_KEY` in `.env`
2. Verify API key at [Google AI Studio](https://makersuite.google.com/app/apikey)
3. Check API quota (15 requests/minute free tier)
4. Ensure no spaces in API key

### Chat History Not Loading
**Solutions:**
1. Check browser console for errors (F12)
2. Verify sessionId in localStorage
3. Check MongoDB connection status
4. Try clearing localStorage and starting new chat

## 🚀 Deployment

### Deploy to Render (FREE)
1. Push code to GitHub
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your repository
4. Configure:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Environment Variables:**
     - `GEMINI_API_KEY` = your_key
     - `MONGODB_URI` = your_connection_string
     - `PORT` = 3000
5. Deploy (free tier: 750 hours/month)

### Deploy to Railway
```bash
# Install Railway CLI
npm install -g @railway/cli

# Login and deploy
railway login
railway init
railway up

# Add environment variables in Railway dashboard
```

## 🔐 Security Features

✅ **API Key Protection** - Never exposed to frontend  
✅ **System Prompt Protection** - Rejects prompt injection attempts  
✅ **Input Validation** - 1000 character limit on messages  
✅ **Content Filtering** - Rejects harmful/off-topic requests  
✅ **Phone-Focused** - AI only responds to phone-related queries  
✅ **Environment Variables** - Sensitive data in `.env`  

## 📝 Important Notes

### Message Limit
- Maximum 1000 characters per message
- Enforced on both frontend and backend

### Session Limits
- Last 10 sessions kept automatically
- Older sessions deleted every 6 hours
- Cleanup runs in background

### AI Rate Limits
- **Free Tier:** 15 requests per minute
- **Model:** gemini-2.5-flash (latest)
- Automatic retry on rate limit errors

### Database Considerations
- **Free MongoDB:** 512MB storage (thousands of chats)
- Indexes created automatically on startup
- Connection pooling handled by driver

## 🤝 Contributing

Contributions welcome! To contribute:
1. Fork the repository
2. Create feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open Pull Request

## 📞 Support & Resources

- **MongoDB Documentation:** [docs.mongodb.com](https://docs.mongodb.com/)
- **Google Gemini AI:** [ai.google.dev](https://ai.google.dev/)
- **Express.js Guide:** [expressjs.com](https://expressjs.com/)
- **Report Issues:** Open a GitHub issue

## 📄 License

MIT License - Free to use for personal and commercial projects.

---

**Built with ❤️ using Node.js, Express, Google Gemini AI, and MongoDB**

🌟 Star this repo if you find it helpful!
