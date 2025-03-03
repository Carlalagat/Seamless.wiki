# Project Deliverables

## Overview
This document lists all the deliverables for the Seamless web application. It covers both frontend and backend components with clear definitions for each module or endpoint.

## Frontend Deliverables

### Main Pages
#### Home (Landing) Page:
- Hero section with measurement tutorial video
- Responsive navigation bar (links: Home, About, Find Garments, Find Tailors, Contact Us)
- Call-to-action (CTA) buttons
- Footer with quick links, social media icons, and legal information

#### About Page:
- Company background, mission, and vision
- Supporting visuals (images/infographics) that match Figma assets

#### Find Garments Page:
- Gallery of garment designs (thumbnails and descriptions) from tailor portfolios

#### Find Tailors Page:
- Search and filtering interface for tailors
- Detailed tailor profile cards with portfolios, ratings, and reviews

#### Contact Us Page:
- Responsive contact form (name, email, subject, message)
- Display of company contact details and (optional) map integration

### Authentication Pages
#### Register Page:
- Role-based registration (client, tailor, admin)
- Integration with backend for data submission and email confirmation

#### Login Page:
- Role-based login with redirection to respective dashboards
- Error handling and session management

#### Forget Password / Reset Password Pages:
- Form to request a reset link via email
- Secure token-based reset functionality

### Role-Based Dashboards and Submodules
#### Client Dashboard:
- Key pages (e.g., “My Orders”, “Profile”) – design and functionality to be defined

#### Tailor Dashboard:
- (Assigned to Glory)
- Modules for managing design uploads, orders, and client communications

#### Admin Dashboard:
- (Assigned to Shem)
- Modules for user management, order oversight, dispute resolution, and content updates

#### Order Tracking Module:
- (Assigned to George and Anne)
- Dynamic dashboard showing current order status and order history

#### Self-Measurement Module:
- (Assigned to Kelly and Ham)
- Interactive page with instructional multimedia and measurement input forms

#### Design Selection & Order Placement Module:
- (Assigned to Abel)
- Interface to select designs from tailor portfolios and place orders
- Integration of previously captured self-measurements for sizing

## Backend Deliverables

### Authentication & User Management Endpoints
#### Registration Endpoint:
- Handles new user registration for all roles (client, tailor, admin)
- Data validation, role assignment, and initial email confirmation

#### Login Endpoint:
- Secure login with role-based token generation (JWT or similar)
- Session management and error handling

#### Password Recovery Endpoints:
- **Forget Password:** Accepts user requests and sends reset link via email
- **Reset Password:** Validates tokens and updates the user password

#### Token Generation & Security:
- Secure token generation and verification process across endpoints

#### User Verification & Email Confirmation:
- Endpoint(s) for verifying new user registrations via email confirmation

### Database & Integration
#### Database Schema Design:
- User tables with role-based fields
- Relations for storing measurement data, tailor portfolios, orders, etc.

#### Email Service Integration:
- Integration with third-party email service (SMTP or API) for password reset and email verification

#### API Documentation & Testing:
- Detailed API documentation
- Unit and integration tests for all endpoints
