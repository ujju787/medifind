# MediFind - Hospital Management & Appointment Finder

A modern, responsive web application that helps users discover hospitals, find specialized doctors, and book medical appointments seamlessly. Built with HTML, CSS (Tailwind), and vanilla JavaScript.

## 📋 Project Overview

**MediFind** is a user-friendly healthcare platform developed for the Webathon 2026 competition. It provides an intuitive interface for:

- **Discovering Hospitals**: Search and filter hospitals by availability, specialty, rating, and budget
- **Finding Doctors**: Browse specialist doctors with detailed profiles (experience, rating, hospital affiliation)
- **Booking Appointments**: Book appointments with doctors through an interactive modal
- **Managing Appointments**: View and track upcoming and past appointments

The project follows a modern, clean design approach using Tailwind CSS with a professional color scheme and smooth animations.

---

## 🎯 Key Features

### Hospital Discovery
- **Smart Search**: Search hospitals by name or location
- **Advanced Filters**:
  - Availability (Today, 24/7)
  - Medical Specialty (Cardiology, Dermatology, Neurology, Pediatrics, Orthopedics)
  - Minimum Rating (1-5 stars)
  - Budget Range (Affordable, Mid-range, Premium)
- **Location-Based Search**: "Search Nearby" feature to sort hospitals by proximity
- **Responsive Grid**: Results display in a 1-column (mobile) or 2-column (tablet+) layout

### Doctor Discovery
- **Specialty Filtering**: Browse doctors by medical specialty
- **Experience Filtering**: Filter by experience level (5-10 years, 10+ years)
- **Detailed Profiles**: Each doctor shows:
  - Name and specialty
  - Affiliated hospital
  - Years of experience
  - Star rating
  - Professional photo

### Appointment Management
- **Easy Booking**: One-click booking with modal form
- **Flexible Scheduling**: Select date and time for appointments
- **Patient Information**: Store patient details (name, email, phone)
- **Appointment Tracking**: View upcoming appointments with details
  - Doctor name and specialty
  - Hospital information
  - Appointment date and time
  - Patient name
- **Appointment History**: Track past appointments

### User Authentication
- **Login System**: Email and password-based authentication
- **Secure Session**: Token-based authentication with localStorage
- **Backend Integration**: Connects to Java Spring Boot API
- **Error Handling**: User-friendly error messages

---

## 🛠️ Tech Stack

### Frontend
- **HTML5**: Semantic markup
- **CSS3**: Tailwind CSS framework (via CDN)
- **JavaScript**: Vanilla JS (no frameworks) for dynamic functionality
- **Icons**: Font Awesome 6.4.0
- **Fonts**: Plus Jakarta Sans (Google Fonts)
- **Responsive Design**: Mobile-first approach

### Backend Integration
- **API Endpoint**: `http://localhost:8080/api/login`
- **Communication**: RESTful API with JSON
- **Authentication**: JWT token-based
- **Storage**: LocalStorage for session management

---

## 📁 Project Structure

```
frontend/
├── index.html          # Main hospital discovery page
├── doctors.html        # Doctor discovery & filtering page
├── appointments.html   # User's appointment management page
├── login.html          # Login/authentication page
└── README.md          # Project documentation
```

### File Descriptions

| File | Purpose |
|------|---------|
| **index.html** | Home page - Hospital search, filtering, and booking interface |
| **doctors.html** | Dedicated page for searching and discovering doctors by specialty |
| **appointments.html** | User dashboard showing upcoming and past appointments |
| **login.html** | Authentication page for user login with backend integration |

---

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Java Spring Boot backend running on `localhost:8080`
- No build tools required - pure vanilla HTML/CSS/JS

### Running the Application

1. **Clone or extract the project**
   ```bash
   cd frontend
   ```

2. **Start a local server** (recommended)
   - Using Python 3:
     ```bash
     python -m http.server 8000
     ```
   - Using Node.js (with http-server):
     ```bash
     npx http-server
     ```
   - Using VS Code Live Server extension

