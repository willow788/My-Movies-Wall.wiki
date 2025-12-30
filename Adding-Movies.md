# 🎬 Adding Movies

Learn how to add, edit, and manage movies in your collection.

## 📝 Movie Data Format

Movies are stored in `code/movies.json` as a JSON array: 

```json
[
  {
    "title": "Movie Title",
    "poster": "/imgs/poster-filename.jpg"
  }
]
```

## ➕ Adding a New Movie

### Method 1: Manual Entry

1. Open `code/movies.json` in your text editor
2. Add a new object to the array:

```json
{
  "title": "The Matrix",
  "poster": "/imgs/the-matrix. jpg"
}
```

3. Save the file
4. Refresh your browser

### Method 2: Complete Example

```json
[
  {
    "title": "How to Lose a Guy in 10 Days",
    "poster": "/imgs/how to loose a guy in 10 days. jpg"
  },
  {
    "title": "10 Things I Hate About You",
    "poster": "/imgs/10 things i hate about you.jpg"
  },
  {
    "title":  "Your New Movie",
    "poster": "/imgs/your-new-movie.jpg"
  }
]
```

## 🖼️ Managing Poster Images

### Image Location

Store poster images in:  `code/imgs/`

### Recommended Specifications

- **Format**: JPG, PNG, or WebP
- **Aspect Ratio**: 2:3 (e.g., 600x900px)
- **File Size**: < 500KB for optimal loading
- **Resolution**: 600-800px width recommended

### Adding Poster Files

1. Create an `imgs` folder in `code/` (if it doesn't exist)
2. Add your poster image
3. Reference it in `movies.json`:

```json
{
  "title": "Inception",
  "poster": "/imgs/inception.jpg"
}
```

## 🔄 Using Poster Sync Utilities

### Check Posters

Verify all posters exist:

```bash
node check-posters.mjs
```

### Check Image Sizes

Validate image dimensions:

```bash
node check-sizes.mjs
```

### Sync Posters

Synchronize poster data:

```bash
node sync-posters.mjs
```

## 🎨 Fallback Poster

If a poster image is missing or fails to load, the app displays a default "No Poster" SVG automatically.

## ✏️ Editing Movies

### Changing a Title

Update the `title` field:

```json
{
  "title": "The Avengers (2012)",
  "poster": "/imgs/the avengers.jpg"
}
```

### Changing a Poster

Update the `poster` field:

```json
{
  "title": "Iron Man",
  "poster": "/imgs/iron-man-new-poster.jpg"
}
```

## 🗑️ Removing Movies

Simply delete the entire movie object from the JSON array: 

```json
[
  {
    "title": "Movie to Keep",
    "poster": "/imgs/keep. jpg"
  }
  // Deleted movie object removed
]
```

## 🔍 JSON Validation

### Important Rules

- Use double quotes `"` for strings
- Add commas between objects (but not after the last one)
- No trailing commas
- Valid JSON structure

### Validate Your JSON

Use online validators: 
- [JSONLint](https://jsonlint.com/)
- [JSON Formatter](https://jsonformatter.curiousconcept.com/)

## 💡 Tips

1. **Naming Convention**: Use lowercase, hyphenated filenames for images
2. **Special Characters**: Avoid special characters in filenames
3. **Backup**: Keep a backup of `movies.json` before major changes
4. **Testing**: Test with one movie first before adding many

## 📊 Example Collection

```json
[
  {
    "title": "The Matrix",
    "poster": "/imgs/the-matrix.jpg"
  },
  {
    "title": "Inception",
    "poster": "/imgs/inception. jpg"
  },
  {
    "title": "Interstellar",
    "poster":  "/imgs/interstellar.jpg"
  }
]
```

---

[← Getting Started](Getting-Started) | [Next: Styling Guide →](Styling-Guide)