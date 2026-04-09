---
name: saas-ui-redesign
description: Redesign the inventory app UI from a horizontal top-nav layout to a modern SaaS-style vertical sidebar layout. Invoke this skill when the user wants a sidebar nav, polished SaaS look, or left-nav layout.
---

# SaaS UI Redesign: Top-Nav to Vertical Sidebar

Transform the current horizontal top-nav layout into a modern SaaS sidebar layout. Follow every step in order. All CSS values are exact — do not substitute or approximate.

---

## Overview

| Step | File | What Changes |
|------|------|-------------|
| 1 | `client/src/App.vue` | Rebuild `<template>` (top-nav → sidebar); replace entire `<style>` block |
| 2 | `client/src/components/FilterBar.vue` | `top: 70px` → `top: 0`; remove max-width centering from container |
| 3 | `client/src/components/LanguageSwitcher.vue` | Append dark-sidebar CSS overrides; flip dropdown to open upward |
| 4 | `client/src/components/ProfileMenu.vue` | Same dark-sidebar overrides + upward dropdown |

No view files (`views/*.vue`) require changes — they use only global utility classes that are preserved verbatim in the rewritten App.vue styles.

---

## Step 1 — `client/src/App.vue`

### 1a. Replace the `<template>` block

Replace everything between `<template>` and `</template>` with the following. **Do not touch the `<script>` block** — imports, setup(), and component registrations stay exactly as-is.

```html
<template>
  <div class="app">

    <!-- LEFT SIDEBAR -->
    <aside class="sidebar">

      <!-- Logo -->
      <div class="sidebar-logo">
        <h1>{{ t('nav.companyName') }}</h1>
        <span class="sidebar-subtitle">{{ t('nav.subtitle') }}</span>
      </div>

      <!-- Navigation Links -->
      <nav class="sidebar-nav">
        <router-link to="/" :class="{ active: $route.path === '/' }">
          <svg class="nav-icon" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect x="2" y="2" width="7" height="7" rx="1" fill="currentColor"/>
            <rect x="11" y="2" width="7" height="7" rx="1" fill="currentColor"/>
            <rect x="2" y="11" width="7" height="7" rx="1" fill="currentColor"/>
            <rect x="11" y="11" width="7" height="7" rx="1" fill="currentColor"/>
          </svg>
          <span>{{ t('nav.overview') }}</span>
        </router-link>

        <router-link to="/inventory" :class="{ active: $route.path === '/inventory' }">
          <svg class="nav-icon" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect x="2" y="3" width="16" height="3" rx="1" fill="currentColor"/>
            <rect x="2" y="8.5" width="16" height="3" rx="1" fill="currentColor"/>
            <rect x="2" y="14" width="16" height="3" rx="1" fill="currentColor"/>
          </svg>
          <span>{{ t('nav.inventory') }}</span>
        </router-link>

        <router-link to="/orders" :class="{ active: $route.path === '/orders' }">
          <svg class="nav-icon" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M3 5h14M3 9h14M3 13h8" stroke="currentColor" stroke-width="1.75" stroke-linecap="round"/>
            <circle cx="15" cy="14.5" r="3" stroke="currentColor" stroke-width="1.75"/>
            <path d="M14 14.5l.75.75 1.5-1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          <span>{{ t('nav.orders') }}</span>
        </router-link>

        <router-link to="/spending" :class="{ active: $route.path === '/spending' }">
          <svg class="nav-icon" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
            <circle cx="10" cy="10" r="7.5" stroke="currentColor" stroke-width="1.75"/>
            <path d="M10 6v1.5M10 12.5V14M7.5 11.5c0 .83.67 1.5 1.5 1.5h2a1.5 1.5 0 000-3H9a1.5 1.5 0 010-3h2c.83 0 1.5.67 1.5 1.5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
          </svg>
          <span>{{ t('nav.finance') }}</span>
        </router-link>

        <router-link to="/demand" :class="{ active: $route.path === '/demand' }">
          <svg class="nav-icon" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M2 14l4-4 3 3 4-5 5 3" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M2 17h16" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
          </svg>
          <span>{{ t('nav.demandForecast') }}</span>
        </router-link>

        <router-link to="/reports" :class="{ active: $route.path === '/reports' }">
          <svg class="nav-icon" viewBox="0 0 20 20" fill="none" xmlns="http://www.w3.org/2000/svg">
            <rect x="3" y="2" width="14" height="16" rx="2" stroke="currentColor" stroke-width="1.75"/>
            <path d="M7 7h6M7 10h6M7 13h4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
          </svg>
          <span>{{ t('nav.reports') }}</span>
        </router-link>
      </nav>

      <!-- Bottom Controls -->
      <div class="sidebar-bottom">
        <LanguageSwitcher />
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <!-- RIGHT MAIN AREA -->
    <div class="main-wrapper">
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <!-- Modals — preserve existing event bindings exactly as they were -->
    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />
    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />

  </div>
</template>
```

