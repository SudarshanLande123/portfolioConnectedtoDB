# Personal Portfolio Website

A complete, production-ready full-stack personal portfolio website built with Node.js, Express, MongoDB, and vanilla JavaScript.

## 🚀 Features

- **Fully Responsive Design**: Mobile-first approach with modern CSS Grid and Flexbox
- **Dynamic Content**: Backend-driven content management via RESTful APIs
- **Contact Form**: Validated contact form with email notifications
- **Clean Architecture**: MVC pattern with separation of concerns
- **Production Ready**: Environment-based configuration and error handling

## 📋 Tech Stack

### Frontend
- HTML5
- CSS3 (Mobile-first, Responsive)
- Vanilla JavaScript (ES6+)

### Backend
- Node.js
- Express.js
- MongoDB with Mongoose
- Nodemailer (Email service)

## 📁 Project Structure

```
Portfolio/
├── config/
│   └── database.js          # MongoDB connection
├── controllers/
│   ├── profileController.js
│   ├── skillController.js
│   ├── projectController.js
│   └── contactController.js
├── middlewares/
│   ├── errorHandler.js      # Centralized error handling
│   └── logger.js            # Request logging
├── models/
│   ├── Profile.js
│   ├── Skill.js
│   ├── Project.js
│   └── Contact.js
├── routes/
│   ├── profile.js
│   ├── skills.js
│   ├── projects.js
│   └── contact.js
├── services/
│   └── emailService.js      # Email sending service
├── utils/
│   └── validators.js        # Input validation
├── public/
│   ├── css/
│   │   └── styles.css       # Main stylesheet
│   ├── js/
│   │   ├── main.js          # Common utilities
│   │   ├── home.js
│   │   ├── about.js
│   │   ├── skills.js
│   │   ├── projects.js
│   │   └── contact.js
│   ├── index.html
│   ├── about.html
│   ├── skills.html
│   ├── projects.html
│   └── contact.html
├── .env.example
├── .gitignore
├── package.json
├── server.js
└── README.md
```

## 🛠️ Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or MongoDB Atlas account)
- npm or yarn

### Step 1: Clone or Download
```bash
cd Portfolio
```

### Step 2: Install Dependencies
```bash
npm install
```

### Step 3: Environment Configuration
1. Copy `.env.example` to `.env`:
```bash
cp .env.example .env
```

2. Edit `.env` and fill in your configuration:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/portfolio
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password
CONTACT_EMAIL=your-email@gmail.com
```

### Step 4: Start MongoDB
If using local MongoDB:
```bash
# On macOS with Homebrew
brew services start mongodb-community

# On Linux
sudo systemctl start mongod

# On Windows
net start MongoDB
```

Or use MongoDB Atlas (cloud) and update `MONGODB_URI` in `.env`.

### Step 5: Run the Application

**Development mode (with auto-reload):**
```bash
npm run dev
```

**Production mode:**
```bash
npm start
```

The server will start on `http://localhost:5000`

## 📝 Database Setup

The application will automatically create collections when you first use the APIs. However, you can seed initial data using MongoDB Compass, MongoDB Shell, or API calls.


