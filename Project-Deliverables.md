# Project Deliverables

## Overview
This project delivers a complete custom-tailoring platform with both Frontend and Backend components. The system is built using Vue.js, Pinia, and Tailwind CSS (Frontend) and a secure API-based backend with role-based authentication. The UI follows the designs as provided in the Figma file (*seamlessdesign*).

## Frontend Deliverables

### Main Pages
- **Home (Landing) Page**
  - Hero section with measurement tutorial video
  - Responsive navigation bar (links to About, Find Garments, Find Tailors, Contact Us)
  - Footer with quick links, social media, and legal info
- **About Page**
  - Company background, mission, and vision
  - Visual elements (images/infographics) matching Figma assets
- **Find Garments Page**
  - Catalog of garment designs (thumbnails, descriptions)
  - Filtering and sorting functionality
- **Find Tailors Page**
  - Dynamic search and filtering of tailor profiles
  - Detailed tailor profile cards with portfolios, ratings, and reviews
- **Contact Us Page**
  - Responsive contact form with fields (name, email, subject, message)
  - Company contact information and (optional) map integration
  - Social media links

### Authentication & Role-Based Pages
- **Authentication Pages**
  - Register, Login, Forget Password, Reset Password pages
  - Role-based login for user types: Client, Tailor, and Admin
- **Role-Specific Dashboards**
  - **Client Dashboard:** (e.g., "My Orders", "Profile", etc.)
  - **Tailor Dashboard:**  
    - (Assigned to Glory) for design uploads, order management, and client communications
  - **Admin Dashboard:**  
    - (Assigned to Shem) for user management, order oversight, dispute resolution, and content updates
  - **Order Tracking Module:**  
    - (Assigned to George & Anne) for real-time order statuses and historical order data
  - **Self-Measurement Module:**  
    - (Assigned to Kelly & Ham) for interactive measurement guidance and form validations
  - **Design Selection & Order Placement Module:**  
    - (Assigned to Abel) for selecting designs from tailor portfolios, integrating measurement data, and processing orders

## Backend Deliverables

### Core API Endpoints
- **User Registration Endpoint**
  - Validate and store user data for Clients, Tailors, and Admins
  - Role assignment during registration
- **User Login Endpoint**
  - Secure, role-based authentication with token generation
- **Password Recovery Endpoints**
  - Forget Password: Accept requests and trigger secure reset emails
  - Reset Password: Validate tokens and update user passwords
- **Token Generation & Security**
  - Implementation of JWT (or similar) protocols for session management
- **User Verification & Email Confirmation**
  - Email confirmation workflow for new registrations

### Supporting Deliverables
- **Database Schema**
  - Robust design for user management with proper relations and role-based access
- **Email Service Integration**
  - Integration of third-party email service (SMTP/API) for sending reset links and verification emails
- **API Documentation**
  - Complete documentation of all endpoints and integration tests