# StayHaven - Premium Accommodation & Experience Booking Platform

StayHaven is a full-stack web application designed for booking accommodations, lodging, and travel experiences. Built using the **MERN Stack (MongoDB, Express.js, React.js, Node.js)**, this project replicates core booking and hosting functionalities, featuring user authentication, Google OAuth login, dynamic search, listing management, and booking workflows.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running the Application](#running-the-application)
- [Author Information](#author-information)

---

## Features

- **Secure User Authentication**: Custom email/password sign-up and login with bcrypt password hashing.
- **Google OAuth Login**: Seamless authentication integration using Google Accounts.
- **Dynamic Accommodations Search**: Instant search for lodging based on destination, keywords, and details.
- **Detailed Property Pages**: Rich listings display including title, address, description, photos, list of amenities, and host information.
- **Host Listing Management**: Hosts can seamlessly add, edit, or remove listings, upload property photos, and manage listing features.
- **Booking Engine**: Effortless dates selection and booking confirmation of accommodations.
- **Responsive Premium UI**: Visually stunning dashboard and views, optimized for mobile, tablet, and desktop screens.

---

## Tech Stack

### Frontend
- **React.js** (Vite-powered environment)
- **Tailwind CSS** (Utility-first styling framework)
- **Shadcn UI & Radix UI Primitives** (Accessible component primitives)
- **Axios** (HTTP client for API requests)
- **Lucide React** (Modern clean icons)

### Backend
- **Node.js** & **Express.js** (REST API architecture)
- **MongoDB** & **Mongoose** (Database modeling and aggregation)
- **JSON Web Token (JWT)** (Secure token-based auth stored via cookies)
- **Bcrypt.js** (Secure cryptographic password hashing)
- **Cloudinary** (Dynamic cloud-based media upload and storage)

---

## Getting Started

### Prerequisites
- Node.js (v16.x or higher)
- Yarn or npm package manager
- MongoDB database (local instance or MongoDB Atlas URI)
- Cloudinary account (for media storage)
- Google Cloud Console project (for Google Auth client ID)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/YOUR_GITHUB_USERNAME/stayhaven.git StayHaven
   cd StayHaven
   ```

2. **Install Backend Dependencies:**
   Navigate to the api directory and install packages:
   ```bash
   cd api
   yarn install
   ```

3. **Install Frontend Dependencies:**
   Navigate to the client directory and install packages:
   ```bash
   cd ../client
   yarn install
   ```

### Environment Variables

Before running the application, set up the environment variables.

#### Backend Environment Setup (`api/.env`)
Create a `.env` file inside the `api` folder:
```env
PORT=4000
DB_URL=mongodb+server-connection-uri
JWT_SECRET=your_jwt_secret_string
JWT_EXPIRY=20d
COOKIE_TIME=7
SESSION_SECRET=your_session_secret_string
CLOUDINARY_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
CLIENT_URL=http://localhost:5173
```

#### Frontend Environment Setup (`client/.env`)
Create a `.env` file inside the `client` folder:
```env
VITE_BASE_URL=http://localhost:4000
VITE_GOOGLE_CLIENT_ID=your_google_oauth_client_id.apps.googleusercontent.com
```

### Running the Application

#### Start the Backend Server:
From the root directory or inside `/api`:
```bash
cd api
yarn start
```
The server will start on port `4000`.

#### Start the Frontend App:
From the root directory or inside `/client`:
```bash
cd client
yarn run dev
```
The Vite development server will start, typically at `http://localhost:5173`.

---

## Author Information

- **Author**: Manoj Kumar Singroha
- **Role**: MERN Developer
- **Profession**: Full-Stack Web Development, MERN Stack Architect
