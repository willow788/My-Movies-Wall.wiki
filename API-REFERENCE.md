# 🔧 API Reference

Documentation for the My Movies Wall backend API.

## 🌐 Server Overview

The application uses **Express.js** (v5.2.1) to serve the frontend and provide a simple REST API.

### Server File:  `server.js`

```javascript
const express = require('express');
const path = require('path');
const fs = require('fs');

const app = express();
const PORT = process.env.PORT || 3000;
```

## 📍 Endpoints

### 1. Root Endpoint

**GET** `/`

Serves the main HTML application. 

#### Response
- **Type**: HTML
- **File**: `index.html`

#### Example

```bash
curl http://localhost:3000/
```

---

### 2. Movies API

**GET** `/api/movies`

Returns the list of all movies in JSON format.

#### Response

```json
[
  {
    "title": "Movie Title",
    "poster": "/imgs/poster. jpg"
  }
]
```

#### Headers
- `Content-Type`: `application/json`

#### Status Codes
- `200 OK` - Success
- `500 Internal Server Error` - Failed to read movies. json

#### Example Request

```bash
curl http://localhost:3000/api/movies
```

#### Example Response

```json
[
  {
    "title": "How to Lose a Guy in 10 Days",
    "poster":  "/imgs/how to loose a guy in 10 days.jpg"
  },
  {
    "title":  "10 Things I Hate About You",
    "poster": "/imgs/10 things i hate about you.jpg"
  }
]
```

---

### 3. Static Files

**GET** `/imgs/*`

Serves static poster images.

#### Example

```bash
curl http://localhost:3000/imgs/inception.jpg
```

## 🛠️ Server Configuration

### Port Configuration

Default port: `3000`

Change via environment variable:

```bash
PORT=8080 npm start
```

Or edit `server.js`:

```javascript
const PORT = 8080;
```

### Static File Directory

Images are served from the `/imgs` directory:

```javascript
app.use('/imgs', express.static(path.join(__dirname, 'imgs')));
```

## 📊 Data Schema

### Movie Object

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `title` | String | Yes | Movie title |
| `poster` | String | Yes | Path to poster image |

#### Example

```json
{
  "title": "The Matrix",
  "poster": "/imgs/the-matrix.jpg"
}
```

## 🔒 CORS & Security

The current implementation has no CORS restrictions. For production:

```javascript
const cors = require('cors');
app.use(cors({
  origin: 'https://yourdomain.com'
}));
```

## 🧪 Testing the API

### Using cURL

```bash
# Get all movies
curl http://localhost:3000/api/movies

# Pretty print JSON
curl http://localhost:3000/api/movies | json_pp
```

### Using JavaScript Fetch

```javascript
fetch('http://localhost:3000/api/movies')
  .then(res => res.json())
  .then(movies => console.log(movies));
```

### Using Postman

1. Create GET request to `http://localhost:3000/api/movies`
2. Send request
3. View JSON response

## 📝 Error Handling

### Movies Not Found

If `movies.json` is missing or corrupted:

```json
{
  "error": "Could not load movies"
}
```

### Image Not Found

If poster image doesn't exist, the app displays a fallback SVG. 

## 🚀 Extending the API

### Adding a POST Endpoint

```javascript
app.post('/api/movies', express.json(), (req, res) => {
  const newMovie = req.body;
  // Add validation and save logic
  res.json({ success: true, movie:  newMovie });
});
```

### Adding Movie Search

```javascript
app.get('/api/movies/search', (req, res) => {
  const query = req.query.q;
  const movies = JSON.parse(fs.readFileSync('./movies.json'));
  const results = movies.filter(m => 
    m.title. toLowerCase().includes(query.toLowerCase())
  );
  res.json(results);
});
```

## 📦 Dependencies

```json
{
  "express": "^5.2.1"
}
```

## 💡 Best Practices

1. **Validate Data**: Always validate `movies.json` format
2. **Error Handling**: Implement try-catch blocks
3. **Environment Variables**: Use `.env` for configuration
4. **Logging**: Add request logging for debugging
5. **Caching**:  Implement caching for better performance

## 🔗 Related Documentation

- [Express.js Docs](https://expressjs.com/)
- [Node.js Docs](https://nodejs.org/docs/)

---

[← Styling Guide](Styling-Guide) | [Next: Troubleshooting →](Troubleshooting)