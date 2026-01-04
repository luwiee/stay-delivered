# Stay Delivered Web Admin Portal
## Feature Specification

**Version:** 1.0
**Last Updated:** January 2026
**Status:** Draft - Pending Approval

---

## 1. Executive Summary

The Stay Delivered Web Admin Portal is a responsive web application that provides comprehensive management tools for the Stay Delivered golf course food ordering platform. It enables Super Admins to manage the multi-course platform and Golf Course Admins to manage their individual course operations including real-time order monitoring, menu management, and staff coordination.

### Core Value Proposition

- **Centralized Management** - Single dashboard for all course operations
- **Real-Time Visibility** - Live order tracking and status updates
- **Self-Service Configuration** - Course admins manage their own menus and staff
- **Platform Scalability** - Super admins can onboard and manage multiple courses

---

## 2. Core User Flows

### 2.1 Super Admin Journey

#### Initial Setup Flow
```
Login → Platform Dashboard → Add New Course → Assign Course Admin → Configure Settings
```

**Step-by-Step:**
1. Super Admin logs in with email/password
2. Views platform-wide dashboard with aggregate metrics
3. Navigates to Course Management
4. Adds new golf course (name, address, contact info)
5. Creates course admin account or assigns existing admin
6. Course is now active and ready for configuration

#### Daily Operations Flow
```
Login → Dashboard Overview → Review Platform Metrics → Address Issues → Monitor Courses
```

### 2.2 Course Admin Journey

#### First-Time Setup Flow
```
Login → Welcome Screen → Course Profile Setup → Menu Categories → Menu Items → Provider Setup
```

**Step-by-Step:**
1. Course Admin receives invite email with temporary password
2. Logs in and changes password
3. Views welcome/onboarding wizard
4. Completes course profile (logo, hours, contact)
5. Creates menu categories (Food, Beverages, Accessories)
6. Adds menu items with prices and images
7. Creates provider accounts for cart staff
8. Course is ready to receive orders

#### Daily Operations Flow
```
Login → Dashboard → Monitor Live Orders → Update Availability → Manage Staff
```

