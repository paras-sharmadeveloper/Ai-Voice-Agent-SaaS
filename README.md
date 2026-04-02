# Vernal — AI Call Agent Platform

Vernal is an AI-powered call agent platform that answers your business calls 24/7, talks to customers intelligently, and sends you the transcript & recording via email.

## Features

- 🤖 AI Agent that picks up and answers calls
- 📝 Auto-generated call transcripts
- 🎙️ Call recordings delivered to your inbox
- 📊 Dashboard with call analytics
- 👥 Customer management
- 📞 Phone number management
- ⚙️ AI training & behavior customization

---

## Tech Stack

- **React 18** + **TypeScript**
- **Vite** (build tool)
- **Tailwind CSS** (styling)
- **shadcn/ui** (UI components)
- **React Router** (routing)
- **Recharts** (charts)
- **Sonner** (toast notifications)

---

## Installation & Setup

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)
- npm (comes with Node.js) or [bun](https://bun.sh/)

### Steps

```bash
# 1. Clone the repository
git clone <YOUR_GITHUB_REPO_URL>

# 2. Navigate to the project folder
cd <PROJECT_FOLDER_NAME>

# 3. Install dependencies
npm install

# 4. Start the development server
npm run dev
```

The app will be running at **http://localhost:5173**

### Build for Production

```bash
# Create production build
npm run build

# Preview the production build locally
npm run preview
```

The production-ready files will be in the `dist/` folder.

---

## Deployment

You can deploy the `dist/` folder to any static hosting provider:

- **Vercel**: `npx vercel`
- **Netlify**: Drag & drop `dist/` folder on [netlify.com](https://netlify.com)
- **GitHub Pages**: Use `gh-pages` package
- **Any static server**: Serve the `dist/` folder

---

## Project Structure

```
src/
├── components/       # Reusable UI components
│   ├── ui/           # shadcn/ui base components
│   ├── AppSidebar.tsx
│   ├── DashboardLayout.tsx
│   └── NavLink.tsx
├── pages/            # Route pages
│   ├── Dashboard.tsx
│   ├── Calls.tsx
│   ├── AIAgents.tsx
│   ├── AITraining.tsx
│   ├── Customers.tsx
│   ├── PhoneNumbers.tsx
│   ├── Billing.tsx
│   ├── SettingsPage.tsx
│   ├── Login.tsx
│   ├── Signup.tsx
│   └── ForgotPassword.tsx
├── hooks/            # Custom React hooks
├── lib/              # Utility functions
├── App.tsx           # Root component with routes
├── main.tsx          # Entry point
└── index.css         # Global styles & design tokens
```

---

## License

This project is private and proprietary.
