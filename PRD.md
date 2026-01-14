# Product Requirements Document (PRD)
## Workspace Booking & Office Registration Platform

### Document control
| Field | Value |
|---|---|
| Product | Workspace Booking & Office Registration Platform |
| Version | 1.0 |
| Date | 2026-01-14 |
| Owner | Product Management |
| Audience | Product, Engineering, Design, Data, Ops, Support |

---

## 1) Goal summary and target audience
Build a two-sided SaaS platform that enables **workspace providers** to register, visualize, and monetize their spaces (desks, rooms, shared areas) via subscription, while enabling **end-users** to discover, book, pay, and register attendance for flexible workspaces.

### Primary goals
- **Supply growth**: onboard and retain providers with simple listing + layout management.
- **Demand growth**: help users quickly find and book a suitable workspace with trustworthy availability.
- **Operational reliability**: accurate real-time availability, secure payments, clear policies.
- **Office registration**: frictionless check-in/attendance tracking tied to a booking.

### Target audience
- **Providers (B2B SaaS)**: coworking spaces, serviced offices, business centers, companies with spare desks/rooms.
- **Users (B2C / B2B2C)**: freelancers, remote workers, students, small teams.
- **Platform admins (Ops/Compliance/Growth)**: verify providers, handle disputes/refunds, manage fees and marketplace quality.

### Non-goals (v1)
- Long-term commercial leases (multi-year)
- Full physical access control hardware provisioning (doors/turnstiles)
- HR attendance management beyond booking check-in

---

## 2) Problem statement
### Provider pain points
- Manual booking handling (calls/WhatsApp/Excel) → double-bookings and lost revenue
- Difficulty communicating layout/capacity and what’s actually available
- Limited flexibility in pricing (hour/day/month) and availability rules
- No standardized check-in process; weak utilization insights

### User pain points
- Unclear availability and amenities; time wasted comparing options
- Booking and payment friction, especially on mobile
- Confusing arrival process (check-in) and inconsistent cancellation policies

---

## 3) Product principles
- **Availability is the source of truth**: bookings must reflect real-time capacity.
- **Layout clarity increases conversion**: masterplan reduces uncertainty.
- **Trust & safety by default**: verified providers, secure payments, audit trails.
- **Fast path to booking**: search → compare → book within minutes.
- **Configurable, not complex**: sensible defaults with optional advanced controls.

---

## 4) Personas
### Persona A — Provider Admin (Operations Manager)
- **Goals**: maximize utilization; reduce manual ops; prevent overbooking
- **Needs**: easy pricing templates; calendar rules; reporting

### Persona B — Provider Staff (Front Desk)
- **Goals**: quick check-in/out; handle exceptions; confirm eligibility
- **Needs**: fast booking lookup; QR scanning; minimal training

### Persona C — Individual User (Remote Worker)
- **Goals**: book a quiet desk nearby with reliable Wi‑Fi
- **Needs**: filters; clear photos/amenities; transparent pricing

### Persona D — Team Lead (Small Team)
- **Goals**: book multiple desks/room; monthly options; receipts/invoices
- **Needs**: coordination; predictable costs; cancellation flexibility

### Persona E — Platform Admin
- **Goals**: quality marketplace; manage fraud/chargebacks; scale support
- **Needs**: verification workflow; moderation tools; KPI dashboards

---

## 5) Use cases
### Provider use cases
- Register provider account, submit verification documents, get approved
- Subscribe to a monthly plan to list/publish locations
- Create locations, upload floorplan, define inventory (desks/rooms/areas)
- Configure hours, exceptions, pricing, booking/cancellation policies
- Manage bookings and office registration (check-ins)
- View utilization and revenue reporting

### User use cases
- Search by location/date/time; filter by amenities, distance, price
- View workspace details (photos, amenities, masterplan layout)
- Book and pay per session/day/month; access receipts
- Navigate via Google Maps and see distance from current location
- Check in on arrival and view status

### Admin use cases
- Review and approve/reject provider verification
- Manage provider and user subscriptions, refunds, disputes
- Configure fees/commissions; moderate listings and content
- Monitor marketplace KPIs and risk signals

---

