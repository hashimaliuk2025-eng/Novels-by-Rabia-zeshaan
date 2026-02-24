# Novels By Rabia Zeshaan

A professional, full-featured novel publishing platform.

## Quick Start

```bash
npm install
npm start
```

Then open http://localhost:3001 in your browser.

## Default Admin Login
- **Email**: admin@novels.com
- **Password**: admin123

**IMPORTANT**: Change the admin password after first login!

## Deployment

### Vercel
1. Connect your GitHub repo to Vercel
2. Set framework preset to "Other"
3. Build command: `npm install`
4. Start command: `npm start`
5. Add environment variables from `.env` file

### Railway
1. Connect your GitHub repo to Railway
2. Add environment variables from `.env` file
3. Deploy

### VPS / Dedicated Server
```bash
# Upload files to server
scp -r deploy/* user@your-server:/path/to/app

# SSH into server
ssh user@your-server

# Install dependencies and start
cd /path/to/app
npm install
npm start

# Or use PM2 for production
npm install -g pm2
pm2 start server/server.js --name "novels-app"
pm2 save
pm2 startup
```

## Features

### User Features
- Browse novels without login
- Search and filter by category
- View novel details with ratings
- Like, rate, and comment (requires login)
- Download PDFs (requires login)
- Dark/Light mode toggle
- Mobile responsive

### Admin Features
- Dashboard with analytics
- Upload novels (cover + PDF)
- Manage novels, users, comments
- Configure site settings
- Social links management

## Tech Stack
- Frontend: React + TypeScript + Tailwind CSS
- Backend: Node.js + Express.js
- Database: SQLite (persistent)
- Authentication: JWT

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| PORT | Server port | 3001 |
| JWT_SECRET | Secret for JWT tokens | (in .env) |
| NODE_ENV | Environment | production |

## File Structure

```
deploy/
âââ dist/              # Built React frontend
âââ server/            # Backend API
â   âââ server.js      # Express server
â   âââ database.js    # Database setup
â   âââ database/      # SQLite database files
â   âââ uploads/       # Uploaded files (covers, PDFs)
âââ package.json       # Dependencies
âââ .env              # Environment variables
âââ README.md         # This file
```

## API Endpoints

### Auth
- `POST /api/auth/register` - Register
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Current user

### Novels
- `GET /api/novels` - List novels
- `GET /api/novels/:id` - Get novel
- `POST /api/novels` - Create (admin)
- `PUT /api/novels/:id` - Update (admin)
- `DELETE /api/novels/:id` - Delete (admin)

### Admin
- `GET /api/admin/stats` - Dashboard stats
- `GET /api/admin/novels` - All novels
- `GET /api/admin/users` - All users
- `GET /api/admin/comments` - All comments

## Support

For issues or questions, please contact through the website.
