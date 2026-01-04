# Stay Delivered Web Admin Portal
## Product Requirements Document (PRD)

**Version:** 1.0
**Last Updated:** January 2026
**Status:** Draft - Pending Approval

---

## 1. Executive Summary

### 1.1 Vision

The Stay Delivered Web Admin Portal is a comprehensive management platform that empowers golf course administrators and platform operators to efficiently manage the Stay Delivered food ordering ecosystem. This web-based solution complements the existing mobile application by providing robust tools for course management, real-time order monitoring, menu configuration, staff coordination, and business analytics.

### 1.2 Product Overview

| Aspect | Description |
|--------|-------------|
| **Product Type** | Responsive Web Application |
| **Primary Platform** | Desktop browsers, tablet-optimized |
| **Target Users** | Super Admins, Golf Course Administrators |
| **Technology** | Next.js (React), Firebase Backend |
| **Relationship** | Administrative companion to Stay Delivered mobile app |

### 1.3 Business Objectives

1. **Enable Multi-Course Scalability** - Provide a centralized platform for managing multiple golf courses under a single ecosystem
2. **Streamline Operations** - Give course administrators tools to manage menus, staff, and orders efficiently
3. **Real-Time Visibility** - Offer live order tracking and status monitoring for operational excellence
4. **Revenue Enablement** - Support payment processing and financial management for course operations
5. **Data-Driven Decisions** - Provide analytics and reporting for business insights

---

## 2. Problem Statement

### 2.1 Current Challenges

**For Golf Courses:**
- No centralized system to manage food service operations
- Limited visibility into order flow and delivery efficiency
- Manual processes for menu updates and pricing changes
- Difficulty coordinating cart staff schedules and assignments
- No analytics to understand customer preferences or peak times

**For Platform Operators:**
- No way to onboard and manage multiple golf courses
- Lack of platform-wide visibility and analytics
- Manual processes for course setup and configuration
- No centralized payment management across courses

### 2.2 Solution

The Web Admin Portal addresses these challenges by providing:
- A unified dashboard for real-time order monitoring
- Self-service tools for menu and pricing management
- Staff management and scheduling capabilities
- Course configuration and settings control
- Platform-wide oversight for super administrators
- Integrated analytics and reporting

---

## 3. User Personas

### 3.1 Super Admin (Platform Operator)

**Profile:**
- Platform owner or operations manager
- Responsible for overall platform health
- Manages relationships with golf courses
- Needs visibility across all courses

**Goals:**
- Onboard new golf courses efficiently
- Monitor platform-wide performance
- Configure global settings (payment gateways, notification templates)
- Ensure quality service across all courses
- Track revenue and platform growth

**Pain Points:**
- Managing multiple courses manually is time-consuming
- Lack of unified view across all operations
- Difficulty identifying underperforming courses
- No centralized configuration management

**Key Tasks:**
- Add/approve new golf courses
- Assign course administrators
- View aggregate analytics
- Configure platform settings
- Monitor platform health

---

### 3.2 Golf Course Administrator

**Profile:**
- Golf course F&B manager or operations director
- Responsible for their course's food service operations
- Manages cart staff and menu offerings
- Reports to course ownership/management

**Goals:**
- Maximize food service revenue
- Ensure timely order fulfillment
- Manage staff efficiently
- Keep menu current and properly priced
- Understand customer ordering patterns

**Pain Points:**
- No real-time visibility into active orders
- Manual menu updates are error-prone
- Difficulty tracking staff performance
- Limited insights into popular items and peak times
- No easy way to manage provider accounts

**Key Tasks:**
- Monitor live order feed
- Update menu items and prices
- Manage provider (cart staff) accounts
- Configure course operating hours
- View order history and performance

---

## 4. User Stories & Acceptance Criteria

### 4.1 Authentication & Access

#### US-001: Admin Login
**As a** course admin or super admin
**I want to** log into the web portal securely
**So that** I can access my administrative functions

**Acceptance Criteria:**
- [ ] Email/password login form is displayed
- [ ] Invalid credentials show appropriate error message
- [ ] Successful login redirects to role-appropriate dashboard
- [ ] Session persists across browser refreshes
- [ ] Logout button terminates session

#### US-002: Password Reset
**As an** admin who forgot my password
**I want to** reset my password via email
**So that** I can regain access to my account

**Acceptance Criteria:**
- [ ] "Forgot password" link on login page
- [ ] Email input form for password reset request
- [ ] Reset email sent within 2 minutes
- [ ] Reset link expires after 24 hours
- [ ] New password can be set via reset link

#### US-003: Role-Based Access
**As the** system
**I want to** restrict features based on user role
**So that** users only see relevant functionality

