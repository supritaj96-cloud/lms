# SkillBridge – Learning Management System (LMS)

SkillBridge is a full-stack Learning Management System (LMS) designed to provide an interactive platform for online learning. It connects teachers and students through a centralized platform where teachers can create and manage courses, while students can explore courses, enroll in them, and access learning content.

The application also integrates AI-powered assistance to help users with course-related queries and improve the learning experience.

## 🚀 Live Demo

**Live Application:** https://lms-frontend-zeta-two.vercel.app/

**GitHub Repository:** https://github.com/supritaj96-cloud/lms

**Backend Deployment:** https://lms-backend-one-phi.vercel.app/

---

## 1. Project Overview

SkillBridge provides a digital environment for managing online courses and learning activities.

The application supports two primary roles:

- **Teacher:** Can create courses, upload course details and video content, and manage learning materials.
- **Student:** Can browse available courses, enroll in courses, and access course content.

The platform also includes AI integration to assist users with course-related questions using available course information.

### Key Features

- User authentication and authorization using Clerk.
- Separate teacher and student functionalities.
- Course creation and management.
- Video and image uploads using Cloudinary.
- Course browsing and enrollment.
- Student learning dashboard.
- Course progress and learning-related information.
- Online payment integration using Stripe.
- AI-powered chatbot using Google Gemini.
- Responsive user interface.
- Backend API integration with MongoDB.

---

## 2. Technology Stack

### Frontend
- React.js – Building the user interface.
- Vite – Frontend development and build tool.
- Tailwind CSS – Styling and responsive design.
- React Router DOM – Client-side navigation.
- Clerk – User authentication.

### Backend
- Node.js – JavaScript runtime environment.
- Express.js – Backend framework and REST API development.
- MongoDB – Database for storing application data.
- Mongoose – MongoDB object modeling.
- Multer – Handling file uploads.
- Cloudinary – Cloud-based storage for course images and videos.
- Stripe – Payment processing.
- Svix – Webhook handling.
- Dotenv – Environment variable management.
- CORS – Cross-origin resource sharing.

### AI Integration
- Google Gemini API – AI-powered chatbot and course-related assistance.

### Deployment
- Vercel – Frontend and backend deployment.
- MongoDB Atlas – Cloud database.
- Cloudinary – Media storage.

---

## 3. System Architecture

SkillBridge follows a client-server architecture.

The frontend communicates with the backend through API requests. The backend handles business logic, authentication, database operations, payment processing, media uploads, and AI integration.

### Architecture Flow

```text
              USER
                |
                |
        REACT FRONTEND
         (Vite + React)
                |
                |
          EXPRESS API
           (Node.js)
                |
       +--------+---------+
       |        |         |
       |        |         |
    MongoDB  Cloudinary  Clerk
       |        |         |
   User Data  Media    Authentication
   Courses    Storage
   Enrollment
       |
       |
   Stripe Payment
       |
       |
   Gemini AI API
       |
       |
   AI-Powered
   Assistance
```

### Working Process

1. Users access the application through the React frontend.
2. Clerk handles user authentication.
3. The frontend communicates with the Express backend through API requests.
4. The backend processes requests and interacts with MongoDB.
5. Cloudinary manages course-related media uploads.
6. Stripe handles payment-related operations.
7. The Gemini API provides AI-powered assistance.
8. The backend returns the required responses to the frontend.

---

## 4. Project Structure

The project is organized into separate frontend and backend directories.

```text
LMS/
│
├── client/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   └── ...
│   │
│   ├── public/
│   ├── package.json
│   └── ...
│
├── server/
│   ├── configs/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── .env.example
├── .gitignore
└── README.md
```

**Note:** The structure above represents the main project organization. Individual files and modules are maintained within their respective directories.

---

## 5. Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Git
- MongoDB Atlas account
- Clerk account
- Cloudinary account
- Stripe account
- Google Gemini API key

### Step 1: Clone the Repository

```bash
git clone https://github.com/supritaj96-cloud/lms.git
```

Navigate into the project:

```bash
cd lms
```

### Step 2: Install Frontend Dependencies

```bash
cd client
npm install
```

### Step 3: Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

### Step 4: Configure Environment Variables

Create a `.env` file inside both the `client` and `server` directories.

Refer to the `.env.example` file in the root directory.

### Step 5: Start the Backend

From the server directory:

```bash
npm run server
```

The backend will run on:

```text
http://localhost:5000
```

### Step 6: Start the Frontend

From the client directory:

```bash
npm run dev
```

The frontend will run on:

```text
http://localhost:5173
```

Open the frontend URL in your browser to access SkillBridge.

---

## 6. Environment Variables

The application uses environment variables to manage configuration and sensitive credentials.

