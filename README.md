# Job Portal

A full-stack web application that connects job seekers with companies. This platform enables users to browse job listings, apply for positions, and allows companies to post job openings and manage applications.

## 🚀 Features

### For Job Seekers
- **Browse Jobs**: Search and filter job listings by category
- **Apply for Jobs**: Submit applications directly through the platform
- **User Profile**: Create and manage your professional profile
- **Track Applications**: View all your submitted applications and their status
- **Company Profiles**: Explore company information and their open positions

### For Companies
- **Post Jobs**: Create and publish job listings
- **Manage Applications**: Review and manage job applications
- **Company Setup**: Configure company profile and details
- **Admin Dashboard**: Track posted jobs and applicant information

### General Features
- **Authentication**: Secure user registration and login
- **Image Upload**: Profile and company logo uploads via Cloudinary
- **Responsive Design**: Mobile-friendly interface using Tailwind CSS
- **Real-time Updates**: Redux state management for seamless data flow

## 🏗️ Project Structure

### Backend
Node.js/Express server with the following components:
- **Controllers**: Handle business logic for applications, companies, jobs, and users
- **Models**: MongoDB schemas for data persistence
- **Routes**: API endpoints for frontend communication
- **Middleware**: Authentication and file upload handling
- **Utils**: Cloudinary integration and data URI conversion
- **Auth**: JWT-based authentication

### Frontend
React/Vite application with modern UI components:
- **Components**: Reusable UI components and feature pages
- **Admin**: Protected admin routes for company operations
- **Auth**: Login and signup pages
- **Hooks**: Custom React hooks for API data fetching
- **Redux**: State management for applications, auth, companies, and jobs
- **UI Library**: Shadcn/ui components for consistent design

## 🛠️ Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB
- **Authentication**: JWT
- **File Storage**: Cloudinary
- **Middleware**: Multer (file uploads)

### Frontend
- **Framework**: React 18
- **Build Tool**: Vite
- **Styling**: Tailwind CSS
- **State Management**: Redux Toolkit
- **UI Components**: Shadcn/ui
- **HTTP Client**: Axios

## 📦 Installation

### Prerequisites
- Node.js (v14 or higher)
- MongoDB
- npm or yarn

### Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd jobportal_youtube-main
   ```

2. **Install Backend Dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install Frontend Dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Configure Environment Variables**
   
   Create `.env` file in the **backend** directory:
   ```
   MONGO_URI=mongodb://your_mongodb_uri
   PORT=8080
   JWT_SECRET=your_jwt_secret_key
   CLIENT_ORIGIN=http://localhost:5173
   CLOUD_NAME=your_cloudinary_cloud_name
   API_KEY=your_cloudinary_api_key
   API_SECRET=your_cloudinary_api_secret
   ```
   
   Create `.env.local` file in the **frontend** directory:
   ```
   VITE_API_BASE_URL=http://localhost:8080/api/v1
   ```
   
   ### Environment Variables Explanation:
   
   **Backend:**
   - `MONGO_URI`: MongoDB connection string (local or cloud)
   - `PORT`: Server port (default: 8080)
   - `JWT_SECRET`: Secret key for JWT token generation and verification
   - `CLIENT_ORIGIN`: Frontend URL for CORS configuration
   - `CLOUD_NAME`: Cloudinary account cloud name
   - `API_KEY`: Cloudinary API key for file uploads
   - `API_SECRET`: Cloudinary API secret for secure operations
   
   **Frontend:**
   - `VITE_API_BASE_URL`: Backend API base URL for all API requests

## 🚀 Running the Application

### Backend
```bash
cd backend
npm run start
```

### Frontend
```bash
cd frontend
npm run dev
```

The frontend will be available at `http://localhost:5173` and backend at `http://localhost:5000` (or configured port).

## 📚 API Endpoints

- **User Routes**: `/api/user/*` - User authentication and profile management
- **Job Routes**: `/api/job/*` - Job listings and details
- **Company Routes**: `/api/company/*` - Company information and management
- **Application Routes**: `/api/application/*` - Job applications

## 🔐 Authentication

The application uses JWT (JSON Web Tokens) for secure authentication. Protected routes require valid authentication tokens in the request headers.

## 🎨 UI Components

The frontend uses a custom UI component library built with Shadcn/ui, including:
- Buttons, Cards, Dialogs
- Tables, Carousels, Accordions
- Form inputs, Checkboxes, Radio buttons
- Popovers, Badges, Avatars

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## 📄 License

This project is open source and available under the MIT License.

## 📞 Support

For support and questions, please open an issue in the repository.
