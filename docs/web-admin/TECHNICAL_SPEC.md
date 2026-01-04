# Stay Delivered Web Admin Portal
## Technical Specification

**Version:** 1.0
**Last Updated:** January 2026
**Status:** Draft - Pending Approval

---

## 1. System Architecture Overview

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                                │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐     │
│  │   Web Admin     │  │  Mobile App     │  │  Mobile App     │     │
│  │   (Next.js)     │  │  (Consumer)     │  │  (Provider)     │     │
│  │                 │  │  (Flutter)      │  │  (Flutter)      │     │
│  └────────┬────────┘  └────────┬────────┘  └────────┬────────┘     │
└───────────┼─────────────────────┼─────────────────────┼─────────────┘
            │                     │                     │
            ▼                     ▼                     ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       FIREBASE SERVICES                             │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐     │
│  │    Firebase     │  │     Cloud       │  │    Firebase     │     │
│  │ Authentication  │  │   Firestore     │  │    Storage      │     │
│  │                 │  │   (Real-time)   │  │                 │     │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘     │
│                                                                     │
│  ┌─────────────────┐  ┌─────────────────┐                          │
│  │     Cloud       │  │      FCM        │                          │
│  │   Functions     │  │  (Push Notify)  │                          │
│  │                 │  │                 │                          │
│  └─────────────────┘  └─────────────────┘                          │
└─────────────────────────────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     EXTERNAL SERVICES                               │
│  ┌─────────────────┐  ┌─────────────────┐                          │
│  │   Google Maps   │  │     Stripe      │                          │
│  │      API        │  │   (Phase 2)     │                          │
│  └─────────────────┘  └─────────────────┘                          │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.2 Key Design Principles

1. **Shared Backend** - Web portal uses the same Firebase backend as mobile apps
2. **Real-time First** - Firestore listeners for live data updates
3. **Role-Based Access** - Strict separation between Super Admin and Course Admin
4. **Mobile Responsive** - Desktop-first with full tablet/mobile support
5. **Offline Resilience** - Graceful degradation when connectivity is poor

---

## 2. Technology Stack

### 2.1 Frontend Stack

| Layer | Technology | Version | Purpose |
|-------|------------|---------|---------|
| Framework | Next.js | 14.x | React framework with App Router |
| Language | TypeScript | 5.x | Type-safe JavaScript |
| Styling | Tailwind CSS | 3.x | Utility-first CSS framework |
| Components | shadcn/ui | latest | Accessible component library |
| State (Server) | TanStack Query | 5.x | Server state management & caching |
| State (Client) | Zustand | 4.x | Lightweight client state (if needed) |
| Forms | React Hook Form | 7.x | Form handling and validation |
| Validation | Zod | 3.x | Schema validation |
| Maps | @react-google-maps/api | 2.x | Google Maps integration |
| Charts | Recharts | 2.x | Analytics visualizations (Phase 2) |
| Icons | Lucide React | latest | Icon library |

### 2.2 Backend Stack (Existing Firebase)

| Service | Purpose |
|---------|---------|
| Firebase Authentication | User auth, session management |
| Cloud Firestore | Real-time NoSQL database |
| Firebase Storage | Image/media uploads |
| Cloud Functions | Server-side logic (Node.js) |
| Firebase Hosting | Web app deployment |
| Firebase Cloud Messaging | Push notifications (trigger from web) |

### 2.3 Development Tools

| Tool | Purpose |
|------|---------|
| ESLint | Code linting |
| Prettier | Code formatting |
| pnpm | Package manager |
| Husky | Git hooks |
| GitHub Actions | CI/CD pipeline |

---

## 3. Firestore Data Models

### 3.1 Existing Collections (Shared with Mobile)

#### `users` Collection
```typescript
interface User {
  id: string;                    // Firebase Auth UID
  email: string;
  displayName: string;
  phoneNumber?: string;
  role: 'consumer' | 'provider' | 'course_admin' | 'super_admin';
  photoURL?: string;
  createdAt: Timestamp;
  updatedAt: Timestamp;

  // Provider-specific fields
  courseId?: string;             // Linked course (for providers)
  isActive?: boolean;            // Provider availability
  lastActiveAt?: Timestamp;

  // Course Admin-specific fields
  managedCourseIds?: string[];   // Courses this admin manages
}
```