**Acceptance Criteria:**
- [ ] Super Admin sees platform-wide features
- [ ] Course Admin sees only their course's features
- [ ] Unauthorized access attempts are blocked
- [ ] Role is determined from user profile in Firestore

---

### 4.2 Super Admin Features

#### US-004: Platform Dashboard
**As a** super admin
**I want to** see a high-level platform overview
**So that** I can monitor overall platform health

**Acceptance Criteria:**
- [ ] Total active courses displayed
- [ ] Total orders today across all courses
- [ ] Total active providers displayed
- [ ] Platform-wide revenue (if payment integrated)
- [ ] Data refreshes in real-time

#### US-005: Course Management
**As a** super admin
**I want to** add and manage golf courses
**So that** I can grow the platform

**Acceptance Criteria:**
- [ ] List of all courses with status (active/inactive)
- [ ] Add new course form (name, address, contact info)
- [ ] Edit existing course details
- [ ] Activate/deactivate courses
- [ ] Assign course admin to a course

#### US-006: Course Admin Assignment
**As a** super admin
**I want to** create and assign course admin accounts
**So that** courses can be self-managed

**Acceptance Criteria:**
- [ ] Create new course admin account with email
- [ ] Assign admin to specific course(s)
- [ ] Remove admin access from courses
- [ ] View list of all course admins

---

### 4.3 Course Admin Features

#### US-007: Course Dashboard
**As a** course admin
**I want to** see my course's current status
**So that** I can monitor daily operations

**Acceptance Criteria:**
- [ ] Orders today count displayed
- [ ] Pending orders count highlighted
- [ ] Active providers on duty shown
- [ ] Quick action buttons (view orders, manage menu)
- [ ] Data updates in real-time

#### US-008: Real-Time Order Feed
**As a** course admin
**I want to** see live order updates
**So that** I can monitor order flow in real-time

**Acceptance Criteria:**
- [ ] New orders appear instantly without page refresh
- [ ] Orders show status (pending, accepted, preparing, delivering, completed)
- [ ] Order details include items, customer name, location
- [ ] Orders sortable by time, status
- [ ] Visual/audio notification for new orders

#### US-009: Order Details View
**As a** course admin
**I want to** view complete order information
**So that** I can understand order context

**Acceptance Criteria:**
- [ ] Customer name and contact visible
- [ ] Ordered items with quantities and prices shown
- [ ] Current customer location on map
- [ ] Assigned provider information displayed
- [ ] Full conversation/chat history accessible
- [ ] Order timestamps visible

#### US-010: Order History
**As a** course admin
**I want to** view past orders
**So that** I can reference historical data

**Acceptance Criteria:**
- [ ] Searchable order history list
- [ ] Filter by date range
- [ ] Filter by order status
- [ ] Filter by provider
- [ ] Export capability (Phase 2)

---

### 4.4 Menu Management

#### US-011: Manage Categories
**As a** course admin
**I want to** organize menu items into categories
**So that** the menu is well-structured

**Acceptance Criteria:**
- [ ] Create new category (name, description, display order)
- [ ] Edit existing categories
- [ ] Delete categories (with confirmation)
- [ ] Reorder categories via drag-and-drop
- [ ] Categories reflect in provider's mobile app

#### US-012: Manage Menu Items
**As a** course admin
**I want to** add and edit menu items
**So that** offerings are current and accurate

**Acceptance Criteria:**
- [ ] Create item (name, description, price, category)
- [ ] Upload item image
- [ ] Edit existing items
- [ ] Delete items (with confirmation)
- [ ] Set item availability (in stock/out of stock)
- [ ] Changes reflect immediately in mobile app

#### US-013: Quick Availability Toggle
**As a** course admin
**I want to** quickly toggle item availability
**So that** I can respond to inventory changes rapidly

**Acceptance Criteria:**
- [ ] Toggle switch on item list view
- [ ] Instant update without page reload
- [ ] Visual indicator for unavailable items
- [ ] Bulk toggle for multiple items (optional)

---

### 4.5 Staff Management

#### US-014: Provider List
**As a** course admin
**I want to** see all my cart staff
**So that** I know who is on my team

**Acceptance Criteria:**
- [ ] List of all providers for this course
- [ ] Show active/inactive status
- [ ] Display contact information
- [ ] Show last active timestamp

#### US-015: Create Provider Account
**As a** course admin
**I want to** create accounts for new cart staff
**So that** they can access the provider app

**Acceptance Criteria:**
- [ ] Create account form (name, email, phone)
- [ ] Generate temporary password or send invite
- [ ] Provider automatically linked to this course
- [ ] Email sent with login instructions

#### US-016: Manage Provider Access
**As a** course admin
**I want to** activate/deactivate provider accounts
**So that** I can control who has access

