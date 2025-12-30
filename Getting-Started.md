# 🚀 Getting Started

This guide will help you set up My Movies Wall on your local machine.

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14 or higher) - [Download here](https://nodejs.org/)
- **npm** (comes with Node.js)
- **Git** - [Download here](https://git-scm.com/)

### Verify Installation

```bash
node --version
npm --version
git --version
```

## 📦 Installation Steps

### Step 1: Clone the Repository

```bash
git clone https://github.com/willow788/My-Movies-Wall.git
cd My-Movies-Wall
```

### Step 2: Navigate to Code Directory

```bash
cd code
```

### Step 3: Install Dependencies

```bash
npm install
```

This will install: 
- Express.js (v5.2.1) - Web framework
- All required dependencies from `package-lock.json`

### Step 4: Start the Server

```bash
npm start
```

Or for development:

```bash
npm run dev
```

### Step 5: Open in Browser

Navigate to:  **http://localhost:3000**

You should see your movie wall with the default movies!  🎉

## 🗂️ Project Structure

```
My-Movies-Wall/
├── code/
│   ├── index.html          # Main UI (HTML, CSS, JavaScript)
│   ├── server.js           # Express server
│   ├── movies.json         # Movie data
│   ├── package. json        # Node dependencies
│   ├── sync-posters.mjs    # Poster sync utility
│   ├── check-posters.mjs   # Validate posters
│   └── check-sizes.mjs     # Check image sizes
├── Demonstration/
│   └── Demo.png            # Screenshot
└── README.md               # Documentation
```

## ⚙️ Configuration

The default configuration runs on **port 3000**. To change this, edit `server.js`:

```javascript
const PORT = process.env.PORT || 3000;
```

## 🎬 Next Steps

- **[Add Your Movies](Adding-Movies)** - Learn how to add your favorite films
- **[Customize Styling](Styling-Guide)** - Change colors and themes
- **[Configure API](API-Reference)** - Understand the backend

## 🆘 Need Help?

Check the **[Troubleshooting](Troubleshooting)** page or [open an issue](https://github.com/willow788/My-Movies-Wall/issues).

---

[← Back to Home](Home) | [Next: Adding Movies →](Adding-Movies)