#### `courses` Collection
```typescript
interface Course {
  id: string;
  name: string;
  address: string;
  city: string;
  state: string;
  zipCode: string;
  phoneNumber: string;
  email?: string;
  logoURL?: string;

  // Location data
  location: GeoPoint;            // Lat/lng for geofencing
  bounds?: {                     // Course boundaries
    northeast: GeoPoint;
    southwest: GeoPoint;
  };

  // Operational settings
  isActive: boolean;
  operatingHours: OperatingHours;
  timezone: string;

  // Metadata
  createdAt: Timestamp;
  updatedAt: Timestamp;
  createdBy: string;             // Super Admin UID
}

interface OperatingHours {
  monday: DayHours | null;
  tuesday: DayHours | null;
  wednesday: DayHours | null;
  thursday: DayHours | null;
  friday: DayHours | null;
  saturday: DayHours | null;
  sunday: DayHours | null;
}

interface DayHours {
  open: string;   // "08:00"
  close: string;  // "18:00"
}
```

#### `orders` Collection
```typescript
interface Order {
  id: string;
  courseId: string;
  consumerId: string;
  providerId?: string;
  conversationId: string;

  // Order details
  items: OrderItem[];
  subtotal: number;
  tax?: number;
  tip?: number;
  total: number;

  // Status tracking
  status: OrderStatus;
  statusHistory: StatusChange[];

  // Location at time of order
  consumerLocation: GeoPoint;
  holeNumber?: number;
  deliveryNotes?: string;

  // Timestamps
  createdAt: Timestamp;
  updatedAt: Timestamp;
  acceptedAt?: Timestamp;
  completedAt?: Timestamp;
}

type OrderStatus =
  | 'pending'      // Waiting for provider
  | 'accepted'     // Provider accepted
  | 'preparing'    // Being prepared
  | 'delivering'   // On the way
  | 'completed'    // Delivered
  | 'cancelled';   // Cancelled

interface OrderItem {
  menuItemId?: string;
  name: string;
  quantity: number;
  unitPrice: number;
  notes?: string;
}

interface StatusChange {
  status: OrderStatus;
  timestamp: Timestamp;
  changedBy: string;
}
```

#### `conversations` Collection
```typescript
interface Conversation {
  id: string;
  courseId: string;
  consumerId: string;
  providerId?: string;
  orderId?: string;

  lastMessage?: string;
  lastMessageAt?: Timestamp;

  consumerUnread: number;
  providerUnread: number;

  createdAt: Timestamp;
  updatedAt: Timestamp;
}

// Subcollection: conversations/{id}/messages
interface Message {
  id: string;
  senderId: string;
  senderRole: 'consumer' | 'provider';
  content: string;
  type: 'text' | 'image' | 'order_update';
  readAt?: Timestamp;
  createdAt: Timestamp;
}
```

### 3.2 New Collections (Web Admin)

#### `menu_categories` Collection
```typescript
interface MenuCategory {
  id: string;
  courseId: string;
  name: string;
  description?: string;
  displayOrder: number;
  isActive: boolean;
  createdAt: Timestamp;
  updatedAt: Timestamp;
}
```

#### `menu_items` Collection
```typescript
interface MenuItem {
  id: string;
  courseId: string;
  categoryId: string;
  name: string;
  description?: string;
  price: number;
  imageURL?: string;
  isAvailable: boolean;
  displayOrder: number;

  // Optional attributes
  tags?: string[];              // "popular", "new", "spicy"
  allergens?: string[];
  calories?: number;

  createdAt: Timestamp;
  updatedAt: Timestamp;
}
```