> **Note on `t()` keys:** The existing `<script>` already imports and calls `useI18n()`. The keys `t('nav.companyName')`, `t('nav.subtitle')`, `t('nav.overview')`, `t('nav.inventory')`, `t('nav.orders')`, `t('nav.finance')`, `t('nav.demandForecast')`, `t('nav.reports')` already exist in both `client/src/locales/en.js` and `ja.js`. Do not add new translation keys.

---

### 1b. Replace the entire `<style>` block

Delete everything between `<style>` and `</style>` and replace with exactly the CSS below. This preserves all existing global utility classes (badges, tables, cards, stat-cards) while replacing all layout and nav classes.

```css
/* ============================================================
   RESET & BASE
   ============================================================ */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto,
    Oxygen, Ubuntu, Cantarell, sans-serif;
  background: #0f172a;
  color: #1e293b;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* ============================================================
   APP SHELL — horizontal split
   ============================================================ */
.app {
  display: flex;
  flex-direction: row;
  min-height: 100vh;
}

/* ============================================================
   SIDEBAR
   ============================================================ */
.sidebar {
  width: 240px;
  min-width: 240px;
  background: #0f172a;
  display: flex;
  flex-direction: column;
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  z-index: 200;
  border-right: 1px solid #1e293b;
}

/* Logo area */
.sidebar-logo {
  padding: 1.5rem 1.25rem 1.25rem;
  border-bottom: 1px solid #1e293b;
  flex-shrink: 0;
}

.sidebar-logo h1 {
  font-size: 1.125rem;
  font-weight: 700;
  color: #f8fafc;
  letter-spacing: -0.025em;
  line-height: 1.3;
}

.sidebar-subtitle {
  display: block;
  font-size: 0.75rem;
  color: #64748b;
  font-weight: 400;
  margin-top: 0.25rem;
}

/* Nav links */
.sidebar-nav {
  flex: 1;
  padding: 0.75rem;
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
  overflow-y: auto;
}

.sidebar-nav a {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.625rem 0.875rem;
  color: #94a3b8;
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  border-radius: 6px;
  transition: all 0.15s ease;
  border-left: 3px solid transparent;
}

.sidebar-nav a:hover {
  color: #e2e8f0;
  background: #1e293b;
  border-left-color: #334155;
}

.sidebar-nav a.active {
  color: #f8fafc;
  background: #1e293b;
  border-left-color: #2563eb;
}

.nav-icon {
  width: 18px;
  height: 18px;
  flex-shrink: 0;
}

/* Bottom controls */
.sidebar-bottom {
  padding: 0.875rem;
  border-top: 1px solid #1e293b;
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
  flex-shrink: 0;
}

/* ============================================================
   MAIN WRAPPER — fills space to the right of the fixed sidebar
   ============================================================ */
.main-wrapper {
  margin-left: 240px;
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background: #f8fafc;
}

/* ============================================================
   MAIN CONTENT
   ============================================================ */
.main-content {
  flex: 1;
  max-width: 1360px;
  width: 100%;
  padding: 1.5rem 2rem;
}

/* ============================================================
   PAGE HEADER
   ============================================================ */
.page-header {
  margin-bottom: 1.5rem;
}

.page-header h2 {
  font-size: 1.875rem;
  font-weight: 700;
  color: #0f172a;
  margin-bottom: 0.375rem;
  letter-spacing: -0.025em;
}

.page-header p {
  color: #64748b;
  font-size: 0.938rem;
}

/* ============================================================
   STATS / KPI GRID
   ============================================================ */
.stats-grid,
.kpi-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.25rem;
  margin-bottom: 1.5rem;
}

.stat-card {
  background: white;
  padding: 1.25rem;
  border-radius: 10px;
  border: 1px solid #e2e8f0;
  transition: all 0.2s ease;
}

.stat-card:hover {
  border-color: #cbd5e1;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

.stat-label {
  color: #64748b;
  font-size: 0.875rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 0.625rem;
}

.stat-value {
  font-size: 2.25rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.stat-card.warning .stat-value { color: #ea580c; }
.stat-card.success .stat-value { color: #059669; }
.stat-card.danger  .stat-value { color: #dc2626; }
.stat-card.info    .stat-value { color: #2563eb; }

/* ============================================================
   CARDS
   ============================================================ */
.card {
  background: white;
  border-radius: 10px;
  padding: 1.25rem;
  border: 1px solid #e2e8f0;
  margin-bottom: 1.25rem;
  transition: all 0.2s ease;
}

.card:hover {
  border-color: #cbd5e1;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1.5rem;
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid #e2e8f0;
}

.card-title {
  font-size: 1.125rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

/* ============================================================
   TABLES
   ============================================================ */
.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: #f8fafc;
  border-top: 1px solid #e2e8f0;
  border-bottom: 1px solid #e2e8f0;
}

th {
  text-align: left;
  padding: 0.5rem 0.75rem;
  font-weight: 600;
  color: #475569;
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

td {
  padding: 0.5rem 0.75rem;
  border-top: 1px solid #f1f5f9;
  color: #334155;
  font-size: 0.875rem;
}

tbody tr {
  transition: background-color 0.15s ease;
}

tbody tr:hover {
  background: #f8fafc;
}

/* ============================================================
   BADGES
   ============================================================ */
.badge {
  display: inline-block;
  padding: 0.313rem 0.75rem;
  border-radius: 6px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.025em;
}

.badge.success    { background: #d1fae5; color: #065f46; }
.badge.warning    { background: #fed7aa; color: #92400e; }
.badge.danger     { background: #fecaca; color: #991b1b; }
.badge.info       { background: #dbeafe; color: #1e40af; }
.badge.increasing { background: #d1fae5; color: #065f46; }
.badge.decreasing { background: #fecaca; color: #991b1b; }
.badge.stable     { background: #e0e7ff; color: #3730a3; }
.badge.high       { background: #fecaca; color: #991b1b; }
.badge.medium     { background: #fed7aa; color: #92400e; }
.badge.low        { background: #dbeafe; color: #1e40af; }

/* ============================================================
   STATE CLASSES
   ============================================================ */
.loading {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}

.error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
  padding: 1rem;
  border-radius: 8px;
  margin: 1rem 0;
  font-size: 0.938rem;
}

/* ============================================================
   SECTION TITLES
   ============================================================ */
.section-title {
  font-size: 1rem;
  font-weight: 600;
  color: #0f172a;
  margin-bottom: 1rem;
  letter-spacing: -0.01em;
}
```

