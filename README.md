# CarRental - Modern Car Rental Platform


## 📋 About the Project

**CarRental** is a fully-featured car rental web application that streamlines the process of renting vehicles for personal or business use. The platform provides an intuitive, responsive interface that enables users to:

- 🚗 Browse a diverse fleet of vehicles with detailed specifications
- 📅 Reserve cars with flexible pickup and drop-off dates
- 💰 Compare pricing and vehicle options
- 📍 Select convenient pickup and drop-off locations
- ⭐ View customer testimonials and ratings
- 📞 Access customer support and FAQ sections
- 👥 Learn about the team and company information

The application emphasizes user experience with a clean, modern design and smooth navigation across multiple pages.

👉 **[Live Demo](https://car-rental-main.netlify.app/)**

---

## 🛠️ Technologies Used

### Frontend Framework
**React JS (v18.2.0)**
- **Why React?** 
  - Component-based architecture allows for reusable, maintainable UI elements
  - Virtual DOM ensures efficient re-rendering and optimal performance
  - Large ecosystem and community support for rapid development
  - Perfect for building interactive, dynamic user interfaces
  - Excellent state management capabilities for handling complex UI logic

### Styling
**Sass/SCSS**
- **Why Sass?**
  - Variables and nesting reduce code duplication and improve maintainability
  - Mixins enable reusable style patterns across the application
  - Better organization with modular file structure (component-based SCSS files)
  - Easier to manage color schemes and design consistency
  - Preprocessor features like functions and operations enhance CSS capabilities

### Routing
**React Router DOM (v6.8.0)**
- **Why React Router?**
  - Enables seamless single-page application (SPA) navigation without page reloads
  - Dynamic route matching and nested routing support
  - URL synchronization allows users to bookmark and share specific pages
  - Improved SEO and browser history management

### Date Handling
**React DatePicker (v4.10.0)**
- **Why React DatePicker?**
  - Provides user-friendly calendar interface for selecting pickup/drop-off dates
  - Customizable date range selection prevents invalid bookings
  - Mobile-responsive design enhances mobile user experience
  - Integrates seamlessly with React components

### Testing
**React Testing Library (v13.4.0)** & **Jest**
- **Why React Testing Library?**
  - Encourages testing from the user's perspective rather than implementation details
  - Promotes writing accessible and maintainable tests
  - Ensures components work correctly across different scenarios

### Build & Development
**React Scripts (v5.0.1)**
- **Why React Scripts?**
  - Zero-configuration development environment via Create React App
  - Handles webpack, Babel, and other build tools automatically
  - Simplifies the setup process and allows focus on feature development

---

## 📁 Project Structure

```
carrental/
├── public/
│   └── index.html                 # Main HTML entry point
├── src/
│   ├── App.js                     # Root component
│   ├── index.js                   # React DOM rendering
│   ├── components/                # Reusable UI components
│   │   ├── Navbar.jsx
│   │   ├── Hero.jsx
│   │   ├── PickCar.jsx
│   │   ├── BookCar.jsx
│   │   ├── PlanTrip.jsx
│   │   ├── ChooseUs.jsx
│   │   ├── Testimonials.jsx
│   │   ├── Faq.jsx
│   │   ├── Download.jsx
│   │   ├── Footer.jsx
│   │   └── CarData.js             # Vehicle database/data
│   ├── Pages/                     # Full page components
│   │   ├── Home.jsx
│   │   ├── About.jsx
│   │   ├── Models.jsx
│   │   ├── Team.jsx
│   │   ├── Contact.jsx
│   │   └── TestimonialsPage.jsx
│   ├── images/                    # Static image assets
│   └── styles/                    # SCSS stylesheets
│       ├── styles.scss            # Main stylesheet
│       └── [Component]Styles/     # Component-specific styles
└── package.json                   # Dependencies and scripts
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/carrental.git
   cd carrental
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```
   The application will open at `http://localhost:3000`

### Available Scripts

- `npm start` - Runs the app in development mode
- `npm build` - Builds the app for production
- `npm test` - Launches the test suite
- `npm eject` - Ejects from Create React App (irreversible)

---

## 🎨 Key Features

✨ **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices

🎯 **User-Friendly Interface** - Intuitive navigation and clear call-to-action buttons

🔍 **Vehicle Browsing** - Explore a wide variety of cars with detailed specifications

📅 **Easy Booking** - Streamlined reservation process with date picker

💬 **Customer Testimonials** - Real feedback from satisfied customers

❓ **FAQ Section** - Common questions and answers for customer support

📱 **Download App** - Information about mobile application availability

👥 **Team Page** - Meet the CarRental team and company information

---

## 🖼️ Screenshots