#### `platform_settings` Collection
```typescript
// Single document for platform-wide settings
interface PlatformSettings {
  id: 'global';

  // Payment settings (Phase 2)
  stripePublishableKey?: string;
  platformFeePercent?: number;

  // Notification templates
  notificationTemplates?: {
    orderReceived: string;
    orderReady: string;
    // ...
  };

  // Feature flags
  features: {
    paymentsEnabled: boolean;
    analyticsEnabled: boolean;
    // ...
  };

  updatedAt: Timestamp;
  updatedBy: string;
}
```

#### `provider_schedules` Collection (Optional - Phase 2)
```typescript
interface ProviderSchedule {
  id: string;
  providerId: string;
  courseId: string;
  date: string;              // "2026-01-15"
  startTime: string;         // "08:00"
  endTime: string;           // "16:00"
  status: 'scheduled' | 'checked_in' | 'checked_out';
  createdAt: Timestamp;
}
```

---

## 4. Authentication & Authorization

### 4.1 Authentication Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Login     │     │  Firebase   │     │  Firestore  │
│   Page      │────▶│    Auth     │────▶│   User Doc  │
└─────────────┘     └─────────────┘     └─────────────┘
                           │                   │
                           ▼                   ▼
                    ┌─────────────┐     ┌─────────────┐
                    │   JWT       │     │   Role &    │
                    │   Token     │     │  Permissions│
                    └─────────────┘     └─────────────┘
                           │                   │
                           └─────────┬─────────┘
                                     ▼
                           ┌─────────────────┐
                           │   Role-Based    │
                           │   Dashboard     │
                           └─────────────────┘
```

### 4.2 Firebase Auth Configuration

```typescript
// Email/password authentication enabled
// Additional providers can be added (Google, etc.)

const authConfig = {
  providers: ['email'],
  passwordRequirements: {
    minLength: 8,
    requireUppercase: true,
    requireNumber: true,
  },
  sessionPersistence: 'local', // Persist across browser sessions
};
```

### 4.3 Authorization Middleware

```typescript
// Next.js middleware for route protection
// middleware.ts