---

## Step 2 — `client/src/components/FilterBar.vue`

Two targeted edits only. Do not touch `<template>` or `<script>`.

**Edit 1:** In the scoped `<style>` block, find `.filters-bar` and change `top: 70px` to `top: 0`:

```css
/* Before */
top: 70px;

/* After */
top: 0;
```

**Edit 2:** Find `.filters-container` and remove `max-width: 1600px` and `margin: 0 auto`. The result should look like:

```css
.filters-container {
  padding: 0 2rem;
  display: flex;
  align-items: center;
  gap: 1rem;
}
```

---

## Step 3 — `client/src/components/LanguageSwitcher.vue`

The component now renders on a dark sidebar (`#0f172a`). **Append** these rules at the very end of the existing `<style scoped>` block. Do not remove or modify any existing rules:

```css
/* Dark sidebar context overrides */
.language-button {
  background: transparent;
  border-color: #334155;
  color: #94a3b8;
  width: 100%;
  justify-content: flex-start;
}

.language-button:hover {
  background: #1e293b;
  border-color: #475569;
  color: #e2e8f0;
}

.globe-icon {
  color: #64748b;
}

.language-label {
  color: #94a3b8;
}

.chevron {
  color: #64748b;
  margin-left: auto;
}

/* Open dropdown upward — avoids clipping at bottom of sidebar */
.dropdown-menu {
  bottom: calc(100% + 0.5rem);
  top: auto;
  left: 0;
  right: auto;
}
```

---

## Step 4 — `client/src/components/ProfileMenu.vue`

Same treatment. **Append** at the end of the existing `<style scoped>` block:

```css
/* Dark sidebar context overrides */
.profile-button {
  background: transparent;
  border-color: #334155;
  color: #94a3b8;
  width: 100%;
  justify-content: flex-start;
}

.profile-button:hover {
  background: #1e293b;
  border-color: #475569;
}

.profile-name {
  color: #e2e8f0;
  font-size: 0.813rem;
}

.chevron {
  margin-left: auto;
  color: #64748b;
}

/* Open dropdown upward — avoids clipping at bottom of sidebar */
.dropdown-menu {
  bottom: calc(100% + 0.5rem);
  top: auto;
  left: 0;
  right: auto;
  min-width: 240px;
}
```

---

## CSS Measurements Reference

