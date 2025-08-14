# Amplyze Deployment Guide

This guide covers deploying the Amplyze separated architecture with Python FastAPI backend and Next.js frontend.

## Architecture Overview

- **Frontend**: Next.js app deployed on Vercel
- **Backend**: Python FastAPI deployed on Railway
- **Database**: Firebase Firestore
- **Authentication**: Firebase Auth
- **Reverse Proxy**: Nginx (for self-hosted deployments)

## Quick Deploy Options

### Option 1: Cloud Deployment (Recommended)

1. **Backend on Railway**:
   \`\`\`bash
   # Install Railway CLI
   npm install -g @railway/cli
   
   # Login and deploy
   railway login
   cd backend
   railway up
   \`\`\`

2. **Frontend on Vercel**:
   \`\`\`bash
   # Install Vercel CLI
   npm install -g vercel
   
   # Deploy
   vercel --prod
   \`\`\`

### Option 2: Docker Compose (Self-hosted)

\`\`\`bash
# Clone and setup
git clone <repository>
cd amplyze
cp .env.example .env
# Update .env with your Firebase config

# Deploy with Docker
chmod +x scripts/local-deploy.sh
./scripts/local-deploy.sh
\`\`\`

### Option 3: Manual Deployment

1. **Setup Firebase**:
   - Create Firebase project
   - Enable Authentication and Firestore
   - Download service account key
   - Update environment variables

2. **Deploy Backend**:
   \`\`\`bash
   cd backend
   pip install -r requirements.txt
   uvicorn main:app --host 0.0.0.0 --port 8000
   \`\`\`

3. **Deploy Frontend**:
   \`\`\`bash
   npm install
   npm run build
   npm start
   \`\`\`

## Environment Variables

### Frontend (.env.local)
\`\`\`
NEXT_PUBLIC_API_URL=https://your-backend-url
NEXT_PUBLIC_FIREBASE_API_KEY=your-key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
NEXT_PUBLIC_FIREBASE_APP_ID=your-app-id
\`\`\`

### Backend
\`\`\`
FIREBASE_PROJECT_ID=your-project-id
GOOGLE_APPLICATION_CREDENTIALS=./firebase-service-account.json
\`\`\`

## Production Checklist

- [ ] Firebase project configured
- [ ] Service account key added
- [ ] Environment variables set
- [ ] CORS configured for production domains
- [ ] SSL certificates configured
- [ ] Rate limiting enabled
- [ ] Monitoring and logging setup
- [ ] Backup strategy implemented

## Monitoring

- **Backend Health**: `GET /health`
- **API Documentation**: `/docs`
- **Metrics**: Built-in FastAPI metrics
- **Logs**: Structured logging with timestamps

## Scaling

- **Backend**: Horizontal scaling with load balancer
- **Frontend**: CDN distribution via Vercel
- **Database**: Firebase auto-scaling
- **Caching**: Redis for session management

## Security

- Firebase Auth for authentication
- CORS properly configured
- Rate limiting on API endpoints
- HTTPS enforced
- Security headers via Nginx
- Input validation and sanitization

## Support

For deployment issues:
1. Check logs: `docker-compose logs`
2. Verify environment variables
3. Test Firebase connectivity
4. Check API health endpoint
