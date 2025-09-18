# 🚀 INMAN - Deployment Guide

## Vercel Full-Stack Deployment

This guide will help you deploy the INMAN system (frontend + backend) to Vercel.

### 📋 Prerequisites

1. **Vercel Account**: Sign up at [vercel.com](https://vercel.com)
2. **Git Repository**: Push your code to GitHub/GitLab/Bitbucket
3. **Database**: Set up a cloud database (PlanetScale, Railway, or AWS RDS)

### 🔧 Configuration Files Created

The following files have been configured for Vercel deployment:

- `vercel.json` - Vercel deployment configuration
- `package.json` - Root package.json for build orchestration
- `deployment-env.txt` - Environment variables template
- `backend/package.json` - Backend build script added
- `backend/server.js` - Serverless function compatibility

### 🌐 Step-by-Step Deployment

#### 1. **Connect Repository to Vercel**
1. Go to [vercel.com](https://vercel.com) and sign in
2. Click "New Project"
3. Import your Git repository
4. Vercel will auto-detect the configuration

#### 2. **Configure Environment Variables**
In your Vercel project settings, add these environment variables:

```
DB_HOST=your-production-database-host
DB_PORT=3306
DB_USER=your-production-database-user
DB_PASSWORD=your-production-database-password
DB_NAME=your-production-database-name
NODE_ENV=production
SESSION_SECRET=your-secure-random-session-secret
```

#### 3. **Database Setup**
- **PlanetScale**: Recommended for Vercel integration
- **Railway**: Easy MySQL setup
- **AWS RDS**: For production-scale applications

Import your `base_datos.sql` file to create the database schema.

#### 4. **Deploy**
Vercel will automatically build and deploy when you push to your main branch.

### 🔍 Build Configuration

**Frontend Build**: `npm run build` (outputs to `frontend/dist`)
**Backend**: Serverless functions via `backend/server.js`
**API Routes**: All `/api/*` routes handled by backend

### 🌍 Domain Configuration

After deployment, you can:
1. Use Vercel's default domain
2. Connect a custom domain
3. Set up preview deployments for branches

### 🐛 Troubleshooting

**Common Issues:**
- **CORS Errors**: Update allowed origins in `backend/server.js`
- **Database Connection**: Verify environment variables and database accessibility
- **Build Failures**: Check Vercel build logs

**Environment Variables Check:**
- All DB_* variables must be set
- SESSION_SECRET should be 32+ characters
- NODE_ENV must be "production"

### 📊 Monitoring

- **Vercel Analytics**: Built-in performance monitoring
- **Function Logs**: Check serverless function execution
- **Database Logs**: Monitor connection issues

### 🔒 Security Notes

- Never commit real credentials to version control
- Use environment variables for all sensitive data
- Generate strong SESSION_SECRET for production
- Consider enabling Vercel Authentication for admin access

---

**Need Help?** Check Vercel's documentation or create an issue in your repository.