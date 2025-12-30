# 🚀 Advanced Features

Explore advanced utilities and features of My Movies Wall.

## 🔄 Poster Synchronization

### sync-posters.mjs

Automatically synchronize movie posters from external sources.

```bash
node sync-posters.mjs
```

**Features**:
- Downloads missing posters
- Updates poster URLs
- Validates image formats
- Creates backup of `movies.json`

### Configuration

Edit `sync-posters.mjs` to customize: 

```javascript
const CONFIG = {
  posterSource: 'tmdb',  // Movie database
  apiKey: 'YOUR_API_KEY',
  imageSize: 'w780',
  backupPath: './backup'
};
```

## ✅ Poster Validation

### check-posters.mjs

Verify all poster files exist and are accessible.

```bash
node check-posters.mjs
```

**Output Example**:
```
✓ how to loose a guy in 10 days. jpg - OK
✓ 10 things i hate about you.jpg - OK
✗ missing-poster.jpg - NOT FOUND
```

**Features**:
- Lists all movies
- Checks file existence
- Reports missing posters
- Suggests fixes

## 📏 Size Verification

### check-sizes.mjs

Validate image dimensions and file sizes.

```bash
node check-sizes.mjs
```

**Output Example**:
```
File: inception.jpg
  Dimensions: 600x900 ✓
  File Size: 245 KB ✓
  
File: oversized.jpg
  Dimensions: 2000x3000 ⚠️ (Too large)
  File Size: 1.2 MB ⚠️ (Exceeds 500 KB)
```

**Recommendations**:
- **Ideal dimensions**: 600x900px (2:3 ratio)
- **Max file size**: 500 KB
- **Format**: JPG (best compression)

## 🎨 Theme System

### Creating Custom Themes

Create `themes.json`:

```json
{
  "ocean": {
    "desktop-1": "#c8f1ff",
    "desktop-2": "#b3e5fc",
    "desktop-3": "#81d4fa",
    "accent-a": "#0288d1",
    "accent-b": "#00acc1",
    "accent-c": "#00bcd4"
  },
  "sunset": {
    "desktop-1": "#ffe4b5",
    "desktop-2": "#ffcccb",
    "desktop-3": "#ffd1dc",
    "accent-a":  "#ff6b6b",
    "accent-b": "#ff8c42",
    "accent-c": "#ffd93d"
  }
}
```

### Theme Switcher

Add to `index.html`:

```javascript
function applyTheme(themeName) {
  fetch('/themes.json')
    .then(res => res.json())
    .then(themes => {
      const theme = themes[themeName];
      const root = document. documentElement;
      Object.keys(theme).forEach(key => {
        root.style.setProperty(`--${key}`, theme[key]);
      });
    });
}

// Usage
applyTheme('ocean');
```

## 📊 Movie Statistics

### Add Statistics Display

Create `stats.html`:

```html
<div class="stats">
  <h2>My Collection Stats</h2>
  <div id="stats-content"></div>
</div>

<script>
fetch('/api/movies')
  .then(res => res.json())
  .then(movies => {
    document.getElementById('stats-content').innerHTML = `
      <p>Total Movies: ${movies.length}</p>
      <p>Genres: ${getGenres(movies).length}</p>
    `;
  });
</script>
```

## 🔍 Search Functionality

### Add Search Bar

```html
<input type="text" id="search" placeholder="Search movies..." />

<script>
document.getElementById('search').addEventListener('input', (e) => {
  const query = e.target.value.toLowerCase();
  const posters = document.querySelectorAll('.poster');
  
  posters.forEach(poster => {
    const title = poster. querySelector('. title').textContent.toLowerCase();
    poster.style.display = title.includes(query) ? 'block' : 'none';
  });
});
</script>
```

## 🏷️ Categories & Filtering

### Enhanced Movie Data

```json
[
  {
    "title":  "Inception",
    "poster": "/imgs/inception.jpg",
    "genre": "Sci-Fi",
    "year": 2010,
    "rating": 8.8
  }
]
```

