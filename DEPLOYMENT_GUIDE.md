# BiteFlow Deployment Guide

This guide will help you deploy your BiteFlow Food Delivery Platform to Vercel (frontend) and Render (backend services).

## Prerequisites

- GitHub repository: https://github.com/ShaikMohammedSameer3903/BiteFlow-A-Food-Delivery-Platform1.git
- Vercel account
- Render account

## Database Setup ✅ COMPLETED

You have successfully created a PostgreSQL database on Render:
- **Database Name**: `biteflow-database`
- **Service ID**: `dpg-d32h9q3uibrs739rargg-a`
- **PostgreSQL Version**: 17
- **Region**: Oregon (US West)
- **Expiry**: October 13, 2025 (upgrade to keep)

**Important**: See `DATABASE_CONFIG.md` for detailed connection information and environment variables.

## Backend Deployment on Render

### Method 1: Individual Services (Recommended for testing)

Deploy each service separately:

1. **API Gateway**
   - Go to Render Dashboard → New → Web Service
   - Connect GitHub repo
   - Root Directory: `backend/api-gateway`
   - Environment: Java
   - Build Command: `mvn clean package -DskipTests`
   - Start Command: `java -jar target/api-gateway-1.0.0.jar`
   - Add environment variables from `backend/api-gateway/render.yaml`

2. **User Service**
   - Repeat above steps with Root Directory: `backend/user-service`
   - Add database environment variables

3. **Restaurant Service**
   - Root Directory: `backend/restaurant-service`
   - Add database environment variables

4. **Payment Service**
   - Root Directory: `backend/payment-service`
   - Add database environment variables

5. **Delivery Service**
   - Root Directory: `backend/delivery-service`
   - Add database environment variables

6. **AI Service**
   - Root Directory: `ai-service`
   - Environment: Python
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`

### Method 2: Blueprint Deployment

1. Go to Render Dashboard
2. Click "New" → "Blueprint"
3. Connect your GitHub repository
4. Select the `render.yaml` file from the root directory
5. Review and deploy all services at once

## Frontend Deployment on Vercel

### Option 1: Vercel Dashboard

1. Go to https://vercel.com/dashboard
2. Click "New Project"
3. Import your GitHub repository
4. Framework Preset: Create React App
5. Root Directory: `frontend`
6. Build Command: `npm run build`
7. Output Directory: `build`
8. Add environment variables:
   - `REACT_APP_API_URL`: Your Render API Gateway URL

### Option 2: Vercel CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Navigate to frontend directory
cd frontend

# Deploy
vercel

# Follow the prompts:
# - Link to existing project? N
# - Project name: biteflow-frontend
# - Directory: ./
# - Override settings? Y
# - Build Command: npm run build
# - Output Directory: build
```

## Environment Variables Configuration

### Frontend (Vercel)
```
REACT_APP_API_URL=https://your-api-gateway.onrender.com
```

### Backend Services (Render)

**Common for all Java services:**
```
SPRING_PROFILES_ACTIVE=prod
JWT_SECRET=your-jwt-secret-key
SERVER_PORT=8081 (8082, 8083, 8084 for other services)
```

**Database (for services that need DB):**
```
SPRING_DATASOURCE_URL=postgresql://[hostname]:[port]/[database]
SPRING_DATASOURCE_USERNAME=[your-db-username]
SPRING_DATASOURCE_PASSWORD=[your-db-password]
SPRING_DATASOURCE_DRIVER_CLASS_NAME=org.postgresql.Driver
SPRING_JPA_DATABASE_PLATFORM=org.hibernate.dialect.PostgreSQLDialect
```

**Get actual values from your Render PostgreSQL dashboard:**
- Hostname, Port, Database name, Username, Password

**API Gateway specific:**
```
USER_SERVICE_URL=https://biteflow-user-service.onrender.com
RESTAURANT_SERVICE_URL=https://biteflow-restaurant-service.onrender.com
PAYMENT_SERVICE_URL=https://biteflow-payment-service.onrender.com
DELIVERY_SERVICE_URL=https://biteflow-delivery-service.onrender.com
AI_SERVICE_URL=https://biteflow-ai-service.onrender.com
```

## Deployment Order

1. **Database** - Set up first
2. **Backend Services** - Deploy in this order:
   - User Service
   - Restaurant Service
   - Payment Service
   - Delivery Service
   - AI Service
   - API Gateway (last, as it depends on other services)
3. **Frontend** - Deploy after API Gateway is ready

## Post-Deployment Steps

1. **Test API Gateway**: Visit `https://your-api-gateway.onrender.com/actuator/health`
2. **Test Individual Services**: Check health endpoints for each service
3. **Update Frontend**: Ensure `REACT_APP_API_URL` points to your API Gateway
4. **Test Full Application**: Verify frontend can communicate with backend

## Troubleshooting

### Common Issues:

1. **Build Failures**
   - Check Java version (should be 17)
   - Verify Maven dependencies
   - Check build logs in Render dashboard

2. **Database Connection Issues**
   - Verify connection string format
   - Check database credentials
   - Ensure database is accessible from Render

3. **Service Communication**
   - Verify service URLs in API Gateway configuration
   - Check CORS settings
   - Ensure all services are running

4. **Frontend Issues**
   - Check API URL configuration
   - Verify build process completes
   - Check browser console for errors

## Monitoring

- **Render**: Use the dashboard to monitor service health and logs
- **Vercel**: Check deployment logs and function metrics
- **Database**: Monitor connection counts and performance

## Scaling

- **Render**: Upgrade to paid plans for better performance and scaling
- **Vercel**: Automatic scaling for frontend
- **Database**: Consider upgrading database plan as usage grows

## Security Considerations

1. Use environment variables for all secrets
2. Enable HTTPS (automatic on both platforms)
3. Configure proper CORS settings
4. Use strong JWT secrets
5. Regularly update dependencies

## Cost Optimization

- **Render**: Free tier includes 750 hours/month
- **Vercel**: Generous free tier for personal projects
- **Database**: Start with free tiers, upgrade as needed

## Support

- Render Documentation: https://render.com/docs
- Vercel Documentation: https://vercel.com/docs
- Spring Boot on Render: https://render.com/docs/deploy-spring-boot
