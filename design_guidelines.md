# Design Guidelines: Syntrix IQ - Enterprise Concrete Operations Platform

## Design Approach
**Design System Approach** inspired by modern enterprise platforms (Linear, Datadog, Vercel Dashboard) prioritizing data clarity, operational efficiency, and professional aesthetics for intensive daily use.

**Core Principles:**
- Information density with clear hierarchy
- Real-time data visibility without visual noise
- Dark-first design for extended operational hours
- Actionable insights with minimal cognitive load
- Professional credibility through restrained design

---

## Color Palette

**Dark Mode (Primary):**
- Primary: 210 100% 55% (professional blue for actions/emphasis)
- Accent: 165 75% 45% (teal for success/active states)
- Warning: 35 100% 55% (amber for alerts/limited capacity)
- Danger: 0 85% 60% (red for critical alerts)
- Background: 220 25% 8% (deep charcoal base)
- Surface: 220 20% 12% (elevated panels)
- Surface Elevated: 220 18% 16% (cards, modals)
- Border: 220 15% 22% (subtle separation)
- Text Primary: 220 15% 95%
- Text Secondary: 220 10% 65%
- Text Muted: 220 8% 45%

**Light Mode:**
- Primary: 210 95% 50%
- Background: 220 15% 98%
- Surface: 0 0% 100%
- Text Primary: 220 18% 15%
- Border: 220 12% 88%

---

## Typography

**Font Family:** 'Inter', sans-serif (optimized for data readability)

**Hierarchy:**
- Dashboard Title: text-2xl font-semibold
- Section Headers: text-lg font-semibold
- Card Headers: text-base font-medium
- Body/Data: text-sm font-normal
- Labels/Meta: text-xs font-medium uppercase tracking-wide
- Metrics (Large): text-4xl font-bold tabular-nums
- Data Tables: text-sm tabular-nums

---

## Layout System

**Spacing Primitives:** 2, 3, 4, 6, 8, 12 (dense spacing for data efficiency)

**Grid Structure:**
- Dashboard: 12-column grid with gap-4 md:gap-6
- Stat cards: Grid 2-4 columns (grid-cols-2 lg:grid-cols-4)
- Main content area: 2/3 width with 1/3 sidebar on desktop
- Padding: p-4 md:p-6 for containers, p-3 md:p-4 for cards
- Section spacing: space-y-4 md:space-y-6

**Container Strategy:**
- Full-width dashboard: w-full
- Max content width: max-w-[1600px] mx-auto
- Sidebar: w-64 fixed (desktop), full-width drawer (mobile)

---

## Component Library

**Top Navigation Bar:**
- Height: h-14 fixed with backdrop-blur-lg bg-background/80
- Logo + workspace switcher (left)
- Global search (center) with cmd+k shortcut hint
- Notifications bell + user avatar dropdown (right)
- Real-time sync indicator (pulsing dot)

**Sidebar Navigation:**
- Grouped categories: Fleet, Production, Orders, Analytics, AI Insights, Settings
- Active state: bg-surface-elevated with primary accent left border
- Icons from Heroicons (truck, chart-bar, document-text, sparkles for AI)
- Collapsible on desktop, drawer on mobile

**Stat Cards (KPI Dashboard):**
- Compact cards: p-4 bg-surface border border-border rounded-lg
- Metric value: Large tabular numbers with text-4xl
- Label: text-xs uppercase text-muted
- Trend indicator: Arrow + percentage with color coding
- Sparkline chart (inline mini-chart showing 24h trend)
- Layout: grid-cols-2 md:grid-cols-4 gap-4

**Data Tables:**
- Zebra striping: even:bg-surface-elevated
- Sticky header: bg-surface with border-b
- Row hover: hover:bg-surface-elevated transition
- Sortable columns: Arrow indicators
- Action column: Right-aligned with icon buttons
- Pagination: Bottom with items-per-page selector
- Density: Compact (h-12 rows) for maximum information

**Map Component:**
- Embedded Mapbox/Google Maps placeholder
- Truck markers: Clustered with count badges
- Active route polylines: Primary color with 60% opacity
- Legend overlay: Top-right corner
- Fullscreen toggle button
- Real-time position updates with smooth transitions

**Charts (Data Visualization):**
- Line charts: Production trends, delivery timelines
- Bar charts: Daily output, fleet utilization
- Donut charts: Order status distribution, fleet status
- Use consistent primary/accent color scheme
- Grid lines: Subtle (border-border color)
- Tooltips: Dark bg-surface-elevated with white text
- Responsive: Stack on mobile, side-by-side on desktop

**AI Insights Panel:**
- Distinct bg-primary/10 background with primary left border
- Sparkles icon indicating AI-generated
- Condensed summary text with key metrics highlighted
- Action buttons: "View Details", "Dismiss"
- Timestamp: "Updated 2m ago"

**Alerts/Notifications:**
- Toast notifications: Top-right corner
- Color-coded by severity (success, warning, danger)
- Auto-dismiss with manual close option
- Stacked for multiple alerts

**Filters & Controls:**
- Date range picker: Preset options (Today, Last 7 days, Last 30 days, Custom)
- Multi-select dropdowns: Checkboxes for fleet selection, order status
- Search with instant filtering
- Compact layout: Horizontal on desktop, accordion on mobile

**Status Badges:**
- Pill-shaped with colored dots: "● Active", "● In Transit", "● Delayed"
- Color mapping: Green (active/completed), Yellow (pending/in-progress), Red (delayed/critical)

---

## Images

**Minimal Image Usage:**
- No hero images (operational dashboard, not marketing)
- Truck photos in fleet detail views: aspect-ratio-video rounded-lg
- User avatars: Circular w-8 h-8 with initials fallback
- Empty states: Simple illustrations (400x300px) for "No data yet"

---

## Dashboard Structure

**Main Dashboard View:**
1. Top KPI Row: 4 stat cards (Active Trucks, Daily Production, Pending Orders, On-Time Delivery %)
2. Fleet Map: Full-width map showing real-time truck locations
3. Production Chart: Line chart with hourly/daily concrete output
4. Recent Orders Table: 10 most recent with status indicators
5. AI Insights: 2-3 actionable recommendations in highlighted panel
6. Quick Actions: Floating action button (bottom-right) for "New Order", "Dispatch Truck"

**Fleet Tracking Page:**
- Split view: Map (60%) + Truck list sidebar (40%)
- Live status updates every 30 seconds
- Filter by status, route, driver

**Production Monitoring:**
- Real-time batch data table
- Quality metrics charts
- Capacity utilization gauge

**Order Management:**
- Kanban board OR table view toggle
- Status columns: Pending → In Production → In Transit → Delivered
- Drag-drop for status updates

---

## Data Visualization Specs

- Chart library: Recharts or Chart.js via CDN
- Consistent color mapping across all charts
- Responsive breakpoints: Stack on <768px
- Interactive tooltips with precise values
- Export buttons for reports (CSV, PDF)

---

## Animations

**Minimal and Purposeful:**
- Skeleton loaders for data fetching (pulse animation)
- Smooth transitions on tab/view switches (duration-200)
- Real-time data: Gentle highlight flash on update
- NO scroll animations, parallax, or decorative effects