**Acceptance Criteria:**
- [ ] Activate provider toggle
- [ ] Deactivate provider toggle
- [ ] Deactivated providers cannot log in
- [ ] Confirmation before deactivation

---

### 4.6 Course Settings

#### US-017: Course Profile
**As a** course admin
**I want to** update my course information
**So that** it displays correctly to users

**Acceptance Criteria:**
- [ ] Edit course name
- [ ] Edit address and contact info
- [ ] Upload course logo
- [ ] Save changes persist to Firestore

#### US-018: Operating Hours
**As a** course admin
**I want to** set operating hours
**So that** orders are only accepted during business hours

**Acceptance Criteria:**
- [ ] Set hours for each day of week
- [ ] Mark days as closed
- [ ] Hours displayed to consumers
- [ ] Orders blocked outside operating hours

---

## 5. Success Metrics & KPIs

### 5.1 Platform Metrics (Super Admin)

| Metric | Description | Target |
|--------|-------------|--------|
| Course Onboarding Rate | New courses added per month | Track growth |
| Platform Uptime | Web portal availability | 99.5% |
| Active Courses | Courses with orders in last 7 days | >80% of onboarded |
| Admin Adoption | Course admins logging in weekly | >70% |

### 5.2 Course Metrics (Course Admin)

| Metric | Description | Target |
|--------|-------------|--------|
| Order Visibility | Time from order to admin viewing | <30 seconds |
| Menu Update Frequency | Menu changes per week | Track baseline |
| Provider Management | Staff accounts created/managed | Track usage |
| Dashboard Engagement | Daily admin logins | >5 per course |

### 5.3 User Experience Metrics

| Metric | Description | Target |
|--------|-------------|--------|
| Page Load Time | Initial dashboard load | <3 seconds |
| Real-time Latency | Order update delay | <2 seconds |
| Error Rate | Failed operations | <1% |
| Mobile Responsiveness | Usable on tablets | 100% |

---

## 6. Scope Definition

### 6.1 MVP Scope (Phase 1)

**In Scope:**
- Authentication (email/password, password reset)
- Role-based access (Super Admin, Course Admin)
- Super Admin: Course and admin management
- Course Admin: Dashboard with real-time orders
- Menu management (categories, items, availability)
- Staff management (create, activate/deactivate providers)
- Course settings (profile, operating hours)
- Responsive design (desktop, tablet, mobile)

**Out of Scope (Phase 2+):**
- Payment processing and Stripe integration
- Analytics and reporting dashboards
- Push notification management
- Promotional codes and discounts
- Inventory tracking
- Multi-language support
- Advanced scheduling and shifts

### 6.2 Phase 2 Scope (Future)

- Stripe Connect for multi-vendor payments
- Comprehensive analytics dashboards
- Export to CSV/PDF
- Provider performance metrics
- Customer insights and trends
- Platform-wide revenue reporting

---

## 7. Assumptions & Constraints

### 7.1 Assumptions

1. **Firebase Backend** - The existing Firebase infrastructure (Auth, Firestore, Storage) will be extended and shared with the web portal
2. **User Base** - Initial deployment targets course administrators familiar with web-based tools
3. **Connectivity** - Users have reliable internet access for real-time features
4. **Mobile App Compatibility** - Changes to Firestore structure are backward-compatible with existing mobile app
5. **Browser Support** - Modern browsers (Chrome, Firefox, Safari, Edge) are supported

### 7.2 Constraints

1. **Budget** - Solution must leverage existing Firebase infrastructure to minimize costs
2. **Timeline** - MVP must be deployable before peak golf season
3. **Team** - Development resources are limited; prioritize essential features
4. **Integration** - Must not break existing mobile app functionality
5. **Data Privacy** - Must comply with GDPR/CCPA for user data handling

### 7.3 Dependencies

1. Firebase project with existing collections (users, courses, orders, etc.)
2. Firebase Authentication configured for email/password
3. Existing mobile app for consumer/provider interaction
4. Google Maps API access for location visualization

---

## 8. Appendix

### 8.1 Glossary

| Term | Definition |
|------|------------|
| Super Admin | Platform-level administrator managing all courses |
| Course Admin | Golf course staff managing their specific course |
| Provider | Cart staff/attendant using mobile app to fulfill orders |
| Consumer | Golfer using mobile app to place orders |
| Firestore | Firebase's NoSQL real-time database |

### 8.2 Related Documents

- [Technical Specification](./TECHNICAL_SPEC.md)
- [Feature Specification](./FEATURE_SPEC.md)
- [Mobile App Feature Specification](../featurespecification.md)

---

**Document Approval:**

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Product Owner | | | |
| Technical Lead | | | |
| Stakeholder | | | |
