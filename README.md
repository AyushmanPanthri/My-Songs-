# 🔒 Cyber Portfolio - Security & Tech

A modern, interactive portfolio website with a cybersecurity theme featuring Matrix-style animations, glitch effects, and neon aesthetics.

## ✨ Features

- **Matrix Rain Background** - Animated falling characters effect
- **Glitch Effects** - Cyberpunk-style text glitching animations
- **Terminal-Style Hero** - Command-line inspired hero section
- **Typing Animations** - Dynamic text typing effects
- **Smooth Scrolling** - Seamless section navigation
- **Interactive Skills** - Animated skill bars with hover effects
- **Animated Statistics** - Counter animations for achievements
- **Contact Form** - Functional contact form with cyber effects
- **Responsive Design** - Mobile-friendly and adaptive layout
- **Easter Egg** - Hidden Konami code feature 🎮
- **Scan Line Effect** - CRT monitor-style scan line animation

## 🚀 Quick Start

1. **Open the portfolio:**
   - Simply open `index.html` in your web browser
   - Or use a local server for best results:
     ```bash
     # Using Python
     python -m http.server 8000
     
     # Using Node.js
     npx serve
     ```

2. **View in browser:**
   - Navigate to `http://localhost:8000` (or your chosen port)
   - Enjoy the cyber experience!

## 🎨 Customization

### Personal Information

Edit `index.html` to update:

1. **Name/Title** (Line 34, 38):
   ```html
   <h1 class="glitch" data-text="YOUR NAME">
       <span id="typed-name">YOUR NAME</span>
   </h1>
   <span id="typed-tagline">Your Tagline | Your Role | Your Specialty</span>
   ```

2. **About Section** (Lines 63-71):
   - Update the bio text in the `<p class="cyber-text">` elements

3. **Statistics** (Lines 75-85):
   - Change `data-target` values for your achievements
   - Modify the labels to match your stats

4. **Skills** (Lines 96-143):
   - Update skill names, icons, and progress percentages
   - Change `data-progress` values (0-100)

5. **Tools** (Lines 149-160):
   - Replace tool names with your tech stack

6. **Contact Details** (Lines 175-197):
   - Update email, LinkedIn, GitHub, Twitter links
   - Add your actual social media profiles

### Colors

Edit `style.css` (Lines 7-15) to change the color scheme:

```css
:root {
    --primary-color: #00ff41;      /* Main green */
    --secondary-color: #00d4ff;    /* Cyan blue */
    --accent-color: #ff00ff;       /* Magenta */
    --bg-dark: #0a0e27;            /* Dark background */
    --bg-darker: #050811;          /* Darker background */
}
```

### Animations

Adjust animation speeds in `script.js`:

- **Matrix speed** (Line 37): Change interval value (default: 35ms)
- **Typing speed** (Lines 66, 72): Adjust the speed parameter
- **Glitch frequency** (Line 221): Change interval value (default: 5000ms)

## 📁 File Structure

```
portfolio/
│
├── index.html          # Main HTML structure
├── style.css           # Styling and animations
├── script.js           # Interactive features
└── README.md          # This file
```

## 🎯 Sections Overview

1. **Hero/Home** - Terminal-style introduction with typing effect
2. **About** - Personal bio and statistics
3. **Skills** - Skill cards with animated progress bars
4. **Contact** - Contact form and social media links
5. **Footer** - Copyright and tagline

## 🎮 Easter Egg

Try the Konami code on the website:
```
↑ ↑ ↓ ↓ ← → ← → B A
```

## 🔧 Technologies Used

- **HTML5** - Structure
- **CSS3** - Styling with animations
- **JavaScript (Vanilla)** - Interactivity
- **Canvas API** - Matrix background effect

## 📱 Responsive Breakpoints

- Desktop: > 768px
- Mobile: ≤ 768px

## 🌟 Key Effects

### 1. Matrix Background
Constantly falling characters in the background, similar to The Matrix movie.

### 2. Glitch Text
Cyberpunk-style text corruption effect on titles and headings.

### 3. Terminal Window
Command-line styled hero section with authentic terminal aesthetics.

### 4. Neon Glow
Box shadows and text shadows create neon-like glowing effects.

### 5. Scan Line
Horizontal line that continuously scans down the page like a CRT monitor.

## 💡 Tips

- **Performance**: The Matrix effect is GPU-accelerated but may be intensive on older devices
- **Customization**: All colors use CSS variables for easy theming
- **Form**: The contact form currently logs to console - integrate with a backend service
- **Images**: Add profile pictures or project screenshots as needed
- **Sections**: Feel free to add Projects, Experience, or Certifications sections

## 🚀 Deployment

Deploy to any static hosting service:

- **GitHub Pages**: Push to a repository and enable GitHub Pages
- **Netlify**: Drag and drop the folder
- **Vercel**: Connect your repository
- **Cloudflare Pages**: Deploy via Git

## 📄 License

Free to use and modify for personal or commercial projects.

## 🤝 Support

For issues or questions:
1. Check browser console for errors (F12)
2. Ensure all three files are in the same directory
3. Use a modern browser (Chrome, Firefox, Safari, Edge)

---

**Built with 💚 and lots of 0s & 1s**

*[ STAY SECURE. STAY VIGILANT. ]*
