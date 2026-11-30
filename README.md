# 🧠 Mental Health Support – Wellness & Care Platform

<p align="center">
  <b>Your Mind Matters. Support Is Just One Click Away.</b>
</p>

<p align="center">
  A modern mental wellness platform designed to make mental health resources, professional guidance, and community support accessible to everyone.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Vite-7-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Framer_Motion-Animations-black?style=for-the-badge&logo=framer&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-Integration-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
</p>

---

## 📌 Project Overview

**Mental Health Support** is a web-based mental wellness platform developed using React and Vite. It aims to provide users with a comfortable digital environment where they can explore mental health resources, track their moods, access wellness activities, and connect with support communities.

The platform provides separate experiences for students, doctors, and administrators through role-based dashboards.

It combines a modern user interface, interactive components, authentication functionality, and wellness-focused features to make mental health support more accessible.

## 🎯 Key Features

### 🧑‍🎓 Student Portal
- Personalized student dashboard.
- Mood tracking and wellness monitoring.
- Access to mental health resources.
- Therapy and counseling information.
- Yoga and meditation activities.
- Community discussion forums.
- Support group participation.
- AI-powered assistant interface.

### 👨‍⚕️ Doctor Portal
- Dedicated doctor dashboard.
- Doctor registration and login.
- Doctor profile and specialization.
- Doctor account management.
- Separate access for healthcare professionals.

### 🛡️ Admin Portal
- Dedicated administrator dashboard.
- Administrative access.
- Doctor account management.
- Doctor activation and deactivation functionality.

### 🤖 AI Mental Health Assistant
- Interactive AI assistant interface.
- Dedicated assistant component.
- Accessible from student-related routes.
- Designed to support wellness-related interactions.

### 😊 Mood Tracker
- Interactive mood tracking interface.
- Weekly mood visualization.
- Wellness monitoring.
- Animated data presentation.

### 📚 Mental Health Resources
- Articles and guides.
- Guided meditation resources.
- Mental wellness tips.
- Workbooks and learning materials.
- Educational wellness content.

### 🧘 Yoga & Wellness
- Yoga-related wellness activities.
- Mindfulness and relaxation resources.
- Wellness-focused interface.

### 👥 Community Support
- Community discussion forums.
- Anonymous post functionality.
- Post categories.
- Like and reply interactions.
- Support groups and community participation.

### 🎨 Modern UI/UX
- Responsive design.
- Dark and light themes.
- Smooth Framer Motion animations.
- Modern card-based layouts.
- Interactive navigation.
- Mobile-friendly interface.

## 🏗️ Application Architecture

The application follows a component-based React architecture.

```text
                 MENTAL HEALTH SUPPORT
                           |
                           |
                    React Application
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
          Student        Doctor        Admin
          Portal         Portal        Portal
             |             |             |
             v             v             v
       +-----------+ +-----------+ +-----------+
       | Dashboard | | Doctor    | | Admin     |
       |           | | Portal    | | Dashboard |
       +-----------+ +-----------+ +-----------+
             |
    +--------+---------+---------+----------+
    |        |         |         |          |
    v        v         v         v          v
   Mood    Therapy   Resources  Forums    Yoga
 Tracker
    |
    v
 AI Assistant
    |
    v
 Community Support
    |
    v
 Supabase Integration
 (Optional forum backend)
```

## 🛠️ Technology Stack

### Frontend
- React 19
- JavaScript ES6+
- Vite 7
- HTML5
- CSS3

### Styling & UI
- Tailwind CSS 3
- Framer Motion
- Lucide React Icons
- Responsive Design
- Dark/Light Theme

### Routing & State Management
- React Router DOM
- React Context API
- React Hooks
- Browser Local Storage

### Backend Integration
- REST API integration structure
- Axios-based API client configuration
- JWT token handling in API requests
- Supabase JavaScript Client for forum integration

### Development Tools
- Visual Studio Code
- npm
- ESLint
- Git
- GitHub

## 📂 Project Structure

```text
Mental-Health-Support/
│
├── public/
│   └── logo1.jpeg
│
├── src/
│   │
│   ├── assets/
│   │   └── react.svg
│   │
│   ├── components/
│   │   ├── AIAssistant.jsx
│   │   ├── CTA.jsx
│   │   ├── Features.jsx
│   │   ├── Footer.jsx
│   │   ├── Hero.jsx
│   │   ├── MoodTracker.jsx
│   │   ├── Navbar.jsx
│   │   ├── SimpleCaptcha.jsx
│   │   ├── Testimonials.jsx
│   │   └── index.js
│   │
│   ├── context/
│   │   ├── AuthContext.jsx
│   │   └── ThemeContext.jsx
│   │
│   ├── layouts/
│   │   └── Layout.jsx
│   │
│   ├── lib/
│   │   └── api.js
│   │
│   ├── pages/
│   │   ├── AdminDashboard.jsx
│   │   ├── Counseling.jsx
│   │   ├── Dashboard.jsx
│   │   ├── DoctorPortal.jsx
│   │   ├── Forums.jsx
│   │   ├── Home.jsx
│   │   ├── Login.jsx
│   │   ├── Resources.jsx
│   │   ├── SupportGroups.jsx
│   │   ├── Therapy.jsx
│   │   └── Yoga.jsx
│   │
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   ├── main.jsx
│   ├── patch_admin.js
│   ├── patch_forums.js
│   ├── patch_login.js
│   └── patch_login.py
│
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── package-lock.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
│
├── README.md
├── QUICK_START.md
├── DEVELOPMENT.md
├── DESIGN_SYSTEM.md
├── BUILD_SUMMARY.md
├── DOCTOR_PORTAL_GUIDE.md
└── FORUMS_SETUP.md
```

