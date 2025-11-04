# Deployment Guide

Complete guide for deploying the OneBite Pizza application to various hosting platforms.

## Table of Contents

1. [Pre-Deployment Checklist](#pre-deployment-checklist)
2. [Build Configuration](#build-configuration)
3. [Deployment Platforms](#deployment-platforms)
   - [Vercel](#vercel)
   - [Netlify](#netlify)
   - [GitHub Pages](#github-pages)
   - [AWS S3 + CloudFront](#aws-s3--cloudfront)
   - [Docker](#docker)
   - [Custom VPS](#custom-vps)
4. [Environment Variables](#environment-variables)
5. [Performance Optimization](#performance-optimization)
6. [Post-Deployment](#post-deployment)
7. [Troubleshooting](#troubleshooting)

---

## Pre-Deployment Checklist

Before deploying, ensure:

- [ ] All features are tested locally
- [ ] Build runs successfully: `npm run build`
- [ ] No console errors or warnings
- [ ] ESLint passes: `npm run lint`
- [ ] Images are optimized (compressed, WebP format preferred)
- [ ] Environment variables are configured
- [ ] API endpoints point to production URLs
- [ ] Error boundaries are implemented
- [ ] Analytics/monitoring tools are set up
- [ ] SEO meta tags are added
- [ ] Favicon and app icons are in place
- [ ] robots.txt and sitemap.xml are created
- [ ] .gitignore excludes sensitive files

---

## Build Configuration

### Update package.json

Add deployment-specific scripts:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint .",
    "predeploy": "npm run build",
    "deploy": "npm run build"
  }
}
```

### Update vite.config.js

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
  
  // Base path for deployment
  base: process.env.VITE_BASE_PATH || '/',
  
  // Build options
  build: {
    outDir: 'dist',
    assetsDir: 'assets',
    sourcemap: false, // Set to true for debugging
    minify: 'terser',
    terserOptions: {
      compress: {
        drop_console: true, // Remove console.logs in production
      },
    },
    rollupOptions: {
      output: {
        manualChunks: {
          'react-vendor': ['react', 'react-dom', 'react-router-dom'],
          'motion': ['motion'],
          'icons': ['react-icons'],
        },
      },
    },
  },
  
  // Preview server
  preview: {
    port: 4173,
    strictPort: true,
  },
})
```

### Update index.html

Add meta tags for SEO and social sharing:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    
    <!-- SEO Meta Tags -->
    <title>OneBite Pizza - Fresh Pizza Delivered to Your Door</title>
    <meta name="description" content="Order delicious pizzas online from OneBite Pizza. Fast delivery, fresh ingredients, and amazing taste. Order now!" />
    <meta name="keywords" content="pizza, pizza delivery, online pizza order, fresh pizza" />
    <meta name="author" content="OneBite Pizza" />
    
    <!-- Open Graph / Facebook -->
    <meta property="og:type" content="website" />
    <meta property="og:url" content="https://onebitepizza.com/" />
    <meta property="og:title" content="OneBite Pizza - Fresh Pizza Delivered" />
    <meta property="og:description" content="Order delicious pizzas online with fast delivery" />
    <meta property="og:image" content="https://onebitepizza.com/og-image.png" />
    
    <!-- Twitter -->
    <meta property="twitter:card" content="summary_large_image" />
    <meta property="twitter:url" content="https://onebitepizza.com/" />
    <meta property="twitter:title" content="OneBite Pizza" />
    <meta property="twitter:description" content="Order delicious pizzas online" />
    <meta property="twitter:image" content="https://onebitepizza.com/twitter-image.png" />
    
    <!-- Favicon -->
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <link rel="apple-touch-icon" sizes="180x180" href="/apple-touch-icon.png" />
    
    <!-- Fonts (if using custom fonts) -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

---

## Deployment Platforms

### Vercel

**Best for**: Quick deployments, automatic CI/CD, excellent DX

#### Method 1: Vercel CLI

1. **Install Vercel CLI**:
   ```bash
   npm i -g vercel
   ```

2. **Login**:
   ```bash
   vercel login
   ```

3. **Deploy**:
   ```bash
   vercel
   ```

4. **Production deployment**:
   ```bash
   vercel --prod
   ```

#### Method 2: GitHub Integration

1. Go to [vercel.com](https://vercel.com)
2. Sign up/login with GitHub
3. Click "New Project"
4. Import your repository
5. Configure:
   - Framework Preset: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
6. Add environment variables
7. Click "Deploy"

#### vercel.json Configuration

Create `vercel.json` in project root:

```json
{
  "version": 2,
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "framework": "vite",
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ],
  "headers": [
    {
      "source": "/assets/(.*)",
      "headers": [
        {
          "key": "Cache-Control",
          "value": "public, max-age=31536000, immutable"
        }
      ]
    }
  ]
}
```

#### Custom Domain

1. Go to project settings
2. Navigate to "Domains"
3. Add your domain
4. Update DNS records as instructed
5. SSL automatically provisioned

---

### Netlify

**Best for**: Easy setup, great for static sites, forms support

#### Method 1: Drag and Drop

1. Run `npm run build`
2. Go to [netlify.com](https://netlify.com)
3. Drag `dist` folder to Netlify drop zone
4. Site deployed!

#### Method 2: GitHub Integration

1. Go to [netlify.com](https://netlify.com)
2. Click "New site from Git"
3. Connect GitHub
4. Select repository
5. Configure:
   - Build command: `npm run build`
   - Publish directory: `dist`
6. Add environment variables
7. Click "Deploy site"

#### Method 3: Netlify CLI

1. **Install CLI**:
   ```bash
   npm i -g netlify-cli
   ```

2. **Login**:
   ```bash
   netlify login
   ```

3. **Initialize**:
   ```bash
   netlify init
   ```

4. **Deploy**:
   ```bash
   netlify deploy --prod
   ```

#### netlify.toml Configuration

Create `netlify.toml` in project root:

```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200

[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"

[[headers]]
  for = "/*.js"
  [headers.values]
    Content-Type = "text/javascript; charset=utf-8"

[[headers]]
  for = "/*.css"
  [headers.values]
    Content-Type = "text/css; charset=utf-8"
```

#### Environment Variables

1. Go to Site Settings → Build & deploy → Environment
2. Add variables:
   ```
   VITE_API_URL=https://api.production.com
   VITE_BASE_PATH=/
   ```

---

### GitHub Pages

**Best for**: Free hosting, simple projects, open source

#### Setup

1. **Install gh-pages**:
   ```bash
   npm install -D gh-pages
   ```

2. **Update package.json**:
   ```json
   {
     "scripts": {
       "predeploy": "npm run build",
       "deploy": "gh-pages -d dist"
     },
     "homepage": "https://yourusername.github.io/repository-name"
   }
   ```

3. **Update vite.config.js**:
   ```javascript
   export default defineConfig({
     base: '/repository-name/', // Match your repo name
     // ... rest of config
   })
   ```

4. **Deploy**:
   ```bash
   npm run deploy
   ```

5. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Source: Deploy from branch
   - Branch: gh-pages
   - Folder: / (root)

#### Custom Domain

1. Add `CNAME` file to `public/` folder:
   ```
   yourdomain.com
   ```

2. Update DNS records:
   ```
   Type: A
   Name: @
   Value: 185.199.108.153
          185.199.109.153
          185.199.110.153
          185.199.111.153

   Type: CNAME
   Name: www
   Value: yourusername.github.io
   ```

3. In GitHub Pages settings, add custom domain

---

### AWS S3 + CloudFront

**Best for**: Scalability, control, AWS ecosystem integration

#### Step 1: Create S3 Bucket

```bash
# Create bucket
aws s3 mb s3://onebitepizza.com

# Enable static website hosting
aws s3 website s3://onebitepizza.com --index-document index.html --error-document index.html

# Update bucket policy
aws s3api put-bucket-policy --bucket onebitepizza.com --policy file://bucket-policy.json
```

**bucket-policy.json**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::onebitepizza.com/*"
    }
  ]
}
```

#### Step 2: Build and Upload

```bash
# Build
npm run build

# Upload to S3
aws s3 sync dist/ s3://onebitepizza.com --delete
```

#### Step 3: Create CloudFront Distribution

```bash
aws cloudfront create-distribution --origin-domain-name onebitepizza.com.s3-website-us-east-1.amazonaws.com
```

Or use AWS Console:
1. Go to CloudFront
2. Create Distribution
3. Origin Domain: Your S3 bucket
4. Default Root Object: index.html
5. Error Pages: Custom Error Response
   - HTTP Error Code: 403, 404
   - Customize Error Response: Yes
   - Response Page Path: /index.html
   - HTTP Response Code: 200

#### Step 4: Deployment Script

Create `scripts/deploy-aws.sh`:

```bash
#!/bin/bash

# Build
npm run build

# Upload to S3
aws s3 sync dist/ s3://onebitepizza.com --delete

# Invalidate CloudFront cache
aws cloudfront create-invalidation --distribution-id YOUR_DISTRIBUTION_ID --paths "/*"

echo "✅ Deployment complete!"
```

Make executable:
```bash
chmod +x scripts/deploy-aws.sh
```

Deploy:
```bash
./scripts/deploy-aws.sh
```

---

### Docker

**Best for**: Containerized deployments, microservices, Kubernetes

#### Dockerfile

Create `Dockerfile`:

```dockerfile
# Build stage
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy source code
COPY . .

# Build app
RUN npm run build

# Production stage
FROM nginx:alpine

# Copy built files
COPY --from=builder /app/dist /usr/share/nginx/html

# Copy nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Expose port
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```

#### nginx.conf

Create `nginx.conf`:

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

    # SPA routing
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
}
```

#### .dockerignore

Create `.dockerignore`:

```
node_modules
dist
.git
.env
*.log
```

#### Build and Run

```bash
# Build image
docker build -t onebitepizza:latest .

# Run container
docker run -d -p 8080:80 onebitepizza:latest

# Access at http://localhost:8080
```

#### Docker Compose

Create `docker-compose.yml`:

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8080:80"
    environment:
      - NODE_ENV=production
    restart: unless-stopped
```

Run:
```bash
docker-compose up -d
```

---

### Custom VPS

**Best for**: Full control, custom configurations

#### Prerequisites

- Ubuntu 20.04+ or similar
- Node.js 18+
- Nginx
- PM2 (for Node.js process management)
- SSL certificate (Let's Encrypt)

#### Step 1: Server Setup

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Install Nginx
sudo apt install -y nginx

# Install PM2
sudo npm install -g pm2

# Install Certbot (for SSL)
sudo apt install -y certbot python3-certbot-nginx
```

#### Step 2: Deploy Application

```bash
# Clone repository
cd /var/www
sudo git clone https://github.com/yourusername/pizza-web.git
cd pizza-web

# Install dependencies
sudo npm install

# Build
sudo npm run build
```

#### Step 3: Configure Nginx

Create `/etc/nginx/sites-available/onebitepizza`:

```nginx
server {
    listen 80;
    server_name onebitepizza.com www.onebitepizza.com;

    root /var/www/pizza-web/dist;
    index index.html;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/json application/xml+rss application/rss+xml font/truetype font/opentype application/vnd.ms-fontobject image/svg+xml;

    # SPA routing
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
        access_log off;
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;
}
```

Enable site:
```bash
sudo ln -s /etc/nginx/sites-available/onebitepizza /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

#### Step 4: SSL Certificate

```bash
sudo certbot --nginx -d onebitepizza.com -d www.onebitepizza.com
```

#### Step 5: Auto-Deployment Script

Create `/var/www/pizza-web/deploy.sh`:

```bash
#!/bin/bash

cd /var/www/pizza-web

# Pull latest code
git pull origin main

# Install dependencies
npm install

# Build
npm run build

# Reload Nginx
sudo systemctl reload nginx

echo "✅ Deployment complete!"
```

Make executable:
```bash
chmod +x deploy.sh
```

#### Step 6: GitHub Actions for Auto-Deploy

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to VPS

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - name: Deploy to VPS
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.VPS_HOST }}
        username: ${{ secrets.VPS_USERNAME }}
        key: ${{ secrets.VPS_SSH_KEY }}
        script: |
          cd /var/www/pizza-web
          ./deploy.sh
```

Add secrets in GitHub repository settings:
- `VPS_HOST`: Your server IP
- `VPS_USERNAME`: SSH username
- `VPS_SSH_KEY`: Private SSH key

---

## Environment Variables

### Development (.env.development)

```bash
VITE_API_URL=http://localhost:8000/api
VITE_BASE_PATH=/
VITE_ENV=development
```

### Production (.env.production)

```bash
VITE_API_URL=https://api.onebitepizza.com
VITE_BASE_PATH=/
VITE_ENV=production
VITE_GA_TRACKING_ID=UA-XXXXXXXXX-X
```

### Usage in Code

```javascript
const apiUrl = import.meta.env.VITE_API_URL;
const isDev = import.meta.env.DEV;
const isProd = import.meta.env.PROD;
```

---

## Performance Optimization

### 1. Image Optimization

```bash
# Install sharp for image processing
npm install -D vite-plugin-image-optimizer

# Update vite.config.js
import { ViteImageOptimizer } from 'vite-plugin-image-optimizer'

export default defineConfig({
  plugins: [
    react(),
    tailwindcss(),
    ViteImageOptimizer({
      png: { quality: 80 },
      jpeg: { quality: 80 },
      webp: { quality: 80 },
    }),
  ],
})
```

### 2. Code Splitting

Already configured in `vite.config.js` with manual chunks.

### 3. Lazy Loading Routes

```javascript
import { lazy, Suspense } from 'react';

const Home = lazy(() => import('./pages/Home'));
const Offers = lazy(() => import('./pages/Offers'));

<Suspense fallback={<Loading />}>
  <Routes>
    <Route path="/" element={<Home />} />
    <Route path="/offers" element={<Offers />} />
  </Routes>
</Suspense>
```

### 4. Preload Critical Assets

```html
<link rel="preload" href="/images/hero.png" as="image" />
<link rel="preload" href="/assets/main.js" as="script" />
```

### 5. CDN for Static Assets

Use Cloudflare, AWS CloudFront, or similar for faster delivery.

---

## Post-Deployment

### 1. Verify Deployment

- [ ] Site loads correctly
- [ ] All pages accessible
- [ ] Images load properly
- [ ] Forms work
- [ ] API calls succeed
- [ ] Mobile responsive
- [ ] SSL certificate valid

### 2. Test Performance

Use tools:
- [Google PageSpeed Insights](https://pagespeed.web.dev/)
- [GTmetrix](https://gtmetrix.com/)
- [WebPageTest](https://www.webpagetest.org/)

Target scores:
- Performance: 90+
- Accessibility: 90+
- Best Practices: 90+
- SEO: 90+

### 3. Set Up Monitoring

**Error Tracking**: Sentry, Rollbar, or Bugsnag

```bash
npm install @sentry/react
```

```javascript
import * as Sentry from "@sentry/react";

Sentry.init({
  dsn: "your-sentry-dsn",
  environment: import.meta.env.MODE,
});
```

**Analytics**: Google Analytics, Plausible, or Fathom

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_TRACKING_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_TRACKING_ID');
</script>
```

### 4. Set Up Backups

For VPS deployments:
```bash
# Automated daily backups
0 2 * * * /usr/bin/rsync -az /var/www/pizza-web/ /backups/pizza-web-$(date +\%Y\%m\%d)/
```

---

## Troubleshooting

### Issue: Blank Page After Deployment

**Cause**: Incorrect base path or routing issue

**Solution**:
1. Check `vite.config.js` base path
2. Verify redirects/rewrites configuration
3. Check browser console for errors

### Issue: 404 on Refresh

**Cause**: SPA routing not configured on server

**Solution**: Add redirects as shown in platform-specific configurations

### Issue: Environment Variables Not Working

**Cause**: Variables not prefixed with `VITE_`

**Solution**: All Vite env variables must start with `VITE_`

### Issue: Images Not Loading

**Cause**: Incorrect image paths

**Solution**: Use absolute paths starting with `/` (e.g., `/images/pizza.png`)

### Issue: Build Fails

**Solution**:
```bash
# Clear cache and reinstall
rm -rf node_modules dist package-lock.json
npm install
npm run build
```

---

## Rollback Strategy

### Vercel/Netlify

Use deployment history to rollback instantly via dashboard.

### AWS CloudFront

1. Keep previous build as backup
2. Upload old build to S3
3. Invalidate CloudFront cache

### VPS

```bash
# Use git to rollback
cd /var/www/pizza-web
git log --oneline  # Find commit to rollback to
git checkout <commit-hash>
npm install
npm run build
sudo systemctl reload nginx
```

---

**Last Updated**: 2025  
**Version**: 1.0.0

> For additional support, consult platform-specific documentation or contact the development team.
