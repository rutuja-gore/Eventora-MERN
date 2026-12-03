# Eventora – Full Stack Event Booking Platform

Eventora is a full-stack event booking application developed using the MERN stack. It allows users to explore events, register for an account, request event bookings, and manage their bookings.

## Features

- **User Authentication:** User registration and login using JWT authentication and bcrypt password hashing.
- **Email OTP Verification:** Email-based OTP verification for account registration and booking requests.
- **Event Management:** Browse events with descriptions, dates, categories, images, and available seats.
- **Booking Management:** Users can request event bookings and view their booking status.
- **Admin Dashboard:** Admins can create, update, and delete events and manage booking requests.
- **Email Notifications:** Booking confirmation emails using Nodemailer.
- **Role-Based Access:** Separate permissions for users and administrators.

## Tech Stack

**Frontend**
- React.js
- Tailwind CSS
- Axios
- Vite

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT
- bcrypt
- Nodemailer

## Project Structure

```text
Eventora-MERN/
├── client/       # React frontend
├── server/       # Node.js and Express backend
├── README.md
├── package.json
└── .gitignore
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/rutuja-gore/Eventora-MERN.git
cd Eventora-MERN
```

### 2. Install dependencies

```bash
npm run install:all
```

### 3. Configure environment variables

Create a `.env` file inside the `server` folder.

Add your own configuration:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
EMAIL_USER=your_email
EMAIL_PASS=your_email_app_password
PORT=5000
```

Do not upload your actual `.env` file or credentials to GitHub.

### 4. Run the application

From the project root folder:

```bash
npm run dev
```

Frontend: `http://localhost:5173`

Backend: `http://localhost:5000`

## Author

**Rutuja Gore**

GitHub: https://github.com/rutuja-gore

## Project Type

Full Stack MERN Stack Project