# Indore Bazar - Quick Commerce MERN Application

A full-stack modern Quick Commerce application built using the MERN stack (MongoDB, Express.js, React, Node.js). Features include a robust administrative backend, user registration/authentication, file uploads, and a dynamic storefront.

## Features
- **User Authentication:** Secure JWT-based authentication for users and admins.
- **Product Management:** Complete CRUD capabilities for shop owners and admins.
- **Cart & Orders:** Fully featured shopping cart and order processing systems.
- **File Uploads:** Local image uploads during development with Cloudinary integration.
- **Modern UI:** Built with React, utilizing Redux Toolkit for state management.
- **Vercel Ready:** Pre-configured `vercel.json` for seamless monolithic deployment.

## Prerequisites
- Node.js v18+
- MongoDB database
- Cloudinary account (for image hosting)

## Local Development Setup

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd indor-bazar-main
   ```

2. **Environment Configuration:**
   Create a `.env` file in the root directory and add your credentials:
   ```env
   NODE_ENV=development
   PORT=8080
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   CLOUDINARY_CLOUD_NAME=your_cloudinary_name
   CLOUDINARY_API_KEY=your_cloudinary_key
   CLOUDINARY_API_SECRET=your_cloudinary_secret
   GEMINI_API_KEY=your_gemini_api_key_for_chatbot
   ```

3. **Install Dependencies & Build Client:**
   Run the setup script which will install both backend and frontend dependencies, and build the React app.
   ```bash
   npm run setup
   ```

4. **Run the Application:**
   Start the backend server (which will also serve the frontend build on port 8080).
   ```bash
   npm start
   ```
   *Visit `http://localhost:8080` in your browser.*

### Alternative Development Mode
If you want hot-reloading for the frontend:
1. Start the React server:
   ```bash
   cd client
   npm run dev
   ```
2. Start the Express backend (in a new terminal):
   ```bash
   npm run dev
   ```

## Deploying to Vercel

This repository is fully configured for a single-project monolithic deployment on Vercel.

1. Create a new project on Vercel and import this repository.
2. In the "Build & Development Settings", the `vercel.json` will automatically configure:
   - **Framework Preset:** Vite
   - **Build Command:** `npm run build`
   - **Output Directory:** `client/dist`
3. Add all the Environment Variables from your `.env` file to the Vercel project settings.
4. Click **Deploy**.

*Vercel will handle building the React app and routing API requests to the Node.js serverless functions.*