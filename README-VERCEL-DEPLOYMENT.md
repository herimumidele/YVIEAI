# YVIE AI - Vercel Deployment Guide

## Prerequisites
1. GitHub account
2. Vercel account (free at vercel.com)
3. Database URL (from Neon, Railway, or similar PostgreSQL provider)

## Step 1: Prepare Your Repository

### Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit - YVIE AI Platform"
git branch -M main
git remote add origin YOUR_GITHUB_REPO_URL
git push -u origin main
```

## Step 2: Database Setup
You'll need a PostgreSQL database. Options:

### Option A: Neon (Recommended)
1. Visit neon.tech
2. Create free account
3. Create new project
4. Copy connection string

### Option B: Railway
1. Visit railway.app
2. Create account
3. Deploy PostgreSQL service
4. Copy connection URL

## Step 3: Deploy to Vercel

1. **Connect Repository**
   - Go to vercel.com
   - Click "New Project"
   - Import your GitHub repository

2. **Configure Build Settings**
   - Framework: Other
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`

3. **Set Environment Variables**
   Add these in Vercel dashboard:
   ```
   DATABASE_URL=your_postgresql_connection_string
   NODE_ENV=production
   SESSION_SECRET=your_random_secret_key
   REPL_ID=your_replit_app_id
   REPLIT_DOMAINS=your-vercel-app.vercel.app
   ```

4. **Deploy**
   - Click "Deploy"
   - Wait for build to complete

## Step 4: Database Migration

After deployment, run database migrations:

1. **Install Drizzle CLI locally:**
   ```bash
   npm install -g drizzle-kit
   ```

2. **Push schema to database:**
   ```bash
   DATABASE_URL=your_connection_string drizzle-kit push
   ```

## Step 5: Configure Authentication

1. **Update Replit OAuth Settings**
   - Add your Vercel domain to allowed domains
   - Update redirect URLs

2. **Test Authentication**
   - Visit your deployed app
   - Try logging in with Replit Auth

## File Structure for Vercel

Your project is already configured with:
- `vercel.json` - Vercel configuration
- `api/index.js` - Serverless API functions
- `dist/` - Built frontend files (generated on build)

## Troubleshooting

### Build Fails
- Check build logs in Vercel dashboard
- Ensure all dependencies are in package.json
- Verify environment variables are set

### Database Connection Issues
- Verify DATABASE_URL is correct
- Check if database allows external connections
- Ensure SSL is enabled for production databases

### Authentication Issues
- Confirm REPLIT_DOMAINS includes your Vercel domain
- Check OAuth redirect URLs in Replit settings
- Verify SESSION_SECRET is set

## Custom Domain (Optional)

1. In Vercel dashboard, go to project settings
2. Click "Domains"
3. Add your custom domain
4. Update DNS records as instructed
5. Update REPLIT_DOMAINS environment variable

## Monitoring

- Use Vercel Analytics for traffic insights
- Monitor function logs in Vercel dashboard
- Set up error tracking with services like Sentry

Your YVIE AI platform will be available at:
`https://your-project-name.vercel.app`