# 🎓 Proctor Calling Management System

A complete, production-ready full-stack web application for managing student attendance, tracking defaulters, and enabling parent-proctor communication in educational institutions.

## 🌟 Features

### 🔐 Multi-Role Authentication System
- **Admin/Master** - Full system control and management
- **HOD (Head of Department)** - Department-level oversight
- **Faculty** - Attendance marking and student management
- **Proctor** - Student monitoring and parent communication
- **Student** - View personal attendance and notifications

### 📊 Core Functionality

#### Student Management
- ✅ Add/Edit/Delete students with detailed information
- ✅ Roll number, contact details, parent information
- ✅ Department and semester assignment
- ✅ Profile management

#### Attendance Tracking
- ✅ Mark attendance by date and subject
- ✅ Bulk attendance upload
- ✅ Automatic attendance percentage calculation
- ✅ Attendance history and reports

#### Automatic Defaulter Detection
- ✅ Auto-flag students with < 80% attendance
- ✅ Defaulter list management
- ✅ Department-wise defaulter statistics
- ✅ Attendance trend analysis

#### Parent Communication
- ✅ Call logging and tracking
- ✅ SMS notifications (Twilio integration ready)
- ✅ Email communications
- ✅ Communication history

#### Analytics & Reporting
- ✅ Real-time dashboard statistics
- ✅ Attendance distribution charts
- ✅ Department-wise comparison
- ✅ Defaulter analytics
- ✅ Export reports

## 🛠️ Tech Stack

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Responsive design with modern features
- **JavaScript (ES6+)** - Dynamic interactions
- **Chart.js** - Data visualization
- **Fetch API** - REST API communication

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Secure authentication
- **Bcrypt** - Password hashing

### External APIs (Optional)
- **Twilio** - SMS and call integration
- **SendGrid/Nodemailer** - Email notifications

## 📋 Project Structure

```
proctor-calling-system/
├── backend/
│   ├── models/
│   │   ├── User.js                 # User schema
│   │   ├── Student.js              # Student schema
│   │   ├── Attendance.js           # Attendance schema
│   │   ├── Department.js           # Department schema
│   │   ├── Subject.js              # Subject schema
│   │   └── Communication.js        # Communication history
│   ├── routes/
│   │   ├── auth.js                 # Authentication routes
│   │   ├── students.js             # Student CRUD routes
│   │   ├── attendance.js           # Attendance routes
│   │   ├── analytics.js            # Analytics routes
│   │   ├── departments.js          # Department routes
│   │   ├── defaulters.js           # Defaulter routes
│   │   └── notifications.js        # Notification routes
│   ├── middleware/
│   │   └── auth.js                 # JWT & role-based middleware
│   ├── server.js                   # Express server setup
│   ├── package.json                # Dependencies
│   └── .env.example                # Environment variables template
│
├── frontend/
│   ├── index.html                  # Main dashboard
│   ├── pages/
│   │   ├── login.html              # Login/Register page
│   │   ├── admin-dashboard.html    # Admin panel
│   │   ├── hod-dashboard.html      # HOD panel
│   │   ├── faculty-dashboard.html  # Faculty panel
│   │   ├── proctor-dashboard.html  # Proctor panel
│   │   └── student-dashboard.html  # Student panel
│   ├── css/
│   │   ├── style.css               # Main styles
│   │   ├── dashboard.css           # Dashboard styles
│   │   ├── responsive.css          # Mobile responsive styles
│   │   └── theme.css               # Theme variables
│   ├── js/
│   │   ├── app.js                  # Main application logic
│   │   ├── auth.js                 # Authentication logic
│   │   ├── api.js                  # API integration
│   │   ├── utils.js                # Utility functions
│   │   ├── charts.js               # Chart initialization
│   │   └── storage.js              # Local storage management
│   └── assets/
│       ├── images/                 # Images and icons
│       └── fonts/                  # Custom fonts
│
├── .gitignore                      # Git ignore rules
└── README.md                       # This file
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js v14 or higher
- npm or yarn
- MongoDB (local or MongoDB Atlas)
- Modern web browser

### Backend Setup

1. **Clone and navigate to backend:**
```bash
cd backend
```

2. **Install dependencies:**
```bash
npm install
```

3. **Create environment file:**
```bash
cp .env.example .env
```

4. **Update .env with your configuration:**
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/proctor-calling
JWT_SECRET=your_super_secret_key_change_in_production_@#$%^&*()
JWT_EXPIRE=30d
CORS_ORIGIN=http://localhost:3000,http://localhost:8000
```

5. **Start MongoDB:**
```bash
mongod
```

6. **Run the server:**
```bash
# Development with auto-reload
npm run dev

# Production
npm start
```