| Token | Value |
|-------|-------|
| Sidebar width | `240px` |
| Sidebar background | `#0f172a` |
| Sidebar `position` | `fixed` |
| Sidebar height | `100vh` |
| Sidebar border-right | `1px solid #1e293b` |
| Internal dividers | `1px solid #1e293b` |
| Logo padding | `1.5rem 1.25rem 1.25rem` |
| Logo h1 font-size | `1.125rem`, weight 700, color `#f8fafc` |
| Logo subtitle color | `#64748b` |
| Nav link padding | `0.625rem 0.875rem` |
| Nav link border-left | `3px solid transparent` (default) |
| Nav link gap | `0.75rem` |
| Nav link default color | `#94a3b8` |
| Nav link hover bg | `#1e293b`, border `#334155`, color `#e2e8f0` |
| Nav link active bg | `#1e293b`, border `#2563eb`, color `#f8fafc` |
| Nav icon size | `18px × 18px` |
| Sidebar-bottom padding | `0.875rem` |
| `.main-wrapper` margin-left | `240px` |
| `.main-wrapper` background | `#f8fafc` |
| `.main-content` padding | `1.5rem 2rem` |
| `.main-content` max-width | `1360px` |
| FilterBar `top` | `0` |
| `body` background | `#0f172a` |

---

## SVG Icons Per Route

All icons: `viewBox="0 0 20 20"`, `fill="none"`, `currentColor` inherits the link's color state.

| Route | Shape | Key elements |
|-------|-------|-------------|
| `/` | 2×2 grid of squares | Four `<rect>` at (2,2), (11,2), (2,11), (11,11) — 7×7, rx=1, `fill="currentColor"` |
| `/inventory` | Three horizontal bars | Three `<rect>` — width 16, x=2, y at 3/8.5/14, height 3, rx=1, `fill="currentColor"` |
| `/orders` | Lines + checkmark circle | Three `<path>` lines + `<circle>` cx=15 cy=14.5 r=3 + checkmark path |
| `/spending` | Dollar coin | `<circle>` r=7.5 + dollar sign `<path>` using `stroke="currentColor"` |
| `/demand` | Trend sparkline | Zigzag `<path>` + baseline `<path>`, both `stroke="currentColor"` |
| `/reports` | Document with lines | `<rect>` outer + three inner `<path>` lines, `stroke="currentColor"` |

Full SVG markup for each is provided in Step 1a above.

---

## Verification with Playwright

After all edits are saved and the Vite dev server is running, run these checks using `mcp__playwright__*` tools against `http://localhost:3000`:

1. **Layout structure** — assert `.sidebar` exists; assert `.top-nav` does NOT exist
2. **Sidebar dimensions** — `document.querySelector('.sidebar').getBoundingClientRect()` → width=240, top=0, height=window.innerHeight
3. **Active state on `/`** — router-link for `"/"` has class `active`; computed `border-left-color` is `rgb(37, 99, 235)`
4. **Active state updates** — click `/inventory` link; assert `/inventory` link is active, `/` link is not
5. **FilterBar sticky** — computed `position` = `sticky`, computed `top` = `0px`
6. **Controls in sidebar** — assert `.sidebar` contains `.language-switcher` (or equivalent); assert `.sidebar` contains `.profile-menu` (or equivalent)
7. **Dropdown opens upward** — click language button; assert `.dropdown-menu` bounding rect bottom is less than button bounding rect top
8. **All routes render** — navigate to each of `/`, `/inventory`, `/orders`, `/spending`, `/demand`, `/reports`; assert `.sidebar` visible, `.main-content` visible, no console errors

---

## Common Pitfalls

**1. FilterBar `top` not updated.**
The old `top: 70px` offset was relative to the fixed header. The sidebar is fixed; `.main-wrapper` is the scroll container. Set `top: 0` or sticky won't work correctly.

**2. `margin-left: 240px` missing on `.main-wrapper`.**
Because `.sidebar` is `position: fixed`, it's out of normal flow. Without `margin-left: 240px` on `.main-wrapper`, content renders behind the sidebar.

**3. Dropdowns clipping at screen bottom.**
Both LanguageSwitcher and ProfileMenu default to opening downward (`top: 100%`). At the sidebar bottom they clip off-screen. The `bottom: calc(100% + 0.5rem); top: auto` override in Steps 3 and 4 corrects this.

**4. White flash behind sidebar on wide screens.**
Set `body { background: #0f172a }` so the sidebar background matches any area between the sidebar edge and the viewport edge.

**5. `t('nav.reports')` key missing.**
Check `client/src/locales/en.js`. If `nav.reports` does not exist, use the literal string `"Reports"` / `"レポート"` inline rather than adding translation keys — keep scope minimal.

**6. Scoped style overrides in Steps 3 and 4 not applying.**
The rules are appended to the component's own `<style scoped>` block, so they carry the Vue scope attribute and apply correctly to that component's own elements. No `:deep()` is needed.
