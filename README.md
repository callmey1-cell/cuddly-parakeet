Render provides auto-orchestrated database deployment:
1. Go to [Render.com](https://render.com) and log in.
2. Click **New** and select **Blueprint**.
3. Link your GitHub repository.
4. Render will automatically detect the [render.yaml](file:///C:/Users/CALL_/.gemini/antigravity/scratch/gammapilot-ai/backend/render.yaml) file.
5. It will prompt you to approve the creation of:
   - **PostgreSQL Database** (Free Tier)
   - **Redis Instance** (Free Tier)
   - **NestJS Web Service** (Free Tier)
6. Render will compile and spin up the backend APIs, connect them securely to PostgreSQL/Redis, and run the Prisma migrations automatically.
### 3. VPS / Cloud Hosting (DigitalOcean / Hetzner / AWS)
If you want to host everything in a single virtual machine (VPS):
1. Connect to your VPS server via SSH.
2. Install Docker and Docker Compose.
3. Clone your GitHub repository.
4. Start the stack in detached mode:
   ```bash
   docker-compose up -d
   ```
5. Point your domain names to your VPS IP address using Nginx or Caddy as a reverse proxy.
{
  "version": 2,
  "framework": "nextjs",
  "regions": ["arn1", "cdg1"],
  "cleanUrls": true
}
services:
  - type: db
    name: gammapilot-postgres
    databaseName: gammapilot
    user: postgres
    plan: free
  - type: redis
    name: gammapilot-redis
    plan: free
    ipAllowList: [] # Only allow internal connections
  - type: web
    name: gammapilot-backend
    env: node
    plan: free
    buildCommand: npm install && npx prisma generate && npm run build
    startCommand: npx prisma migrate deploy && npm run start:prod
    envVars:
      - key: PORT
        value: 4000
      - key: DATABASE_URL
        fromDatabase:
          name: gammapilot-postgres
          property: connectionString
      - key: REDIS_HOST
        fromService:
          name: gammapilot-redis
          property: host
      - key: REDIS_PORT
        fromService:
          name: gammapilot-redis
          property: port
      - key: JWT_SECRET
        generateValue: true
