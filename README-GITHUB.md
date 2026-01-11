# Snus O'Clock - GitHub Pages Deployment

## Quick Setup for GitHub Pages

### 1. Create GitHub Repository
1. Go to https://github.com/new
2. Repository name: `snusoclock`
3. Make it Public
4. Don't initialize with README (we have files already)

### 2. Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/snusoclock.git
git push -u origin main
```

### 3. Enable GitHub Pages
1. Go to your repository on GitHub
2. Click Settings → Pages
3. Source: Deploy from a branch
4. Branch: main
5. Folder: / (root)
6. Click Save

### 4. Your Site Will Be Live At
`https://YOUR_USERNAME.github.io/snusoclock`

## Email Setup (Important!)

GitHub Pages is static, so we need a different email solution:

### Option 1: Formspree (Easiest)
1. Sign up at https://formspree.io
2. Create a new form
3. Get your form endpoint URL
4. Replace the API call in `index.html` with the Formspree URL

### Option 2: Netlify Functions (Keep Current API)
1. Keep the Netlify functions
2. Use GitHub for the frontend
3. API calls go to Netlify functions

### Option 3: Resend (Recommended)
1. Sign up at https://resend.com
2. Get API key
3. Use a serverless function on Vercel/Railway

## Files to Keep
- `index.html` - Your frontend
- `README-GITHUB.md` - This file
- `.gitignore` - Git ignore file

## Files to Remove (Optional)
- `src/` - Next.js files (not needed)
- `package.json` - Node dependencies (not needed)
- `netlify/` - Netlify specific files
- `vercel.json` - Vercel specific files

## Testing
1. Once deployed, test the full shopping flow
2. Check emails are being sent
3. Test on mobile devices

## Custom Domain (Later)
1. Buy domain from any registrar
2. Add CNAME record in GitHub Pages settings
3. Update DNS at your domain registrar

That's it! Your snus shop will be live on GitHub Pages.