Server runs on: `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend:**
```bash
cd frontend
```

2. **Serve using Python (recommended):**
```bash
python -m http.server 8000
```

Or using Node http-server:
```bash
npx http-server -p 8000
```

3. **Open in browser:**
```
http://localhost:8000
```

## 📚 API Endpoints

### Authentication
```
POST   /api/auth/register              # Register new user
POST   /api/auth/login                 # Login user
GET    /api/auth/me                    # Get current user
POST   /api/auth/logout                # Logout user
POST   /api/auth/forgot-password       # Request password reset
```

### Students
```
GET    /api/students                   # Get all students
POST   /api/students                   # Add new student
GET    /api/students/:id               # Get student details
PUT    /api/students/:id               # Update student
DELETE /api/students/:id               # Delete student
GET    /api/students/defaulters/list   # Get defaulter list
```

### Attendance
```
POST   /api/attendance                 # Mark attendance
GET    /api/attendance                 # Get attendance records
GET    /api/attendance/:studentId      # Get student attendance
PUT    /api/attendance/:id             # Update attendance
DELETE /api/attendance/:id             # Delete attendance record
```

### Analytics
```
GET    /api/analytics/dashboard        # Dashboard statistics
GET    /api/analytics/attendance       # Attendance analytics
GET    /api/analytics/defaulters       # Defaulter statistics
GET    /api/analytics/departments      # Department analytics
```

### Departments
```
GET    /api/departments                # Get all departments
POST   /api/departments                # Add department
PUT    /api/departments/:id            # Update department
DELETE /api/departments/:id            # Delete department
```

### Defaulters
```
GET    /api/defaulters                 # Get defaulter list
PUT    /api/defaulters/:id/status      # Update defaulter status
POST   /api/defaulters/:id/communicate # Log communication
GET    /api/defaulters/:id/history     # Get communication history
```

## 📊 Database Schemas

### User Schema
```javascript
{
  name: String,
  email: String (unique),
  password: String (hashed),
  role: 'admin' | 'hod' | 'faculty' | 'proctor' | 'student',
  department: ObjectId,
  phone: String,
  profileImage: String,
  isActive: Boolean,
  lastLogin: Date,
  createdAt: Date
}
```

### Student Schema
```javascript
{
  rollNumber: String (unique),
  name: String,
  email: String,
  phone: String,
  parentName: String,
  parentPhone: String,
  parentAlternatePhone: String,
  department: ObjectId,
  semester: Number (1-8),
  division: String,
  attendancePercentage: Number,
  totalClasses: Number,
  classesAttended: Number,
  isDefaulter: Boolean,
  assignedProctor: ObjectId,
  status: 'active' | 'inactive' | 'graduated' | 'dropped',
  createdAt: Date
}
```

### Attendance Schema
```javascript
{
  student: ObjectId,
  subject: ObjectId,
  faculty: ObjectId,
  date: Date,
  status: 'present' | 'absent' | 'late' | 'excused',
  remarks: String,
  createdAt: Date
}
```

## 👥 Demo Credentials

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@college.com | Admin@123 |
| HOD | hod@college.com | Hod@123 |
| Faculty | faculty@college.com | Faculty@123 |
| Proctor | proctor@college.com | Proctor@123 |
| Student | student@college.com | Student@123 |

## 🔒 Security Features

- ✅ JWT token-based authentication
- ✅ Password hashing with bcrypt (10 salt rounds)
- ✅ Role-based access control (RBAC)
- ✅ Protected API routes with middleware
- ✅ CORS enabled for frontend
- ✅ Input validation and sanitization
- ✅ XSS protection
- ✅ CSRF token support
- ✅ Secure password requirements
- ✅ Rate limiting (optional)

## 📱 Responsive Design

- Mobile-first approach
- Optimized for all screen sizes:
  - Desktop (1920px+)
  - Tablet (768px - 1023px)
  - Mobile (320px - 767px)
- Touch-friendly interface
- Fast loading times
- Accessible UI (WCAG 2.1)

## 🎨 UI/UX Features

- Modern gradient interface
- Smooth animations and transitions
- Interactive charts and graphs
- Real-time updates
- Toast notifications
- Modal dialogs
- Loading states
- Error handling
- Form validation
- Search and filter functionality

## 🚢 Deployment

### Backend Deployment (Heroku)

1. **Install Heroku CLI**
2. **Login to Heroku:**
```bash
heroku login
```

3. **Create Heroku app:**
```bash
heroku create your-app-name
```

4. **Set environment variables:**
```bash
heroku config:set MONGODB_URI=your_mongodb_uri
heroku config:set JWT_SECRET=your_secret_key
```

5. **Deploy:**
```bash
git push heroku main
```

### Frontend Deployment (Vercel/Netlify)

**Using Vercel:**
```bash
npm install -g vercel
vercel
```

**Using Netlify:**
```bash
npm run build
netlify deploy --prod
```

## 🤝 Contributing

1. Fork the repository
2. Create feature branch:
```bash
git checkout -b feature/AmazingFeature
```

3. Commit changes:
```bash
git commit -m 'Add AmazingFeature'
```

4. Push to branch:
```bash
git push origin feature/AmazingFeature
```

5. Open Pull Request

## 📝 License

MIT License - See LICENSE file for details

## 🆘 Support & Documentation

- **Issues:** [Report a bug](https://github.com/methesanjana/proctor-calling-system/issues)
- **Discussions:** [Join discussions](https://github.com/methesanjana/proctor-calling-system/discussions)
- **Wiki:** [Read the wiki](https://github.com/methesanjana/proctor-calling-system/wiki)

## 🗺️ Roadmap

- [ ] Mobile app (React Native)
- [ ] AI attendance prediction
- [ ] Real-time notifications (WebSocket)
- [ ] Video call integration
- [ ] Advanced analytics dashboard
- [ ] Multi-language support
- [ ] Dark mode theme
- [ ] Biometric attendance
- [ ] Mobile push notifications
- [ ] Offline functionality (PWA)

## 🙏 Acknowledgments

- Twilio for communication APIs
- MongoDB for database
- Express.js community
- Chart.js for visualizations
- Font Awesome for icons
- All contributors and testers

## 👨‍💻 Author

**Development Team**
- Created by: Sanjana
- Year: 2026

---

**Made with ❤️ for Educational Institutions**

*Last Updated: May 9, 2026*