### Filter by Genre

```javascript
function filterByGenre(genre) {
  fetch('/api/movies')
    .then(res => res.json())
    .then(movies => {
      const filtered = movies.filter(m => m.genre === genre);
      renderMovies(filtered);
    });
}
```

## 💾 Local Storage

### Save User Preferences

```javascript
// Save theme preference
function saveTheme(theme) {
  localStorage.setItem('movieWallTheme', theme);
  applyTheme(theme);
}

// Load on page load
window.addEventListener('DOMContentLoaded', () => {
  const savedTheme = localStorage.getItem('movieWallTheme');
  if (savedTheme) {
    applyTheme(savedTheme);
  }
});
```

## 🌓 Dark Mode

### Add Dark Mode Toggle

```css
.dark-mode {
  --win-face:  #2d2d2d;
  --win-face-2: #1a1a1a;
  --desktop-1: #1a1a2e;
  --desktop-2: #16213e;
  --desktop-3: #0f3460;
}
```

```javascript
function toggleDarkMode() {
  document.body.classList.toggle('dark-mode');
  localStorage.setItem('darkMode', 
    document.body.classList.contains('dark-mode')
  );
}
```

## 📥 Export/Import

### Export Movie Collection

```javascript
function exportMovies() {
  fetch('/api/movies')
    .then(res => res.json())
    .then(movies => {
      const dataStr = JSON.stringify(movies, null, 2);
      const blob = new Blob([dataStr], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const link = document.createElement('a');
      link.href = url;
      link.download = 'my-movies-backup.json';
      link.click();
    });
}
```

### Import Movie Collection

```javascript
function importMovies(file) {
  const reader = new FileReader();
  reader.onload = (e) => {
    const movies = JSON.parse(e.target.result);
    // Send to server to update movies. json
    fetch('/api/movies', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(movies)
    });
  };
  reader.readAsText(file);
}
```

## 🎬 Movie Details Modal

### Add Popup Details

```html
<div id="modal" class="modal">
  <div class="modal-content">
    <span class="close">&times;</span>
    <h2 id="modal-title"></h2>
    <img id="modal-poster" />
    <p id="modal-description"></p>
  </div>
</div>
```

```javascript
function showMovieDetails(movie) {
  document.getElementById('modal-title').textContent = movie.title;
  document.getElementById('modal-poster').src = movie.poster;
  document.getElementById('modal').style.display = 'block';
}
```

## 🔗 API Integration

### The Movie Database (TMDb)

```javascript
const TMDB_API_KEY = 'your_api_key';

async function searchMovie(title) {
  const res = await fetch(
    `https://api.themoviedb.org/3/search/movie?api_key=${TMDB_API_KEY}&query=${title}`
  );
  return await res.json();
}
```

## 📱 Progressive Web App (PWA)

### Add manifest.json

```json
{
  "name": "My Movies Wall",
  "short_name":  "MoviesWall",
  "description": "A retro movie poster gallery",
  "start_url":  "/",
  "display":  "standalone",
  "background_color": "#ffd6ea",
  "theme_color":  "#7c6cff",
  "icons": [
    {
      "src": "/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    }
  ]
}
```

## 🚀 Performance Optimization

### Image Lazy Loading

Already implemented: 
```html
<img src="${posterSrc}" loading="lazy" />
```

### Caching Strategy

```javascript
// Service Worker for offline support
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches. match(event.request)
      .then(response => response || fetch(event.request))
  );
});
```

## 💡 Custom Extensions

### Rating System

Add star ratings to movies:

```json
{
  "title": "Inception",
  "poster": "/imgs/inception.jpg",
  "rating": 5
}
```

### Watch Status

Track watched movies:

```json
{
  "title": "Inception",
  "poster":  "/imgs/inception.jpg",
  "watched": true,
  "watchDate": "2025-12-20"
}
```

---

[← Troubleshooting](Troubleshooting) | [Back to Home →](Home)