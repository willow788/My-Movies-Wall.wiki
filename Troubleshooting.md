# 🆘 Troubleshooting

Common issues and solutions for My Movies Wall.

## 🚫 Server Won't Start

### Issue:  `Error: Cannot find module 'express'`

**Solution**: Install dependencies

```bash
cd code
npm install
```

### Issue: `Port 3000 is already in use`

**Solution 1**: Use a different port

```bash
PORT=8080 npm start
```

**Solution 2**: Kill the process using port 3000

**On macOS/Linux:**
```bash
lsof -ti: 3000 | xargs kill
```

**On Windows:**
```cmd
netstat -ano | findstr :3000
taskkill /PID <PID_NUMBER> /F
```

## 🖼️ Posters Not Displaying

### Issue:  Posters show "No Poster" fallback

**Checklist**: 

1. ✅ Check image exists in `/code/imgs/` directory
2. ✅ Verify path in `movies.json` matches filename exactly
3. ✅ Check file extension (. jpg, .png, .webp)
4. ✅ Ensure no typos in filename

**Example**:

```json
// ❌ Wrong
{
  "title": "Inception",
  "poster": "/imgs/inceptoin.jpg"  // Typo!
}

// ✅ Correct
{
  "title": "Inception",
  "poster": "/imgs/inception.jpg"
}
```

### Issue: Images are broken links

**Solution**: Check browser console (F12) for 404 errors

Common causes:
- Wrong path (should start with `/imgs/`)
- File doesn't exist
- Case sensitivity (Linux/Mac are case-sensitive)

## 📄 JSON Errors

### Issue: `Unexpected token in JSON`

**Solution**: Validate your JSON

Common mistakes: 

```json
// ❌ Trailing comma
[
  {
    "title":  "Movie",
    "poster": "/imgs/poster.jpg"
  },  // ← Remove this comma
]

// ✅ Correct
[
  {
    "title": "Movie",
    "poster": "/imgs/poster.jpg"
  }
]
```

**Validation Tools**: 
- [JSONLint](https://jsonlint.com/)
- VS Code:  JSON validation built-in

### Issue: `Cannot read property 'forEach' of undefined`

**Cause**: `movies.json` is not returning an array

**Solution**:  Ensure `movies.json` starts with `[` and ends with `]`

```json
[
  { "title": "Movie 1", "poster": "/imgs/1.jpg" },
  { "title": "Movie 2", "poster": "/imgs/2.jpg" }
]
```

## 🌐 Browser Issues

### Issue: Styles not updating

**Solution**: Hard refresh

- **Chrome/Firefox**: `Ctrl + Shift + R` (Windows/Linux)
- **Safari**: `Cmd + Shift + R` (Mac)
- Or clear browser cache

### Issue: Changes not showing

**Checklist**: 
1. Save all files
2. Restart server (`Ctrl + C`, then `npm start`)
3. Hard refresh browser
4. Check correct URL (`localhost:3000`)

## 🔄 Node.js Issues

### Issue: `node:  command not found`

**Solution**: Install Node.js

Download from [nodejs.org](https://nodejs.org/)

Verify installation:
```bash
node --version
npm --version
```

### Issue: Permission errors on npm install

**Solution**: Fix npm permissions

```bash
sudo chown -R $(whoami) ~/. npm
sudo chown -R $(whoami) /usr/local/lib/node_modules
```

## 🎨 Styling Issues

### Issue:  Grid not responsive

**Solution**: Check viewport meta tag in `index.html`

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Issue: Colors not changing

**Solution**:  Ensure CSS variables are in `:root`

```css
:root {
  --accent-a: #7c6cff;
  /* other variables */
}
```

## 📱 Mobile Issues

### Issue: Posters too small on mobile

**Solution**: Add responsive grid

```css
@media (max-width: 768px) {
  .wall {
    grid-template-columns:  repeat(auto-fill, minmax(140px, 1fr));
    gap: 20px;
  }
}
```

## 🔍 Debugging Tips

### Enable Detailed Logging

Add to `server.js`:

```javascript
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();
});
```

### Check Movies Loaded

Add to `index.html` JavaScript:

```javascript
fetch('/api/movies')
  .then(res => res.json())
  .then(movies => {
    console.log('Movies loaded:', movies. length);
    console.log(movies);
  });
```

### Browser DevTools

1. Press `F12` to open DevTools
2. **Console**: Check for JavaScript errors
3. **Network**: Check failed requests
4. **Elements**: Inspect HTML/CSS

## 🐛 Common Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| `EADDRINUSE` | Port in use | Change port or kill process |
| `ENOENT` | File not found | Check file paths |
| `SyntaxError` | Invalid JSON | Validate JSON syntax |
| `404` | Resource not found | Verify file locations |
| `500` | Server error | Check server logs |

## 📞 Getting More Help

Still stuck? Here's how to get help:

1. **Check Wiki**: Review all wiki pages
2. **Search Issues**: [Existing issues](https://github.com/willow788/My-Movies-Wall/issues)
3. **Create Issue**: [New issue](https://github.com/willow788/My-Movies-Wall/issues/new)

### When Creating an Issue

Include:
- Operating system (Windows, Mac, Linux)
- Node.js version (`node --version`)
- npm version (`npm --version`)
- Error message (full text)
- Steps to reproduce
- Screenshots if applicable

## 💡 Preventive Measures

1. **Backup**: Keep backups of `movies.json`
2. **Validate**: Always validate JSON before saving
3. **Test**: Test with one movie before adding many
4. **Version Control**: Use Git to track changes
5. **Dependencies**: Keep npm packages updated

---

[← API Reference](API-Reference) | [Next: Advanced Features →](Advanced-Features)