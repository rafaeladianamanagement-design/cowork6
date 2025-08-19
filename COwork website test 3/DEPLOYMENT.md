# 🚀 Vercel Deployment Guide

## ✅ **Vercel Settings (Correct Configuration)**

Your Vercel settings should be:

- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Root Directory**: `/` (where package.json is)
- **Install Command**: `npm install` (auto-detected)

## 📋 **Deployment Steps**

### Option 1: Drag & Drop (Easiest)
1. Go to [vercel.com](https://vercel.com)
2. Sign up/Login with your account
3. Click "New Project"
4. Drag and drop the entire project folder
5. Vercel will automatically detect the settings
6. Click "Deploy"

### Option 2: Git Integration
1. Push your code to GitHub
2. Connect your GitHub account to Vercel
3. Import the repository
4. Vercel will auto-deploy on every push

### Option 3: Vercel CLI
```bash
npm i -g vercel
vercel login
vercel
```

## 🔧 **Project Structure for Vercel**

```
sintra-cowork-website/
├── index.html          # Main website
├── styles.css          # CSS styles
├── script.js           # JavaScript
├── package.json        # Dependencies & scripts
├── vite.config.js      # Vite configuration
├── vercel.json         # Vercel configuration
└── README.md           # Documentation
```

## ⚙️ **Build Process**

1. **Install**: `npm install` (installs Vite)
2. **Build**: `npm run build` (creates dist folder)
3. **Output**: Files in `dist/` directory
4. **Deploy**: Vercel serves the dist folder

## 🎯 **Expected Build Output**

After `npm run build`, you should see:
```
dist/
├── index.html
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
└── _vercel.json
```

## 🚨 **Troubleshooting**

### Build Fails
- Ensure Node.js is installed (v16+)
- Check if `package.json` is in root directory
- Verify all files are committed

### 404 Errors
- Check if `vercel.json` routing is correct
- Ensure `index.html` is in the root of dist folder

### Assets Not Loading
- Verify `base: '/'` in vite.config.js
- Check asset paths in built files

## 🌐 **Post-Deployment**

- Your site will be available at: `https://your-project.vercel.app`
- Custom domain can be added in Vercel dashboard
- Automatic deployments on every Git push

## 📱 **Performance**

- Vercel automatically optimizes assets
- CDN distribution worldwide
- Automatic HTTPS
- Edge caching for fast loading

---

**Your Sintra CoWork website will be live in minutes! 🎉**