3. **Open in browser**
   - Navigate to `http://localhost:8000` (or your server's port)

4. **Ensure backend is running**
   - The backend Java Spring Boot server should be running on `localhost:8080`
   - The login functionality will fail if the backend is not available

---

## 📖 Usage Guide

### 1. Browsing Hospitals
- Go to the home page (index.html)
- Use the sidebar filters to narrow down hospitals:
  - Select availability preferences
  - Choose medical specialty
  - Set minimum rating threshold
  - Select budget range
- Click "Search" or use "Search Nearby" for location-based results
- Results appear in a responsive grid

### 2. Browsing Doctors
- Navigate to the "Doctors" page
- Search by doctor name or specialty
- Filter by:
  - Medical specialty
  - Years of experience
- Click "View Profile" (button available for future enhancement)

### 3. Booking Appointments
- Click the "Book Now" button on a hospital/doctor card
- The booking modal appears with:
  - Doctor/Hospital information
  - Date picker (default: today)
  - Time selection
  - Patient information form
- Fill in details and confirm booking
- Success overlay confirms the booking

### 4. Managing Appointments
- Go to "My Appointments" page
- View upcoming appointments with:
  - Date and time
  - Doctor and specialty
  - Hospital location
  - Patient information
- Switch between "Upcoming" and "Past History" tabs (tab feature present)

### 5. User Authentication
- Click "Login" in the navigation
- Enter credentials
- Backend validates and returns JWT token
- Token stored in localStorage
- Automatic redirect to homepage on success

---

## 💾 Data Structure

### Hospital/Doctor Object
```javascript
{
  id: 1,
  name: "Apollo General Hospital",
  doctorName: "Dr. Arunima Singh",
  specialty: "Cardiology",
  rating: 4.8,
  available24_7: true,
  availableToday: true,
  budgetLevel: 2, // 1 = $, 2 = $$, 3 = $$$
  image: "https://...",
  hospitalName: "Apollo General Hospital"
}
```

### Doctor Object
```javascript
{
  id: 1,
  name: "Dr. Arunima Singh",
  specialty: "Cardiologist",
  hospital: "Apollo General Hospital",
  exp: 12, // Years of experience
  rating: 4.8,
  img: "https://..."
}
```

---

## 🎨 Design Features

### Color Scheme
- **Primary**: `#0ea5e9` (Sky Blue)
- **Primary Dark**: `#0284c7` (Darker Blue)
- **Primary Light**: `#e0f2fe` (Light Blue)
- **Secondary**: `#0f172a` (Dark Slate)
- **Background**: `#f1f5f9` (Light Gray)

### UI Components
- **Cards**: Clean, shadowed cards with hover effects
- **Modals**: Smooth overlay modals with animations
- **Buttons**: Interactive buttons with loading states
- **Inputs**: Styled form fields with focus states
- **Filters**: Checkbox and radio button filters
- **Responsive Layout**: Sidebar (desktop) and full-width (mobile)

### Animations
- Modal fade-in/out with scale transform
- Button loading spinner
- Success state animations
- Smooth color transitions
- Hover effects on interactive elements

---

## 🔌 Backend Integration

### Login Endpoint
- **URL**: `http://localhost:8080/api/login`
- **Method**: POST
- **Request Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "password123"
  }
  ```
- **Success Response** (200):
  ```json
  {
    "success": true,
    "token": "jwt_token_here",
    "message": "Login successful"
  }
  ```
- **Error Response** (401):
  ```json
  {
    "success": false,
    "message": "Invalid credentials"
  }
  ```

### Token Management
- Token stored in `localStorage` as `medifind_token`
- User email stored in `localStorage` as `medifind_user`
- Token can be used for authenticated API requests

---

## 📱 Responsive Design

### Breakpoints
- **Mobile**: < 640px (Single column layouts)
- **Tablet**: 640px - 1024px (Optimized two-column)
- **Desktop**: > 1024px (Full featured layout with sidebar)

### Responsive Features
- Sidebar filters collapse on mobile
- Grid adjusts columns based on screen size
- Navigation bar adapts for smaller screens
- Forms and modals scale appropriately

---

## 🔒 Security Considerations

- Passwords transmitted via HTTPS (ensure backend uses HTTPS in production)
- JWT token stored in localStorage (consider using httpOnly cookies for production)
- Form validation on client-side (backend validation required)
- CORS headers needed for cross-origin requests

---

## 🛣️ Navigation Map

```
Login (login.html)
    ↓
Home (index.html) ← Search & Book Hospitals
    ├── Doctors (doctors.html) ← Browse Specialists
    ├── Appointments (appointments.html) ← View Bookings
    └── Login (login.html) ← Re-login or Logout
```

---

## 🎓 Mock Data

The application includes mock databases for testing:

### Hospitals Database
- Apollo General Hospital
- CityCare Medical Center
- Sunrise Pediatric Clinic
- Metro Neurology Institute
- SkinCare Clinic
- Heart Care Medical Center

### Doctors Database
- Dr. Arunima Singh (Cardiologist)
- Dr. Bhanushankar (Orthopedics)
- Dr. Harimohan Dubey (Pediatrician)
- Dr. Harsh Kumar (Neurologist)
- Dr. Jahangir Bhabha (Dermatologist)

These are hardcoded in JavaScript and can be replaced with API calls to the backend.

---

## 🚧 Future Enhancements

- [ ] Connect hospital/doctor data to backend API
- [ ] Implement appointment storage in database
- [ ] Add payment integration
- [ ] Email notifications for appointments
- [ ] User profile management
- [ ] Doctor review and rating system
- [ ] Prescription and medical records access
- [ ] Multi-language support
- [ ] Dark mode toggle
- [ ] Real-time availability updates

---

## 🐛 Known Issues

- Booking modal success overlay needs proper callback to backend
- Mock data is hardcoded (needs API integration)
- No data persistence (appointments not saved)
- Filter reset clears search but doesn't update results immediately on some browsers

---

## 📄 License

This project is part of Webathon 2026 competition.

---

## 👥 Contributors

- Frontend Developer: [Your Name]
- Backend Developer: [Backend Team]

---

## 📞 Support

For issues or questions, refer to the WEBATHON 2026.pdf for competition guidelines and contact information.

---

## 🗂️ File Sizes & Performance

| File | Size | Lines |
|------|------|-------|
| index.html | ~15KB | 600+ |
| doctors.html | ~8KB | 350+ |
| appointments.html | ~10KB | 400+ |
| login.html | ~8KB | 350+ |

All files use CDN for dependencies (Tailwind, Font Awesome, Google Fonts).

---

**Last Updated**: February 2026  
**Status**: Development Complete (Frontend)