Create the following configuration files:

### Client Environment Variables

File: `client/.env`

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

VITE_CURRENCY=$

VITE_BACKEND_URL=http://localhost:5000
```

### Server Environment Variables

File: `server/.env`

```env
PORT=5000

CLIENT_URL=http://localhost:5173

CURRENCY=usd

MONGODB_URI=your_mongodb_connection_string

CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key

CLERK_SECRET_KEY=your_clerk_secret_key

CLERK_WEBHOOK_SIGNING_SECRET=your_clerk_webhook_secret

CLOUDINARY_NAME=your_cloudinary_name

CLOUDINARY_API_KEY=your_cloudinary_api_key

CLOUDINARY_SECRET_KEY=your_cloudinary_secret_key

CLOUDINARY_UPLOAD_PRESET=your_cloudinary_upload_preset

STRIPE_SECRET_KEY=your_stripe_secret_key

STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret

GEMINI_API_KEY=your_gemini_api_key
```

**Security Note:**

- Never commit actual `.env` files to GitHub.
- Keep API keys and secret credentials private.
- Use environment variables in deployment platforms.
- Only expose frontend variables that are intended to be public.

---

## 7. AI Integration and Guardrail Implementation

SkillBridge integrates Google Gemini API to provide AI-powered course-related assistance.

### AI Integration

The chatbot allows users to ask questions related to available courses.

The AI integration helps users:

- Get information about available courses.
- Understand course-related details.
- Find relevant learning content.
- Interact with the platform using natural language.

### Guardrail Implementation

To keep AI responses relevant and aligned with the application's purpose, the following guardrails are considered:

1. **Course-Related Queries:** The chatbot is intended to handle questions related to courses and the LMS platform.

2. **Real-Time Course Information:** Course-related information is checked against available application data instead of relying only on the AI model's general knowledge.

3. **Non-Existent Course Handling:** If a requested course does not exist in the available course data, the chatbot responds that the course is not available rather than inventing course details.

4. **Scope Limitation:** The chatbot is designed for basic course-related assistance rather than answering unrelated questions or acting as a general-purpose chatbot.

5. **API Key Protection:** The Gemini API key is stored in backend environment variables and is not exposed in frontend code.

These measures help improve response relevance and reduce incorrect or unrelated AI-generated information.

---

## 8. Important Design and Technical Decisions

### 1. MERN-Based Architecture

React, Node.js, Express, and MongoDB were selected to build a full-stack JavaScript application. This allows consistent development across frontend and backend.

### 2. Clerk Authentication

Clerk was integrated to simplify user authentication and manage user sessions securely.

### 3. Cloudinary Media Management

Cloudinary is used to store course images and videos, avoiding the need to store large media files directly in the database.

### 4. Stripe Payment Integration

Stripe provides payment processing functionality for course-related transactions.

### 5. Gemini AI Integration

Google Gemini was integrated to provide AI-powered course assistance and improve user interaction.

### 6. Environment-Based Configuration

Sensitive credentials and application configurations are managed through environment variables.

### 7. Cloudinary Upload Debugging

During development, the course upload API faced an issue with signed Cloudinary uploads.

The issue was traced to the signed upload process. Switching to an unsigned upload preset resolved the upload failure.

To reduce potential risks:

- Asset overwriting was disabled.
- Automatically generated public IDs were enabled.
- A dedicated `lms-courses` folder was configured.
- Upload formats were restricted to MP4, WebM, JPG, and PNG through the Cloudinary preset.

This resolved the upload issue while adding restrictions to the upload configuration.




## 9. Future Improvements

The project can be extended with the following features:

- Advanced student progress tracking.
- Course reviews and rating functionality.
- More personalized AI-based learning recommendations.
- Improved AI response validation and guardrails.
- Additional learning analytics and reporting.
- Enhanced course search and filtering.
- More comprehensive testing and error handling.
- Improved accessibility and user experience.

---

## 10. Conclusion

SkillBridge demonstrates the development of a full-stack Learning Management System using modern web technologies.

The project brings together user authentication, course management, media storage, payment integration, and AI-powered assistance in one platform.

Building this application provided practical experience in frontend and backend development, API integration, database management, third-party service integration, debugging, and deployment.

The project aims to make online learning and course management more accessible, organized, and interactive.

---

## 11. Repository and Live Application

**GitHub Repository:**  
https://github.com/supritaj96-cloud/lms

**Live Application:**  
https://lms-frontend-zeta-two.vercel.app/

**Backend:**  
https://lms-backend-one-phi.vercel.app/

## 12.🎥 Project Demo

Watch the project demonstration on LinkedIn:

[Click here to watch SkillBridge LMS Demo]https://lnkd.in/p/dTdn9P3q



