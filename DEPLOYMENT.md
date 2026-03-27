# 🚀 Quick Deployment Guide for Cloudflare Pages

## Option 1: GitHub Integration (Recommended - 5 minutes)

### Step 1: Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit - Dia Industries IoT website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/dia-industries-iot.git
git push -u origin main
```

### Step 2: Deploy on Cloudflare Pages
1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. Click **Pages** in the left sidebar
3. Click **Create a project**
4. Choose **Connect to Git**
5. Select your repository: `dia-industries-iot`
6. Configure build settings:
   - **Production branch**: `main`
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
7. Click **Save and Deploy**

✅ **Done!** Your site will be live at `https://dia-industries-iot.pages.dev`

---

## Option 2: Direct Upload (No Git - 2 minutes)

### Step 1: Build the project
```bash
npm run build
```

### Step 2: Upload to Cloudflare
1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. Click **Pages** → **Create a project**
3. Choose **Direct Upload**
4. Drag and drop the `dist` folder
5. Click **Deploy**

✅ **Done!**

---

## Option 3: Using Wrangler CLI (For developers)

### Step 1: Install Wrangler
```bash
npm install -g wrangler
```

### Step 2: Login to Cloudflare
```bash
wrangler login
```

### Step 3: Deploy
```bash
npm run build
wrangler pages deploy dist --project-name=dia-industries-iot
```

✅ **Done!**

---

## 🌐 Custom Domain Setup

After deployment:

1. Go to your Cloudflare Pages project
2. Click **Custom domains** tab
3. Click **Add custom domain**
4. Enter your domain: `diaindustriesiot.com`
5. Follow the DNS configuration steps
6. Wait for SSL certificate (usually 5-10 minutes)

---

## ⚙️ Environment Variables (If needed)

Add environment variables in Cloudflare Dashboard:
1. Go to your Pages project
2. Click **Settings** → **Environment variables**
3. Click **Add variable**
4. Add your variables (e.g., API URLs, analytics IDs)
5. Redeploy to apply changes

---

## 📊 Monitoring Your Site

- **Analytics**: Cloudflare Web Analytics is automatically enabled
- **Deployments**: View all deployments in the **Deployments** tab
- **Logs**: Check build logs for any issues

---

## 🔧 Useful Commands

```bash
# Development
npm run dev          # Start local dev server (http://localhost:3000)

# Build & Preview
npm run build        # Build for production
npm run preview      # Preview production build locally

# Deployment
wrangler pages deploy dist  # Deploy to Cloudflare Pages
```

---

## 🎯 Next Steps

1. **Add Google Analytics** (optional):
   - Create `src/components/Analytics.tsx`
   - Add your tracking ID

2. **Add Meta Tags** for SEO:
   - Already configured in `index.html`
   - Customize per-page meta tags as needed

3. **Set up Email Notifications**:
   - In Cloudflare Pages settings
   - Get notified on each deployment

4. **Enable Preview Deployments**:
   - For pull requests
   - Test changes before merging

---

## 🆘 Troubleshooting

### Build fails
- Check Node.js version (should be 18+)
- Run `npm install` and try again
- Check build logs in Cloudflare dashboard

### Site not loading
- Clear browser cache
- Check Cloudflare deployment logs
- Verify build output directory is `dist`

### CSS not loading
- Ensure `npm run build` completes successfully
- Check if Tailwind config is correct
- Verify CSS imports in `main.tsx`

---

## 📞 Support

For issues:
- Cloudflare Pages Docs: https://developers.cloudflare.com/pages/
- Vite Docs: https://vitejs.dev/
- React Docs: https://react.dev/

---

**Congratulations! 🎉 Your Dia Industries IoT website is now live!**