## 6) Scope and MVP definition
### MVP (v1) — must deliver
- Provider onboarding with verification and subscription gating
- Listings with inventory (desk/room/area), pricing (hour/day/month), and availability calendar
- User search + details + booking + online payment
- Office registration: QR-based check-in tied to a paid booking
- Admin console for verification, moderation, refunds/disputes

### Post-MVP (v1.5 / v2)
- Corporate accounts and team seat management
- Advanced floorplan editor (drag/drop, SVG), optional seat selection
- Promotions, discount codes, loyalty/referrals
- Reviews/ratings, quality scoring
- Access control integrations (NFC/doors) and geofenced check-in

---

## 7) Functional requirements

### 7.1 Roles and permissions (RBAC)
| Role | Key capabilities |
|---|---|
| Platform Admin | Verify providers, manage fees, refunds/disputes, moderate content, view all data |
| Provider Admin | Manage locations, masterplans, inventory, pricing, availability, staff, bookings, reports |
| Provider Staff | View bookings, check-in/out, limited edits per permission |
| End-user | Search, book, pay, manage bookings, check-in, receipts |

**Requirement (Must)**: RBAC must be enforced at both API and UI layers; actions audited.

---

### 7.2 Provider requirements
#### 7.2.1 Onboarding, verification, subscription
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| P-01 | Provider sign-up with email/phone verification (OTP) | Must | Account created; verified contact required to proceed |
| P-02 | Provider business profile (legal name, address, contact, tax fields optional) | Must | Required fields validated; address geocoded |
| P-03 | Verification submission (documents + notes) | Must | Upload stored securely; status: pending/approved/rejected; audit log |
| P-04 | Monthly subscription required to publish listings | Must | Unsubscribed providers cannot publish; invoices accessible |
| P-05 | Provider staff invites and role assignment | Should | Invite/revoke staff; restrict capabilities |

#### 7.2.2 Location & inventory management
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| P-10 | Create/manage locations (name, address, photos, amenities, hours) | Must | Location CRUD; photos optimized; amenities visible to users |
| P-11 | Inventory types: desk, meeting room, private office, shared area (capacity pool) | Must | Provider can create and manage each type with capacity and attributes |
| P-12 | Define policies (house rules, cancellation, check-in windows) per location | Must | Policies displayed to users pre-payment |

#### 7.2.3 Masterplan / workspace visualization
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| P-13 | Upload masterplan (image/PDF) per location | Must | File stored; versioned; displayed reliably on web |
| P-14 | Place interactive pins for desks/rooms/areas on masterplan | Must | Items mapped with coordinates; clickable with details |
| P-15 | Show availability status on masterplan for selected date/time | Must | Colors/labels reflect real-time booking state |
| P-16 | Optional seat selection (choose specific desk) for mapped desks | Could | If enabled, user can select an available desk; otherwise auto-assign |

Implementation note (v1): start with image + pin overlay; evolve to SVG editor later.

#### 7.2.4 Availability & pricing
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| P-20 | Set recurring opening hours and bookable time blocks | Must | Weekly schedule supports multiple intervals/day |
| P-21 | Add exceptions (closures, holidays, special hours) | Must | Exceptions override recurring schedule |
| P-22 | Pricing models: hourly, daily, monthly | Must | Provider can configure pricing per inventory type |
| P-23 | Booking rules (min duration, lead time, buffer time) | Should | Rules enforced in UI and backend validation |
| P-24 | Cancellation/refund policy configuration | Must | Policy applied automatically; displayed to user at checkout |

#### 7.2.5 Booking operations and reporting
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| P-30 | Booking list (filters by date/status/type) + booking detail view | Must | Provider can see upcoming/past bookings and customer info |
| P-31 | Check-in/out operations for staff | Must | Staff can mark checked-in; timestamps saved and auditable |
| P-32 | Basic reporting (bookings, revenue, occupancy/utilization) | Should | Provider can view charts and export CSV |

---

### 7.3 User requirements
#### 7.3.1 Discovery and workspace details
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| U-01 | Search by location, date, time | Must | Results reflect actual availability for requested window |
| U-02 | Filters: price range, amenities, distance, inventory type | Should | Filters update results and persist in URL |
| U-03 | Workspace details page (photos, amenities, rules, hours) | Must | Clear “Book” CTA and price transparency |
| U-04 | Masterplan viewer on details page | Must | User can open masterplan and view inventory markers |
| U-05 | Map + distance from user location (with permission) | Must | Distance displayed; graceful fallback without permission |