export async function middleware(request: NextRequest) {
  const session = await getSession(request);

  if (!session) {
    return NextResponse.redirect('/login');
  }

  const { role } = session.user;
  const path = request.nextUrl.pathname;

  // Super Admin routes
  if (path.startsWith('/super-admin') && role !== 'super_admin') {
    return NextResponse.redirect('/unauthorized');
  }

  // Course Admin routes
  if (path.startsWith('/course') && !['course_admin', 'super_admin'].includes(role)) {
    return NextResponse.redirect('/unauthorized');
  }

  return NextResponse.next();
}
```

### 4.4 Role Hierarchy

| Role | Access Level |
|------|-------------|
| `super_admin` | All routes, all courses |
| `course_admin` | Course routes, own course(s) only |
| `provider` | No web access (mobile only) |
| `consumer` | No web access (mobile only) |

---

## 5. Real-Time Data Architecture

### 5.1 Firestore Listeners

```typescript
// Real-time order subscription
const useRealtimeOrders = (courseId: string) => {
  const [orders, setOrders] = useState<Order[]>([]);

  useEffect(() => {
    const q = query(
      collection(db, 'orders'),
      where('courseId', '==', courseId),
      where('status', 'in', ['pending', 'accepted', 'preparing', 'delivering']),
      orderBy('createdAt', 'desc')
    );

    const unsubscribe = onSnapshot(q, (snapshot) => {
      const ordersData = snapshot.docs.map(doc => ({
        id: doc.id,
        ...doc.data()
      }));
      setOrders(ordersData);
    });

    return () => unsubscribe();
  }, [courseId]);

  return orders;
};
```

### 5.2 Optimistic Updates

```typescript
// Optimistic UI update pattern
const updateOrderStatus = async (orderId: string, newStatus: OrderStatus) => {
  // Optimistically update local state
  queryClient.setQueryData(['order', orderId], (old: Order) => ({
    ...old,
    status: newStatus,
  }));

  try {
    // Persist to Firestore
    await updateDoc(doc(db, 'orders', orderId), {
      status: newStatus,
      updatedAt: serverTimestamp(),
    });
  } catch (error) {
    // Rollback on failure
    queryClient.invalidateQueries(['order', orderId]);
    throw error;
  }
};
```

### 5.3 Connection State Handling

```typescript
// Monitor Firestore connection status
const useConnectionStatus = () => {
  const [isOnline, setIsOnline] = useState(true);

  useEffect(() => {
    const connRef = doc(db, '.info/connected');
    const unsubscribe = onSnapshot(connRef, (snap) => {
      setIsOnline(snap.data()?.connected ?? false);
    });

    return () => unsubscribe();
  }, []);

  return isOnline;
};
```

---

## 6. Security Considerations

### 6.1 Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Helper functions
    function isAuthenticated() {
      return request.auth != null;
    }

    function getUserRole() {
      return get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role;
    }

    function isSuperAdmin() {
      return isAuthenticated() && getUserRole() == 'super_admin';
    }

    function isCourseAdmin(courseId) {
      let user = get(/databases/$(database)/documents/users/$(request.auth.uid)).data;
      return isAuthenticated() &&
             user.role == 'course_admin' &&
             courseId in user.managedCourseIds;
    }

    // Users collection
    match /users/{userId} {
      allow read: if isAuthenticated() &&
                    (request.auth.uid == userId || isSuperAdmin());
      allow write: if isSuperAdmin() ||
                     (request.auth.uid == userId &&
                      !request.resource.data.diff(resource.data).affectedKeys()
                        .hasAny(['role', 'managedCourseIds']));
    }

    // Courses collection
    match /courses/{courseId} {
      allow read: if isAuthenticated();
      allow create: if isSuperAdmin();
      allow update: if isSuperAdmin() || isCourseAdmin(courseId);
      allow delete: if isSuperAdmin();
    }

    // Orders collection
    match /orders/{orderId} {
      allow read: if isAuthenticated() &&
                    (isSuperAdmin() ||
                     isCourseAdmin(resource.data.courseId) ||
                     request.auth.uid == resource.data.consumerId ||
                     request.auth.uid == resource.data.providerId);
      allow update: if isAuthenticated() &&
                      (isCourseAdmin(resource.data.courseId) ||
                       request.auth.uid == resource.data.providerId);
    }

    // Menu categories
    match /menu_categories/{categoryId} {
      allow read: if isAuthenticated();
      allow write: if isSuperAdmin() || isCourseAdmin(resource.data.courseId);
    }

    // Menu items
    match /menu_items/{itemId} {
      allow read: if isAuthenticated();
      allow write: if isSuperAdmin() || isCourseAdmin(resource.data.courseId);
    }

    // Platform settings
    match /platform_settings/{doc} {
      allow read: if isAuthenticated();
      allow write: if isSuperAdmin();
    }
  }
}
```

### 6.2 Client-Side Security

```typescript
// Environment variable protection
// Only NEXT_PUBLIC_ prefixed vars are exposed to client

// .env.local
NEXT_PUBLIC_FIREBASE_API_KEY=xxx
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=xxx
NEXT_PUBLIC_FIREBASE_PROJECT_ID=xxx
FIREBASE_ADMIN_SDK_KEY=xxx  // Never exposed to client

// Input sanitization
import DOMPurify from 'dompurify';

const sanitizeInput = (input: string): string => {
  return DOMPurify.sanitize(input.trim());
};

// CSRF protection (handled by Firebase)
// XSS protection (React handles by default, use DOMPurify for dynamic content)
```

### 6.3 Data Privacy

| Data Type | Handling |
|-----------|----------|
| User passwords | Handled by Firebase Auth (not stored in Firestore) |
| Payment info | Handled by Stripe (Phase 2) |
| Personal data | Encrypted at rest (Firebase default) |
| Location data | Stored temporarily for order fulfillment |

---

## 7. Infrastructure & Deployment

### 7.1 Deployment Architecture

