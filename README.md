# Blood Donation System - Frontend

Frontend application for Blood Donation Management System built with React and Vite.

## 🚀 Tech Stack

- React 19
- React Router DOM
- Vite
- Axios
- CSS3

## 📁 Project Structure

```
├── public/          # Static assets
├── src/
│   ├── components/  # React components
│   ├── pages/       # Page components
│   ├── App.jsx      # Main app component
│   ├── main.jsx     # Entry point
│   └── Styles.css   # Global styles
├── package.json
└── vite.config.js
```

## 🛠️ Local Development

### Prerequisites
- Node.js (v14 or higher)
- Backend API running

### Setup

1. Install dependencies:
```bash
npm install
```

2. Create `.env` file:
```env
VITE_API_URL=http://localhost:5002
```

3. Start development server:
```bash
npm run dev
```

Application will run on http://localhost:5173

## 🌐 Features

- **Landing Page** - Welcome page with information
- **User Authentication** - Login and registration
- **Donor Registration** - Register as blood donor
- **Blood Inventory** - View available blood units
- **Request Blood** - Request blood for patients
- **Host Drive** - Organize blood donation drives
- **Upcoming Camps** - View scheduled donation camps
- **Stories** - Read donor stories and testimonials
- **About** - Information about the organization

## 🎨 Pages

- `/` - Landing page
- `/login` - User login
- `/home` - Main dashboard
- `/donate` - Donor registration
- `/host-drive` - Host blood drive
- `/locations` - Blood bank locations
- `/upcoming-camps` - Upcoming donation camps
- `/stories` - Donor stories
- `/about` - About us

## 🚀 Deployment to Vercel

1. Push code to GitHub
2. Go to https://vercel.com/new
3. Import this repository
4. Framework Preset: **Vite**
5. Add environment variable: `VITE_API_URL`
6. Deploy

### Environment Variables for Vercel:
- `VITE_API_URL` - Backend API URL (e.g., https://your-backend.vercel.app)

## 🏗️ Build

```bash
npm run build
```

Build output will be in `dist/` folder.

## 📄 License

MIT