#### 7.3.2 Booking, payment, and subscription
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| U-10 | Booking flow with selection of date/time/duration and inventory | Must | Validates availability; shows summary before pay |
| U-11 | Checkout with fee/tax breakdown and policy acknowledgment | Must | Total matches payment captured; user accepts terms |
| U-12 | Online payment via gateway (Stripe/Paymob or similar) | Must | Webhook confirms payment; booking becomes confirmed |
| U-13 | Booking management (view, cancel; reschedule if policy allows) | Must | Cancellation triggers correct status/refund logic |
| U-14 | Monthly subscription (auto-renew) for eligible listings/plans | Should | Subscribe/cancel; renewals tracked; receipts available |
| U-15 | Receipts/invoices download | Should | PDF/printable receipts available for paid bookings |

#### 7.3.3 Office registration (check-in)
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| U-20 | Booking QR code generated for confirmed bookings | Must | QR token is unique; time-bound; not guessable |
| U-21 | Check-in via provider staff scan (or kiosk/self-scan link) | Must | Valid scan changes status to CheckedIn; logs operator/method |
| U-22 | Check-in rules (grace windows; prevent early/late abuse) | Must | Configurable window; invalid scans recorded and rejected |
| U-23 | User sees check-in confirmation + directions | Must | UI shows “Checked in” with timestamp and map link |

---

### 7.4 Admin requirements
| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| A-01 | Provider verification review workflow | Must | Approve/reject with reason; provider notified |
| A-02 | Listing moderation and unpublish controls | Must | Hide/unpublish; record who/why; reversible |
| A-03 | Subscription oversight (providers/users) | Must | View billing status and invoices; cancel/refund where authorized |
| A-04 | Refund/dispute management | Must | Initiate refunds; store reason codes; track outcomes |
| A-05 | Fee configuration (commission/service fee) with versioning | Should | Fee changes timestamped; apply to new bookings |
| A-06 | KPI dashboard (GMV, bookings, active providers, conversion) | Should | Core metrics visible; export to CSV |

---

## 8) User flows (diagrams)

### 8.1 Provider onboarding → publish listing
```mermaid
flowchart TD
  S[Sign up] --> V[Verify email/phone]
  V --> B[Business profile]
  B --> D[Upload verification docs]
  D --> R{Admin review}
  R -->|Approved| SUB[Subscribe monthly]
  R -->|Rejected| FIX[Fix docs / resubmit]
  SUB --> L[Create location]
  L --> F[Upload floorplan + pin inventory]
  F --> PR[Set pricing & availability]
  PR --> PUB[Publish listing]
```

### 8.2 User search → booking → check-in
```mermaid
flowchart TD
  S[Search by location/date/time] --> R[Results list + map]
  R --> D[Workspace details + masterplan]
  D --> C[Choose inventory + time]
  C --> PAY[Pay online]
  PAY --> B[Booking confirmed + QR]
  B --> NAV[Navigate via Maps]
  NAV --> CI[Scan QR / Check in]
  CI --> DONE[Checked-in + receipt]
```

### 8.3 Cancellation and refund
```mermaid
flowchart TD
  CXL[Cancel booking] --> POL{Refund window?}
  POL -->|Full refund| RF[Initiate refund]
  POL -->|Partial| PR[Partial refund/credit]
  POL -->|No refund| NR[No refund]
  RF --> PG[Payment gateway refund]
  PR --> PG
  PG --> UPD[Update booking + notify user/provider]
  NR --> UPD
```

---

## 9) System architecture overview

### 9.1 Components
- **Web application**
  - User app (search, book, manage bookings, check-in status)
  - Provider dashboard (locations, masterplan, availability, bookings)
  - Admin console (verification, moderation, refunds, fees)
- **Backend services (can be modular monolith initially)**
  - Auth + RBAC
  - Catalog service (locations, amenities, photos)
  - Availability & booking engine
  - Payments orchestration + webhooks
  - Notifications (email/SMS)
