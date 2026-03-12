# Laundry System 🧺

A modern, fast, and interactive web application for managing laundry service bookings, deliveries, and operations. Built with a bleeding-edge frontend stack featuring React 19, Vite, and Tailwind CSS v4, and powered by Firebase.

## ✨ Features
*(Note: Update these based on your actual app features)*
* **Interactive Booking System:** Seamless scheduling and service selection.
* **Location & Delivery:** Interactive map integration for accurate pickup/delivery routing using OpenStreetMap and Leaflet.
* **Real-time Database:** Powered by Firebase for instant updates and reliable data storage.
* **Modern UI/UX:** Clean, responsive design utilizing Shadcn UI, Base UI, and Lucide React icons, styled with the Geist font family.

## 🛠️ Tech Stack

**Core**
* [React](https://react.dev/) (v19) - UI Library
* [TypeScript](https://www.typescriptlang.org/) - Static typing
* [Vite](https://vitejs.dev/) - Fast frontend build tool

**Styling & UI**
* [Tailwind CSS](https://tailwindcss.com/) (v4) - Utility-first CSS framework
* [Shadcn UI](https://ui.shadcn.com/) & [Base UI](https://mui.com/base-ui/) - Unstyled, accessible UI components
* [Lucide React](https://lucide.dev/) - Beautiful, consistent icon set
* [Geist Font](https://vercel.com/font) - Variable font family

**Maps & Backend**
* [Leaflet](https://leafletjs.com/) & React-Leaflet - Interactive maps
* [Firebase](https://firebase.google.com/) - Authentication, Database, and Backend services

## 🚀 Getting Started

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Installation

1. Clone the repository:
   ```bash
   git clone <your-repo-url>
   cd laundry-system

2. Install dependencies:

      Bash
          npm install
          # or yarn install / pnpm install


3. Configure Environment Variables:
    Create a .env.local file in the root directory and add your Firebase configuration keys:

Code snippet
    VITE_FIREBASE_API_KEY=your_api_key
    VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
    VITE_FIREBASE_PROJECT_ID=your_project_id
    VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
    VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
    VITE_FIREBASE_APP_ID=your_app_id


Running the App
    Start the development server:

    Bash
    npm run dev
    The app will be available at http://localhost:5173.

📜 Available Scripts
    In the project directory, you can run:

    npm run dev: Starts the Vite development server.

    npm run build: Compiles TypeScript and builds the app for production into the dist folder.

    npm run lint: Runs ESLint to catch and fix code style issues.

    npm run preview: Bootstraps a local web server to preview your production build.