**Step-by-Step:**
1. Course Admin logs in at start of shift
2. Dashboard shows today's orders, pending count, active providers
3. Real-time order feed updates automatically
4. Clicks order to see details and customer location
5. Toggles item availability as inventory changes
6. Checks provider status (who's on duty)
7. Reviews end-of-day summary

### 2.3 Quick Reference: Common Admin Scenarios

#### Scenario A: "86'd an Item"

| Step | Action |
|------|--------|
| 1 | Kitchen reports item is sold out |
| 2 | Admin opens Menu Management |
| 3 | Finds item and toggles "Available" to OFF |
| 4 | Change syncs immediately to provider mobile apps |
| 5 | Providers know not to promise that item |

#### Scenario B: "New Seasonal Menu Item"

| Step | Action |
|------|--------|
| 1 | Admin opens Menu Management > Items |
| 2 | Clicks "Add Item" button |
| 3 | Enters name, description, price |
| 4 | Uploads appetizing photo |
| 5 | Selects category and saves |
| 6 | Item appears in provider apps instantly |

#### Scenario C: "New Cart Staff Starting Today"

| Step | Action |
|------|--------|
| 1 | Admin opens Staff Management |
| 2 | Clicks "Add Provider" |
| 3 | Enters name, email, phone |
| 4 | System sends invite email |
| 5 | New staff downloads app and logs in |
| 6 | They appear in the providers list |

#### Scenario D: "Checking on a Customer Complaint"

| Step | Action |
|------|--------|
| 1 | Admin opens Order History |
| 2 | Searches by date/customer name |
| 3 | Finds the order in question |
| 4 | Views full order details and timeline |
| 5 | Reads conversation history |
| 6 | Has full context for resolution |

---

## 3. User Types

### 3.1 Super Admin (Platform Operator)

- Platform owner or operations manager
- Has access to all courses on the platform
- Can create, edit, and deactivate courses
- Can assign course admin accounts
- Views platform-wide analytics
- Configures global platform settings

**Permissions:**
| Action | Allowed |
|--------|---------|
| View all courses | Yes |
| Create/edit courses | Yes |
| Manage course admins | Yes |
| View all orders (read-only) | Yes |
| Edit course menus | No (delegate to course admin) |
| Platform settings | Yes |

### 3.2 Golf Course Administrator

- F&B manager, operations director, or designated staff
- Manages one or more assigned courses
- Full control over their course's menu, staff, and settings
- Monitors real-time orders for their course
- No access to other courses or platform settings

**Permissions:**
| Action | Allowed |
|--------|---------|
| View own course | Yes |
| Edit course profile | Yes |
| Manage menu | Yes |
| Manage providers | Yes |
| View orders | Yes |
| View other courses | No |
| Platform settings | No |

---

## 4. Core Features

### 4.1 Authentication & Authorization

#### 4.1.1 Login

- Email and password authentication
- "Remember me" option for persistent sessions
- Login form with validation feedback
- Error messages for invalid credentials

#### 4.1.2 Password Reset

- "Forgot password" link on login page
- Email verification for reset request
- Secure reset link with expiration (24 hours)
- Password strength requirements enforced

#### 4.1.3 Session Management

- Sessions persist across browser tabs
- Automatic logout after 30 days of inactivity
- Manual logout available in user menu
- Session tokens stored securely (httpOnly cookies)

#### 4.1.4 Role-Based Routing

- Super Admin → Platform Dashboard
- Course Admin → Course Dashboard
- Unauthorized access shows error page
- Deep links respect role permissions

---

### 4.2 Super Admin Dashboard

#### 4.2.1 Platform Overview

**Metrics Displayed:**
- Total active courses
- Total orders today (all courses)
- Total revenue today (Phase 2)
- Active providers across platform
- New courses this month

**Layout:**
```
┌────────────────────────────────────────────────────┐
│  PLATFORM OVERVIEW                                 │
├────────────┬────────────┬────────────┬────────────┤
│  Courses   │  Orders    │  Providers │  Revenue   │
│    12      │   147      │     28     │  $4,521    │
│  Active    │  Today     │   Active   │  Today     │
└────────────┴────────────┴────────────┴────────────┘
```

#### 4.2.2 Course Management

**Course List View:**
- Table with course name, location, status, admin
- Search and filter by status
- Click row to view/edit course
- "Add Course" button

**Add/Edit Course Form:**
| Field | Type | Required |
|-------|------|----------|
| Course Name | Text | Yes |
| Address | Text | Yes |
| City | Text | Yes |
| State | Dropdown | Yes |
| Zip Code | Text | Yes |
| Phone | Phone | Yes |
| Email | Email | No |
| Logo | Image upload | No |
| Status | Toggle (Active/Inactive) | Yes |

#### 4.2.3 Course Admin Management

- View all course admins in system
- Create new admin account (email invite)
- Assign admin to course(s)
- Remove admin from course
- Deactivate admin account

---

### 4.3 Course Admin Dashboard

#### 4.3.1 Course Overview

**Metrics Displayed:**
- Orders today
- Pending orders (highlighted if > 0)
- Active providers
- Items unavailable

**Quick Actions:**
- View Orders button
- Manage Menu button
- View Staff button

**Layout:**
```
┌────────────────────────────────────────────────────┐
│  RIVERSIDE GOLF CLUB                               │
├────────────┬────────────┬────────────┬────────────┤
│  Orders    │  Pending   │  Providers │  Items Out │
│    23      │     3      │     4      │     2      │
│  Today     │  Waiting   │  On Duty   │  of Stock  │
└────────────┴────────────┴────────────┴────────────┘
│                                                    │
│  [View Orders]  [Manage Menu]  [View Staff]        │
└────────────────────────────────────────────────────┘
```

---

### 4.4 Order Management

#### 4.4.1 Real-Time Order Feed

**Features:**
- Live updates without page refresh
- Audio/visual notification for new orders
- Orders grouped by status
- Color-coded status indicators

**Order Card Display:**
```
┌────────────────────────────────────────────────────┐
│ ORDER #1234                           [PENDING]    │
├────────────────────────────────────────────────────┤
│ Customer: John Smith                               │
│ Location: Hole 7, Fairway                          │
│ Time: 2:34 PM (5 min ago)                          │
├────────────────────────────────────────────────────┤
│ 2x Hot Dog          $8.00                          │
│ 1x Beer (Bud Light) $5.00                          │
│ 1x Water            $3.00                          │
├────────────────────────────────────────────────────┤
│ Total: $16.00                    [View Details →]  │
└────────────────────────────────────────────────────┘
```

**Status Colors:**
| Status | Color | Description |
|--------|-------|-------------|
| Pending | Yellow | Awaiting provider |
| Accepted | Blue | Provider accepted |
| Preparing | Orange | Being prepared |
| Delivering | Purple | On the way |
| Completed | Green | Delivered |
| Cancelled | Red | Cancelled |

#### 4.4.2 Order Details Modal

**Sections:**
1. **Customer Info** - Name, phone (if available)
2. **Location** - Hole number, position on course map
3. **Items** - Ordered items with quantities, notes
4. **Timeline** - Status changes with timestamps
5. **Conversation** - Full chat history (read-only)
6. **Provider** - Assigned provider (if any)

**Map Integration:**
- Course map with customer marker
- Pin shows customer's current location
- Provider location (if tracking enabled)

#### 4.4.3 Order History

**Filters:**
| Filter | Options |
|--------|---------|
| Date Range | Today, Yesterday, Last 7 Days, Custom |
| Status | All, Completed, Cancelled |
| Provider | All, Select provider |

**Export (Phase 2):**
- Export to CSV
- Export to PDF report

---

### 4.5 Menu Management

#### 4.5.1 Category Management

**Category List:**
- Drag-and-drop reordering
- Edit inline or in modal
- Delete with confirmation
- Toggle active/inactive

**Add/Edit Category:**
| Field | Type | Required |
|-------|------|----------|
| Name | Text | Yes |
| Description | Text | No |
| Display Order | Auto-set (drag to change) | - |
| Active | Toggle | Yes |

#### 4.5.2 Menu Item Management

**Item List View:**
- Grid or list view toggle
- Filter by category
- Search by name
- Quick availability toggle

**Item Card (Grid View):**
```
┌─────────────────────┐
│  [Image]            │
│                     │
├─────────────────────┤
│  Hot Dog            │
│  $4.00              │
│  ● Available        │
│  [Edit] [Toggle]    │
└─────────────────────┘
```

**Add/Edit Item Form:**
| Field | Type | Required |
|-------|------|----------|
| Name | Text | Yes |
| Description | Textarea | No |
| Price | Currency | Yes |
| Category | Dropdown | Yes |
| Image | Image upload | No |
| Available | Toggle | Yes |
| Tags | Multi-select chips | No |

#### 4.5.3 Quick Availability Toggle

- Toggle button directly on item list
- Changes save immediately
- Visual feedback (success toast)
- Bulk toggle for multiple items (optional)

**UI Pattern:**
```
┌────────────────────────────────────────────────────┐
│ Hot Dog              $4.00     [●] Available       │
│ Pulled Pork          $8.00     [○] Unavailable     │
│ Nachos               $6.00     [●] Available       │
└────────────────────────────────────────────────────┘
```

---

### 4.6 Staff Management

#### 4.6.1 Provider List

**Display Information:**
- Name and photo
- Contact (email, phone)
- Status (Active/Inactive)
- Last active timestamp
- Orders completed (today/total)

**List View:**
```
┌────────────────────────────────────────────────────┐
│ PROVIDERS (4 Active)                    [+ Add]    │
├────────────────────────────────────────────────────┤
│ [Avatar] Maria Garcia                              │
│          maria@email.com | Active                  │
│          Last active: 10 min ago                   │
├────────────────────────────────────────────────────┤
│ [Avatar] James Wilson                              │
│          james@email.com | Inactive                │
│          Last active: 2 days ago                   │
└────────────────────────────────────────────────────┘
```

#### 4.6.2 Add Provider

**Form Fields:**
| Field | Type | Required |
|-------|------|----------|
| Full Name | Text | Yes |
| Email | Email | Yes |
| Phone | Phone | No |

**Process:**
1. Admin fills form and submits
2. System creates Firebase Auth account
3. Temporary password generated
4. Invite email sent to provider
5. Provider appears in list as "Pending Invite"
6. Provider logs in and sets password
7. Status changes to "Active"

#### 4.6.3 Manage Provider Access

**Actions:**
- **Activate** - Enable provider login and order access
- **Deactivate** - Disable login (preserves history)
- **Remove** - Unlink from course (doesn't delete account)

**Confirmation Dialog:**
```
┌────────────────────────────────────────┐
│  Deactivate Provider?                  │
├────────────────────────────────────────┤
│  Maria Garcia will no longer be able   │
│  to log in or receive orders.          │
│                                        │
│  [Cancel]              [Deactivate]    │
└────────────────────────────────────────┘
```

---

### 4.7 Course Settings

#### 4.7.1 Course Profile

**Editable Fields:**
| Field | Type | Validation |
|-------|------|------------|
| Course Name | Text | Required, 2-100 chars |
| Address | Text | Required |
| City | Text | Required |
| State | Dropdown | Required |
| Zip Code | Text | 5 digits |
| Phone | Phone | Valid format |
| Email | Email | Valid format |
| Logo | Image | Max 2MB, JPG/PNG |

**Logo Upload:**
- Drag-and-drop or click to upload
- Preview before save
- Crop to square ratio
- Stored in Firebase Storage

#### 4.7.2 Operating Hours

**Weekly Schedule:**
```
┌────────────────────────────────────────────────────┐
│ OPERATING HOURS                                    │
├─────────────┬─────────────┬────────────────────────┤
│  Day        │  Open       │  Close                 │
├─────────────┼─────────────┼────────────────────────┤
│  Monday     │  [07:00]    │  [19:00]    [●]       │
│  Tuesday    │  [07:00]    │  [19:00]    [●]       │
│  Wednesday  │  [07:00]    │  [19:00]    [●]       │
│  Thursday   │  [07:00]    │  [19:00]    [●]       │
│  Friday     │  [07:00]    │  [20:00]    [●]       │
│  Saturday   │  [06:00]    │  [20:00]    [●]       │
│  Sunday     │  [06:00]    │  [18:00]    [●]       │
└─────────────┴─────────────┴────────────────────────┘
                                        Toggle = Open/Closed
```

**Features:**
- Time picker for open/close
- Toggle to mark day as closed
- Timezone auto-detected
- Hours displayed to consumers in app

---

## 5. User Interface Specifications

### 5.1 Responsive Layouts

#### Desktop (1280px+)
```
┌─────────────────────────────────────────────────────────────┐
│  Header with Logo and User Menu                             │
├──────────────┬──────────────────────────────────────────────┤
│              │                                              │
│   Sidebar    │              Main Content                    │
│   Navigation │                                              │
│              │                                              │
│   - Dashboard│                                              │
│   - Orders   │                                              │
│   - Menu     │                                              │
│   - Staff    │                                              │
│   - Settings │                                              │
│              │                                              │
└──────────────┴──────────────────────────────────────────────┘
```

#### Tablet (768px - 1279px)
```
┌────────────────────────────────────────────┐
│  Header with Hamburger Menu                │
├────────────────────────────────────────────┤
│                                            │
│            Main Content                    │
│         (Full Width)                       │
│                                            │
│                                            │
└────────────────────────────────────────────┘

Sidebar slides in when hamburger clicked
```

#### Mobile (< 768px)
```
┌──────────────────────┐
│  Header (Logo)       │
├──────────────────────┤
│                      │
│   Main Content       │
│   (Single Column)    │
│                      │
│                      │
├──────────────────────┤
│ [Home][Orders][Menu] │
│   Bottom Navigation  │
└──────────────────────┘
```

### 5.2 Component Library (shadcn/ui)

| Component | Use Case |
|-----------|----------|
| Button | Primary/secondary actions |
| Input | Form fields |
| Select | Dropdowns |
| Dialog | Modals and confirmations |
| Table | Data lists |
| Card | Content containers |
| Tabs | Section navigation |
| Toast | Notifications |
| Avatar | User/provider images |
| Badge | Status indicators |

### 5.3 Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Primary | #10B981 | Buttons, links, active states |
| Secondary | #6B7280 | Secondary text, borders |
| Success | #22C55E | Success messages, completed status |
| Warning | #F59E0B | Warnings, pending status |
| Error | #EF4444 | Errors, cancelled status |
| Background | #FFFFFF | Main background |
| Surface | #F9FAFB | Cards, panels |
| Text | #111827 | Primary text |

---

## 6. Edge Cases & Error Handling

### 6.1 Network Errors

| Scenario | Handling |
|----------|----------|
| Lost connection | Show banner, retry automatically |
| Firestore offline | Use cached data, queue writes |
| Auth token expired | Redirect to login |
| Rate limited | Show message, retry with backoff |

### 6.2 Validation Errors

| Field | Validation | Error Message |
|-------|------------|---------------|
| Email | Valid format | "Please enter a valid email" |
| Price | Positive number | "Price must be greater than 0" |
| Image | Max 2MB, JPG/PNG | "Image too large. Max 2MB" |
| Required | Not empty | "[Field] is required" |

### 6.3 Permission Errors

| Scenario | Handling |
|----------|----------|
| Access denied | Show unauthorized page |
| Course not found | Show 404 page |
| Invalid role | Redirect to appropriate dashboard |

### 6.4 Data Conflicts

| Scenario | Handling |
|----------|----------|
| Concurrent edit | Last write wins (Firestore default) |
| Deleted while viewing | Show message, redirect to list |
| Order status race | Server timestamp ordering |

---

## 7. Compliance & Legal

### 7.1 Data Privacy

- User data handled per GDPR/CCPA requirements
- No personally identifiable information in logs
- Location data used only for order fulfillment
- Data deletion available on request

### 7.2 Accessibility

- WCAG 2.1 Level AA compliance target
- Keyboard navigation support
- Screen reader compatible
- Color contrast ratios met
- Focus indicators visible

### 7.3 Security

- HTTPS only
- Firebase Security Rules enforce access
- No sensitive data in local storage
- Password requirements enforced
- Session timeout for inactivity

---

## 8. Success Metrics

### 8.1 Adoption Metrics

| Metric | Description | Target |
|--------|-------------|--------|
| Admin DAU | Daily active course admins | Track baseline |
| Feature usage | % using each feature | >50% for core |
| Session duration | Avg time in portal | 5-15 min/session |
| Return rate | Admins returning next day | >70% |

### 8.2 Operational Metrics

| Metric | Description | Target |
|--------|-------------|--------|
| Order view time | Time from order to admin view | <30 sec |
| Menu updates | Changes per course/week | Track baseline |
| Provider churn | Staff turnover | Track baseline |

---

## 9. Future Considerations (Phase 2+)

### 9.1 Analytics Dashboard
- Sales reports by day/week/month
- Popular items ranking
- Peak ordering times heat map
- Provider performance metrics
- Export to CSV/PDF

### 9.2 Payment Management
- Stripe Connect integration
- Transaction history
- Refund processing
- Payout to courses
- Platform fee configuration

### 9.3 Advanced Features
- Push notification management
- Promotional codes/discounts
- Inventory tracking
- Provider scheduling/shifts
- Multi-language support
- Custom branding per course

---

## Appendix A: Screen Inventory

| Screen | Route | User Role |
|--------|-------|-----------|
| Login | /login | Public |
| Password Reset | /reset-password | Public |
| Platform Dashboard | /super-admin | Super Admin |
| Course Management | /super-admin/courses | Super Admin |
| Course Form | /super-admin/courses/[id] | Super Admin |
| Admin Management | /super-admin/admins | Super Admin |
| Course Dashboard | /course/dashboard | Course Admin |
| Order Feed | /course/orders | Course Admin |
| Order Details | /course/orders/[id] | Course Admin |
| Menu Categories | /course/menu/categories | Course Admin |
| Menu Items | /course/menu/items | Course Admin |
| Item Form | /course/menu/items/[id] | Course Admin |
| Staff List | /course/staff | Course Admin |
| Staff Form | /course/staff/[id] | Course Admin |
| Course Settings | /course/settings | Course Admin |

---

## Appendix B: Glossary

| Term | Definition |
|------|------------|
| Super Admin | Platform-level administrator |
| Course Admin | Golf course administrator |
| Provider | Cart staff with mobile app |
| Consumer | Golfer placing orders |
| Real-time | Updates without page refresh |
| Firestore | Firebase NoSQL database |
| shadcn/ui | React component library |

---

## Appendix C: Related Documents

- [Product Requirements Document](./PRD.md)
- [Technical Specification](./TECHNICAL_SPEC.md)
- [Mobile App Feature Specification](../../featurespecification.md)

---

**Feature Approval:**

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Product Owner | | | |
| UX Design | | | |
| Engineering | | | |
