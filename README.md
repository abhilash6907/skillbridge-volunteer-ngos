# SkillBridge - Volunteer & NGO Platform

A full-stack web application connecting volunteers with NGOs and social causes. SkillBridge enables NGOs to post volunteering opportunities and manage applications, while volunteers can discover, apply for, and track their involvement in meaningful social initiatives.

## 🌟 Features

### For Volunteers
- **User Authentication**: Secure signup/login with email verification
- **Browse Opportunities**: Search and filter volunteering opportunities
- **Application Management**: Apply for opportunities and track application status
- **Profile Management**: Maintain personal profile with skills and interests
- **Real-time Messaging**: Chat with NGOs regarding opportunities
- **Location-based Search**: Find opportunities by state and district

### For NGOs
- **Organization Dashboard**: Manage NGO profile and posted opportunities
- **Opportunity Management**: Create, edit, and delete volunteering opportunities
- **Application Review**: Review and manage volunteer applications
- **Messaging System**: Communicate with potential volunteers
- **Analytics**: Track applications and volunteer engagement

### General Features
- **Responsive Design**: Works seamlessly on desktop and mobile devices
- **Email Notifications**: Automated emails for verification and updates
- **Secure Authentication**: JWT-based authentication with HTTP-only cookies
- **File Upload**: Support for profile pictures and opportunity images
- **Password Reset**: Secure password recovery flow
- **reCAPTCHA Protection**: Spam and bot protection

## 🏗️ Tech Stack

### Frontend
- **Framework**: Angular 20
- **Language**: TypeScript
- **Styling**: CSS3
- **Icons**: Angular Feather Icons
- **HTTP Client**: Angular HttpClient with RxJS

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Email Service**: Nodemailer
- **File Upload**: Multer
- **Security**: CORS, Cookie Parser

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **MongoDB** (local installation or MongoDB Atlas account)
- **Angular CLI** (v20 or higher)

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/abhilash6907/skillbridge-volunteer-ngos.git
cd skillbridge-volunteer-ngos
```

### 2. Backend Setup

#### Navigate to server directory
```bash
cd server
```

#### Install dependencies
```bash
npm install
```

#### Create environment file
Create a `.env` file in the `server` directory with the following variables:

```env
# Database
MONGO_URI=your_mongodb_connection_string

# JWT Secret
JWT_SECRET=your_jwt_secret_key

# Server Port
PORT=5000

# Email Configuration (Nodemailer)
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_app_password

# Frontend URL (for CORS and email links)
FRONTEND_URL=http://localhost:4200

# reCAPTCHA (optional)
RECAPTCHA_SECRET_KEY=your_recaptcha_secret_key
```

#### Start the backend server
```bash
# Development mode with auto-reload
npm run dev

# Production mode
npm start
```

The backend server will run on `http://localhost:5000`

### 3. Frontend Setup

#### Navigate to client directory (from project root)
```bash
cd client
```

#### Install dependencies
```bash
npm install
```

#### Start the development server
```bash
npm start
```

The frontend application will run on `http://localhost:4200`

## 📁 Project Structure

```
skillbridge-app/
├── client/                          # Angular frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── auth/               # Authentication components
│   │   │   ├── components/         # Reusable components
│   │   │   ├── dashboards/         # NGO & Volunteer dashboards
│   │   │   ├── services/           # Angular services
│   │   │   └── utils/              # Helper utilities
│   │   ├── assets/                 # Static assets
│   │   └── index.html
│   ├── angular.json
│   ├── proxy.conf.json            # API proxy configuration
│   └── package.json
│
└── server/                         # Express backend
    ├── src/
    │   ├── config/                # Database configuration
    │   ├── controllers/           # Route controllers
    │   ├── middlewares/           # Custom middleware
    │   ├── models/                # Mongoose models
    │   ├── routes/                # API routes
    │   ├── app.js                 # Express app setup
    │   └── server.js              # Server entry point
    ├── uploads/                   # Uploaded files directory
    └── package.json
```

## 🔑 API Endpoints

### Authentication
- `POST /api/auth/signup` - Register new user (NGO/Volunteer)
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `POST /api/auth/verify-email` - Verify email address
- `POST /api/auth/forgot-password` - Request password reset
- `POST /api/auth/reset-password` - Reset password

### Opportunities
- `GET /api/opportunities` - Get all opportunities
- `GET /api/opportunities/:id` - Get single opportunity
- `POST /api/opportunities` - Create new opportunity (NGO only)
- `PUT /api/opportunities/:id` - Update opportunity (NGO only)
- `DELETE /api/opportunities/:id` - Delete opportunity (NGO only)

### Applications
- `GET /api/applications` - Get applications
- `POST /api/applications` - Submit application
- `PUT /api/applications/:id` - Update application status
- `DELETE /api/applications/:id` - Withdraw application

### NGO
- `GET /api/ngo/profile` - Get NGO profile
- `PUT /api/ngo/profile` - Update NGO profile
- `GET /api/ngo/applications` - Get received applications

### Volunteer
- `GET /api/volunteer/profile` - Get volunteer profile
- `PUT /api/volunteer/profile` - Update volunteer profile
- `GET /api/volunteer/applications` - Get volunteer's applications

### Messages
- `GET /api/messages/conversations` - Get all conversations
- `GET /api/messages/:conversationId` - Get messages in conversation
- `POST /api/messages` - Send new message

## 🔒 Environment Variables

### Backend (.env)

| Variable | Description | Required |
|----------|-------------|----------|
| `MONGO_URI` | MongoDB connection string | Yes |
| `JWT_SECRET` | Secret key for JWT tokens | Yes |
| `PORT` | Server port (default: 5000) | No |
| `EMAIL_USER` | Email address for sending emails | Yes |
| `EMAIL_PASS` | Email password/app password | Yes |
| `FRONTEND_URL` | Frontend URL for CORS and links | Yes |
| `RECAPTCHA_SECRET_KEY` | Google reCAPTCHA secret key | No |

## 🧪 Testing

### Frontend Tests
```bash
cd client
npm test
```

### Backend Tests
```bash
cd server
npm test
```

## 📦 Building for Production

### Build Frontend
```bash
cd client
npm run build
```

The production-ready files will be in the `client/dist` directory.

### Prepare Backend
```bash
cd server
npm install --production
```

## 🚀 Deployment

### Recommended Platforms
- **Frontend**: Vercel, Netlify, or Firebase Hosting
- **Backend**: Heroku, Railway, Render, or DigitalOcean
- **Database**: MongoDB Atlas

### Deployment Steps

1. Set up MongoDB Atlas and get connection string
2. Deploy backend with environment variables
3. Update `FRONTEND_URL` in backend `.env`
4. Build and deploy frontend
5. Update API proxy configuration if needed

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License.

## 👨‍💻 Author

**Abhilash**
- GitHub: [@abhilash6907](https://github.com/abhilash6907)

## 🙏 Acknowledgments

- Angular team for the amazing framework
- Express.js community
- MongoDB for the database solution
- All contributors and supporters

## 📧 Contact

For questions or support, please open an issue on GitHub or contact the maintainer.

---

**Made with ❤️ for connecting volunteers with meaningful causes**