```
                    ┌─────────────────────┐
                    │      Vercel or      │
                    │  Firebase Hosting   │
                    │   (Static + SSR)    │
                    └──────────┬──────────┘
                               │
            ┌──────────────────┼──────────────────┐
            │                  │                  │
            ▼                  ▼                  ▼
     ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
     │   CDN       │    │   API       │    │  Firebase   │
     │  (Static)   │    │   Routes    │    │  Direct     │
     └─────────────┘    └─────────────┘    └─────────────┘
```

### 7.2 Environment Configuration

```bash
# .env.local (development)
NEXT_PUBLIC_FIREBASE_API_KEY=your-api-key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=123456789
NEXT_PUBLIC_FIREBASE_APP_ID=1:123:web:abc
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=your-maps-key

# Production (set in hosting platform)
# Same variables with production values
```

### 7.3 CI/CD Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy Web Admin

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v2
        with:
          version: 8

      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'

      - run: pnpm install
      - run: pnpm lint
      - run: pnpm test
      - run: pnpm build

  deploy:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Deploy to Vercel or Firebase Hosting
```

### 7.4 Performance Targets

| Metric | Target | Measurement |
|--------|--------|-------------|
| First Contentful Paint | <1.5s | Lighthouse |
| Time to Interactive | <3.0s | Lighthouse |
| Largest Contentful Paint | <2.5s | Lighthouse |
| Cumulative Layout Shift | <0.1 | Lighthouse |
| Real-time update latency | <2s | Custom monitoring |

---

## 8. Integration with Mobile Backend

### 8.1 Shared Resources

| Resource | Shared? | Notes |
|----------|---------|-------|
| Firebase Project | Yes | Same project as mobile apps |
| Firestore Database | Yes | Same collections |
| Firebase Auth | Yes | Same user pool |
| Firebase Storage | Yes | Same storage buckets |
| FCM | Partial | Web triggers, mobile receives |

### 8.2 Backward Compatibility

Changes to Firestore collections must maintain backward compatibility with existing mobile apps:

1. **Adding fields** - Add as optional, provide defaults
2. **Removing fields** - Mark as deprecated, remove after mobile update
3. **Changing types** - Avoid; create new field instead
4. **New collections** - No impact on mobile

### 8.3 Cross-Platform Data Flow

```
                    Menu Updated (Web)
                           │
                           ▼
                    ┌─────────────┐
                    │  Firestore  │
                    │ menu_items  │
                    └──────┬──────┘
                           │
            ┌──────────────┼──────────────┐
            │              │              │
            ▼              ▼              ▼
     ┌─────────────┐ ┌─────────────┐ ┌─────────────┐
     │   Web       │ │  Provider   │ │  Consumer   │
     │   Admin     │ │  Mobile     │ │  Mobile     │
     │ (Immediate) │ │ (Real-time) │ │ (On demand) │
     └─────────────┘ └─────────────┘ └─────────────┘
```

---

## 9. Error Handling & Monitoring

### 9.1 Error Boundaries

```typescript
// Global error boundary
class ErrorBoundary extends Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    // Log to monitoring service
    logError(error, info);
  }

  render() {
    if (this.state.hasError) {
      return <ErrorFallback error={this.state.error} />;
    }
    return this.props.children;
  }
}
```

### 9.2 Monitoring & Logging

| Service | Purpose |
|---------|---------|
| Firebase Crashlytics | Error tracking (if using Firebase Hosting) |
| Sentry | Alternative error tracking |
| Firebase Performance | Performance monitoring |
| Custom logging | Business event tracking |

---

## 10. Appendix

### 10.1 API Reference

All data operations use Firestore SDK directly. No REST API layer needed for MVP.

```typescript
// Common operations
import {
  collection,
  doc,
  getDoc,
  getDocs,
  addDoc,
  updateDoc,
  deleteDoc,
  query,
  where,
  orderBy,
  onSnapshot
} from 'firebase/firestore';
```

### 10.2 Related Documents

- [Product Requirements Document](./PRD.md)
- [Feature Specification](./FEATURE_SPEC.md)
- [Mobile App Feature Specification](../featurespecification.md)

---

**Technical Review:**

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Lead Developer | | | |
| Security Review | | | |
| DevOps | | | |
