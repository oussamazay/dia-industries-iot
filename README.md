# Dia Industries IoT - Official Website

A premium modern website for Dia Industries IoT, built with React, Vite, TypeScript, and TailwindCSS. Deployed on Cloudflare Pages.

## 🚀 Features

- **Modern UI/UX**: Premium design with smooth animations using Framer Motion
- **Responsive**: Fully responsive design for all devices
- **Performance**: Optimized for speed with Vite build tool
- **SEO Ready**: Meta tags and semantic HTML for search engines
- **Cloudflare Pages**: Serverless deployment with global CDN

## 📦 Tech Stack

- **Frontend Framework**: React 18
- **Build Tool**: Vite
- **Language**: TypeScript
- **Styling**: TailwindCSS
- **Animations**: Framer Motion
- **Icons**: Lucide React
- **Routing**: React Router v6
- **Deployment**: Cloudflare Pages

## 🛠️ Development

### Prerequisites

- Node.js 18+ 
- npm or yarn

### Installation

1. Clone the repository:
```bash
cd dia-industries-iot
```

2. Install dependencies:
```bash
npm install
```

3. Start development server:
```bash
npm run dev
```

The app will be available at `http://localhost:3000`

### Build for Production

```bash
npm run build
```

The production build will be in the `dist` folder.

### Preview Production Build

```bash
npm run preview
```

## 🌐 Deployment to Cloudflare Pages

### Method 1: Direct GitHub Integration (Recommended)

1. Push your code to GitHub

2. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/)

3. Navigate to **Pages** → **Create a project**

4. Connect your GitHub repository

5. Configure build settings:
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
   - **Root directory**: `.`

6. Click **Deploy**

### Method 2: Direct Upload with Wrangler CLI

1. Install Wrangler CLI:
```bash
npm install -g wrangler
```

2. Login to Cloudflare:
```bash
wrangler login
```

3. Deploy to Cloudflare Pages:
```bash
wrangler pages deploy dist --project-name=dia-industries-iot
```

### Method 3: Manual Upload

1. Build the project:
```bash
npm run build
```

2. In Cloudflare Dashboard:
   - Go to **Pages** → **Create a project**
   - Choose **Direct Upload**
   - Upload the `dist` folder

## 📁 Project Structure

```
dia-industries-iot/
├── src/
│   ├── components/       # Reusable components (Navbar, Footer)
│   ├── pages/           # Page components
│   ├── sections/        # Page sections
│   ├── styles/          # Global styles
│   ├── App.tsx          # Main app component
│   └── main.tsx         # Entry point
├── public/              # Static assets
├── index.html           # HTML template
├── tailwind.config.js   # Tailwind configuration
├── vite.config.js       # Vite configuration
├── tsconfig.json        # TypeScript configuration
└── package.json         # Dependencies
```

## 🎨 Customization

### Colors

Edit `tailwind.config.js` to customize the color palette:

```js
theme: {
  extend: {
    colors: {
      primary: { /* ... */ },
      accent: { /* ... */ },
      dark: { /* ... */ },
    }
  }
}
```

### Content

All content is in the section components under `src/sections/`. Edit these files to update content.

## 📱 Sections

1. **Hero**: Landing section with animated stats
2. **Resource Crisis**: Problem statement
3. **Products**: 4 product showcases (SEN, SWD, Retail Guard, Robotics)
4. **Technical Core**: Technology architecture
5. **Market Fit & ROI**: Business model and ROI
6. **Why Invest**: Investment highlights
7. **Next Step**: Vision and call-to-action

## 🔧 Environment Variables

Create a `.env` file for environment-specific variables:

```env
VITE_API_URL=your-api-url
VITE_ANALYTICS_ID=your-analytics-id
```

## 📄 License

Copyright © 2024 Dia Industries IoT. All rights reserved.

## 📞 Contact

- **Website**: diaindustriesiot.com
- **Phone**: +216 23 486 874
- **Location**: Tunisia, MENA Region

---

Built with ❤️ for the Future of Industrial Autonomy