- **Data storage**
  - Relational database for core entities and transactions
  - Object storage for photos, floorplans, verification documents
  - Cache for search and availability hot paths (optional)
- **Third-party integrations**
  - Google Maps API (geocoding, maps, distance)
  - Payment gateway (Stripe/Paymob)

### 9.2 Logical architecture diagram
```mermaid
flowchart LR
  U[User Web App] --> API[Backend API]
  P[Provider Dashboard] --> API
  A[Admin Console] --> API
  API --> DB[(Relational DB)]
  API --> OBJ[(Object Storage)]
  API --> CACHE[(Cache)]
  API --> MAPS[Google Maps API]
  API --> PAY[Payment Gateway]
  PAY -->|Webhooks| API
  API --> NOTIF[Email/SMS Provider]
```

### 9.3 Availability/booking engine (design notes)
- Use **idempotency keys** for booking creation and payment confirmation.
- Prevent double-booking via **transactional locks** on inventory/time window.
- Support both:
  - **Pooled capacity** (shared area; N seats available)
  - **Assigned units** (meeting rooms/desks) with optional seat selection

---

## 10) Monetization and pricing model

### 10.1 Provider subscription (B2B SaaS)
Suggested tiers (illustrative):
| Plan | Monthly price | Limits | Key features |
|---|---:|---|---|
| Starter | $X | 1 location, limited inventory | Listing, basic masterplan, bookings |
| Growth | $Y | multiple locations | Advanced rules, reports, staff roles |
| Pro | $Z | higher limits | Priority support, API integrations, analytics |

Billing behaviors:
- Auto-renew monthly, cancel anytime (effective end of period)
- Proration optional (v1 can skip for simplicity)

### 10.2 Marketplace fees on bookings
- **Commission**: percentage of booking subtotal (e.g., 10–20%)
- **Service fee**: optional fixed or percentage fee charged to users
- Fee strategy must be configurable by region and by provider tier

### 10.3 Payments and payouts (policy)
- Charge user at booking time (default)
- Payout schedule to providers: weekly/monthly net of fees (v2 if needed)
- Refunds processed via gateway based on cancellation policy

---

## 11) Success metrics (KPIs)
### Supply KPIs
- **New verified providers/week**
- **Active providers/month** (published + at least 1 booking)
- **Listings completeness rate** (photos + amenities + masterplan + pricing)

### Demand KPIs
- **Search-to-detail CTR**
- **Detail-to-checkout conversion**
- **Checkout-to-paid conversion**
- **Repeat booking rate** (D30/D90)

### Marketplace health
- **Booking accuracy** (overbooking incidents per 1,000 bookings)
- **Cancellation rate** (by user/provider)
- **Refund/chargeback rate**
- **Average response time to disputes**

### Revenue KPIs
- **GMV**, **Net revenue**, **Take rate**
- **MRR from provider subscriptions**
- **ARPA / ARPPU** (per provider and per user)

### Experience KPIs
- **NPS / CSAT**
- **Time-to-book** (median)
- **Check-in success rate** and **time-to-check-in**

---

## 12) Risks and mitigations
| Risk | Impact | Mitigation |
|---|---|---|
| Inaccurate availability → double bookings | High | Locking + idempotency + strong validation; audit logs |
| Provider quality variance | Medium/High | Verification, moderation, listing completeness gating |
| Payment webhook failures | High | Retries, idempotent handlers, reconciliation jobs |
| Fraud/chargebacks | Medium | Risk rules, velocity limits, 3DS where supported |
| Check-in abuse (QR sharing) | Medium | Time-bound tokens; optional identity check; staff scan as default |

---

## 13) Operational policies (v1 defaults)
- **Cancellation windows**: configurable per provider; platform sets minimum disclosure requirements.
- **Refund policy**: full/partial/no-refund based on time to start; clear at checkout.
- **No-show**: booking expires after grace window; marked as no-show (optional v1.5).
- **Support SLAs**: defined for providers by tier; user support via email/chat.

---

## 14) Open questions
- Do users need **seat selection** in MVP, or is pool-based booking sufficient?
- Should providers be able to accept **offline payments** (cash) and still use platform check-in?
- What regions/currencies and tax invoice requirements apply at launch?
- Do we support **multi-day** and **recurring** bookings in v1 or v1.5?