## 🔐 Authentication & Role Management

The application provides different access experiences based on user roles.

| Role | Access |
|---|---|
| Student | Student dashboard, resources, yoga, therapy, forums |
| Doctor | Doctor dashboard and doctor portal |
| Admin | Admin dashboard and doctor management |

### Authentication Workflow

1. User opens the login/signup page.
2. User selects the appropriate account type.
3. Credentials are validated.
4. The authentication context manages the logged-in user.
5. User information is maintained using browser Local Storage.
6. Protected routes verify authentication and user roles.
7. Users are redirected to their respective dashboards.

**Note:** The uploaded frontend currently implements its demo authentication using Local Storage. The API client also contains JWT handling for backend integration. Client-side role checks alone are not sufficient for production security; authorization must also be enforced by a trusted backend.

## 🌐 Application Routes

| Route | Page | Description |
|---|---|---|
| `/` | Home | Main landing page |
| `/login` | Login | Login and signup |
| `/resources` | Resources | Mental health resources |
| `/therapy` | Therapy | Therapy information |
| `/yoga` | Yoga | Yoga and wellness |
| `/forums` | Forums | Community discussions |
| `/support-groups` | Support Groups | Community support |
| `/dashboard` | Student Dashboard | Student portal |
| `/student/dashboard` | Student Dashboard | Student portal |
| `/doctor-portal` | Doctor Portal | Doctor dashboard |
| `/doctor/dashboard` | Doctor Dashboard | Doctor portal |
| `/admin-dashboard` | Admin Dashboard | Admin portal |
| `/admin/dashboard` | Admin Dashboard | Admin portal |

## ⚙️ Installation & Setup

### Prerequisites

Install the following before running the project:

- Node.js
- npm
- Visual Studio Code
- Git

### Step 1: Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate into the project:

```bash
cd Mental-Health-Support
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Configure Environment Variables

Create a `.env` file in the root directory.

Copy the required configuration from `.env.example`.

For Supabase forum integration, configure:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Only configure services you actually intend to use.

### Step 4: Start Development Server

```bash
npm run dev
```

Open the application in your browser:

```text
http://localhost:5173
```

### Step 5: Build for Production

```bash
npm run build
```

### Step 6: Preview Production Build

```bash
npm run preview
```

## 🗄️ Database & API Integration

The uploaded repository primarily contains the React frontend.

It includes:

- Supabase client dependency for community forum integration.
- Supabase configuration template.
- API client configuration in `src/lib/api.js`.
- JWT authorization header handling.
- Local Storage-based demo authentication.

The API client is configured with the following default backend address:

```text
http://localhost:8080/api
```

To connect a backend, configure the API base URL and ensure the corresponding REST endpoints are available.

### Supabase Forum Setup

For persistent forum data:

1. Create a Supabase project.
2. Open the Supabase SQL Editor.
3. Execute the forum database setup SQL documented in `FORUMS_SETUP.md`.
4. Configure your Supabase URL and public anon key in `.env`.
5. Enable the required database policies.
6. Test creating posts, replies, and likes.

Without Supabase configuration, the forum interface can use its sample/mock data, but those interactions are not persisted across users.

## 🧪 Testing & Validation

The project includes ESLint for code-quality checks.

Run linting:

```bash
npm run lint
```

Build the application:

```bash
npm run build
```

Testing checklist:

- [ ] Home page loads correctly.
- [ ] Navigation works across pages.
- [ ] Student registration and login work.
- [ ] Doctor registration and login work.
- [ ] Admin dashboard access works.
- [ ] Protected routes redirect unauthorized users.
- [ ] Mood tracker interface displays correctly.
- [ ] Resources and wellness pages load correctly.
- [ ] Forums display posts and interactions.
- [ ] Dark and light themes work.
- [ ] Responsive layout works on mobile devices.
- [ ] Production build completes successfully.

## 🎨 Design System

The application uses a calming and accessible visual approach.

**Design highlights:**

- Soft indigo and lavender color combinations.
- Calming blue and green wellness colors.
- Rounded UI components.
- Smooth transitions and animations.
- Responsive layouts.
- Dark and light theme support.
- Consistent spacing and typography.

## 🚀 Future Enhancements

- Real-time AI-powered mental wellness chatbot.
- Backend-integrated authentication and authorization.
- Secure patient and doctor data management.
- Real-time appointment booking.
- Video counseling sessions.
- Advanced mood analytics and reports.
- Real-time community notifications.
- Enhanced doctor and admin analytics.
- Secure mental health data storage.

## ⚠️ Important Disclaimer

This project is intended for educational and wellness-support purposes. It is not a substitute for professional medical diagnosis, treatment, or emergency mental health services.

Demo credentials and browser-based authentication should not be used for real patient information or production healthcare operations.

## 👨‍💻 Project Information

**Project Name:** Mental Health Support

**Project Type:** Web-Based Mental Wellness Platform

**Frontend:** React + Vite

**Styling:** Tailwind CSS

**Routing:** React Router DOM

**Animations:** Framer Motion

**Integration:** Supabase and REST API client

**Development:** JavaScript

---

<p align="center">
  <b>💚 Your Mental Health Matters.</b>
  <br/>
  <i>Supporting healthier minds and stronger communities.</i>
</p>
