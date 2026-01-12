
# React + Vite + Tailwind CSS Template

A clean, minimal, and production-ready template for building modern React applications with Vite and Tailwind CSS v3.

## ✨ Features

- ⚡️ **Vite** - Lightning fast HMR and build times
- ⚛️ **React 18** - Latest React with modern features
- 🎨 **Tailwind CSS v3** - Utility-first CSS framework
- 📦 **ESLint** - Code linting and quality checks
- 🚀 **Ready to Deploy** - Optimized build configuration
- 🔥 **Hot Module Replacement** - Instant feedback during development

## 🚀 Quick Start

### Prerequisites

- Node.js 16+ 
- npm or yarn or pnpm

### Installation

1. **Use this template**
   - Click the "Use this template" button at the top of this repository
   - Or clone it directly:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   cd YOUR_REPO_NAME
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   - Navigate to `http://localhost:5173`
   - Start building! 🎉

## 📜 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with HMR |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint to check code quality |

## 📁 Project Structure

```
├── public/              # Static assets
├── src/
│   ├── App.jsx         # Main App component
│   ├── main.jsx        # Entry point
│   └── index.css       # Global styles with Tailwind directives
├── index.html          # HTML template
├── tailwind.config.js  # Tailwind configuration
├── vite.config.js      # Vite configuration
└── package.json        # Dependencies and scripts
```

## 🎨 Tailwind CSS Configuration

The template comes with a basic Tailwind configuration. Customize it in `tailwind.config.js`:

```js
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {
      // Add your custom theme extensions here
      colors: {
        // custom colors
      },
      fontFamily: {
        // custom fonts
      },
    },
  },
  plugins: [],
}
```

## 🔧 Customization

### Add React Router

```bash
npm install react-router-dom
```

### Add Icons (Lucide React)

```bash
npm install lucide-react
```

### Add Form Handling

```bash
npm install react-hook-form
```

### Add State Management

```bash
# Zustand (recommended for simplicity)
npm install zustand

# Or Redux Toolkit
npm install @reduxjs/toolkit react-redux
```

## 🌐 Deployment

### Deploy to Vercel

```bash
npm install -g vercel
vercel
```

### Deploy to Netlify

```bash
npm run build
# Drag and drop the 'dist' folder to Netlify
```

### Deploy to GitHub Pages

1. Install gh-pages:
   ```bash
   npm install -D gh-pages
   ```

2. Add to `package.json`:
   ```json
   {
     "homepage": "https://YOUR_USERNAME.github.io/YOUR_REPO_NAME",
     "scripts": {
       "predeploy": "npm run build",
       "deploy": "gh-pages -d dist"
     }
   }
   ```

3. Update `vite.config.js`:
   ```js
   export default {
     base: '/YOUR_REPO_NAME/',
   }
   ```

4. Deploy:
   ```bash
   npm run deploy
   ```

## 💡 Tips

- **VSCode Extensions**: Install Tailwind CSS IntelliSense and ESLint extensions for better DX
- **Format on Save**: Enable format on save in your editor
- **Component Organization**: Create a `components` folder in `src` for reusable components
- **Use Tailwind Plugins**: Explore Tailwind plugins for forms, typography, etc.

## 📝 Why Tailwind v3?

This template uses Tailwind CSS v3 instead of v4 because:
- ✅ Stable and battle-tested
- ✅ Full compatibility with Vite and React
- ✅ Extensive plugin ecosystem
- ✅ Better documentation and community support

Tailwind v4 is still in beta and may have compatibility issues with certain build tools.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME/issues).

## 📄 License

This project is [MIT](LICENSE) licensed.

## 🙏 Acknowledgments

- [Vite](https://vitejs.dev/)
- [React](https://react.dev/)
- [Tailwind CSS](https://tailwindcss.com/)

---

**Happy Coding!** 🚀

If you find this template helpful, please give it a ⭐️
