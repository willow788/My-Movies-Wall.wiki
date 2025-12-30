# 🎨 Styling Guide

Customize the look and feel of your Movie Wall with CSS variables and styling options.

## 🌈 Color Scheme

### CSS Custom Properties

All colors are defined as CSS variables in `index.html`:

```css
:root {
  /* Desktop Gradients */
  --desktop-1: #ffd6ea;      /* Pink */
  --desktop-2: #d9d9ff;      /* Lavender */
  --desktop-3: #c8f1ff;      /* Sky Blue */
  
  /* Window Chrome */
  --win-face:  #c0c0c0;       /* Silver */
  --win-face-2: #dcdcdc;     /* Light Gray */
  --win-shadow: #404040;     /* Dark Gray */
  --win-mid:  #808080;        /* Medium Gray */
  --win-hi: #ffffff;         /* White */
  
  /* Accent Colors */
  --accent-a: #7c6cff;       /* Purple */
  --accent-b:  #ff5aa6;       /* Pink */
  --accent-c:  #3aa7ff;       /* Blue */
  
  /* Text */
  --ink: #000;               /* Black */
  
  /* Sticker Colors */
  --sticker-yellow: #fff3b0;
  --sticker-pink: #ffd1e8;
  --sticker-blue: #cfe9ff;
}
```

## 🎭 Pre-made Color Themes

### Theme 1: Ocean Breeze

```css
:root {
  --desktop-1: #c8f1ff;
  --desktop-2: #b3e5fc;
  --desktop-3: #81d4fa;
  --accent-a: #0288d1;
  --accent-b: #00acc1;
  --accent-c: #00bcd4;
}
```

### Theme 2: Sunset Vibes

```css
:root {
  --desktop-1: #ffe4b5;
  --desktop-2: #ffcccb;
  --desktop-3: #ffd1dc;
  --accent-a:  #ff6b6b;
  --accent-b: #ff8c42;
  --accent-c:  #ffd93d;
}
```

### Theme 3: Forest Dream

```css
:root {
  --desktop-1: #d4f1d4;
  --desktop-2: #c8e6c9;
  --desktop-3: #b2dfdb;
  --accent-a: #4caf50;
  --accent-b: #66bb6a;
  --accent-c: #26a69a;
}
```

### Theme 4: Midnight Purple

```css
:root {
  --desktop-1: #e1bee7;
  --desktop-2: #ce93d8;
  --desktop-3: #ba68c8;
  --accent-a: #9c27b0;
  --accent-b: #ab47bc;
  --accent-c: #8e24aa;
}
```

## 📐 Layout Customization

### Grid Configuration

Adjust the poster grid in `.wall` class:

```css
.wall {
  /* Number of columns */
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  
  /* Spacing between posters */
  gap: 28px;
  
  /* Padding around grid */
  padding: 28px;
  
  /* Maximum width */
  max-width:  1200px;
}
```

### More Columns (Smaller Posters)

```css
grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
gap: 20px;
```

### Fewer Columns (Larger Posters)

```css
grid-template-columns: repeat(auto-fill, minmax(240px, 1fr));
gap: 35px;
```

## 🖼️ Poster Effects

### Hover Zoom

Adjust the zoom intensity:

```css
.poster:hover img {
  transform: scale(1.06);  /* Change to 1.1 for more zoom */
}
```

### Disable Hover Effects

```css
.poster:hover img {
  transform: none;
}

. poster:hover {
  outline: none;
  box-shadow: 0 10px 18px rgba(0,0,0,0.26);
}
```

### Border Radius

Make posters more rounded:

```css
.poster {
  border-radius: 12px;  /* Default is 3px */
}
```

## 💫 Visual Effects

### CRT Scanlines

Adjust or disable scanlines:

```css
/* Stronger scanlines */
body:: before {
  opacity: 0.25;  /* Default is 0.10 */
}

/* Disable scanlines */
body::before {
  display: none;
}
```

### Window Shadow

Adjust window depth:

```css
.window {
  box-shadow: 0 30px 50px rgba(0,0,0,0.5);  /* Stronger shadow */
}
```

## 🔤 Typography

### Change Font

```css
body {
  font-family: 'Comic Sans MS', 'Tahoma', sans-serif;
}
```

### Title Bar Font

```css
.titlebar {
  font-weight: 700;
  letter-spacing: 1. 2px;  /* Default is 0.8px */
  font-size: 14px;
}
```

### Poster Title Font

```css
.title {
  font-size: 13px;  /* Default is 12px */
  font-weight:  700;
  letter-spacing: 0.5px;
}
```

## 🎪 Animation Speed

### Transition Duration

```css
.poster img {
  transition: transform . 4s ease;  /* Default is . 2s */
}
```

### Disable All Animations

```css
* {
  transition: none !important;
  animation: none !important;
}
```

## 📱 Responsive Design

### Mobile Adjustments

```css
@media (max-width: 768px) {
  .wall {
    grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
    gap: 15px;
    padding: 15px;
  }
  
  .window {
    border-radius: 0;
  }
}
```

## 🌟 Custom Title Bar Gradient

```css
.titlebar {
  background: linear-gradient(90deg, #ff6b6b, #feca57, #48dbfb);
}
```

## 💡 Quick Tips

1. **Test Changes**: Make one change at a time
2. **Browser Cache**: Hard refresh (Ctrl+Shift+R) to see changes
3. **Backup**: Save original styles before major changes
4. **DevTools**: Use browser DevTools to preview changes live
5. **Accessibility**: Maintain sufficient color contrast

## 📚 Advanced Customization

For advanced styling techniques, see **[Advanced Features](Advanced-Features)**.

---

[← Adding Movies](Adding-Movies) | [Next: API Reference →](API-Reference)