# ShareCare — Design Reference for Claude

When building or editing any HTML page for this project, follow this design system exactly. Do not introduce new colors, fonts, or layout patterns.

---

## Color Tokens (CSS variables in `assets/style.css`)

```css
--primary:       #4E8C75   /* sage teal — main brand color */
--primary-dark:  #3A6E59   /* darker teal for hover states */
--primary-light: #E8F2EE   /* light teal for backgrounds */
--primary-mid:   #C2DDD4   /* mid teal for borders */
--accent:        #E8957A   /* dusty rose — secondary color */
--accent-dark:   #C97860
--accent-light:  #FDF0EB
--bg:            #F7F5F0   /* page background */
--bg-alt:        #EFEDE8   /* alternate background */
--card:          #FFFFFF   /* card/panel background */
--text:          #1E2D27   /* primary text */
--text-muted:    #6B7F78   /* secondary text */
--text-light:    #9FB0A9   /* placeholder/hint text */
--border:        #E2DED8
--border-light:  #EDE9E3
```

---

## Typography

- **Headings (h1, h2, h3):** `DM Serif Display` — serif, used for titles, post headings, card titles
- **Body / UI:** `DM Sans` — clean sans-serif for all other text
- **Icons:** Remixicon 4.6.0 — `ri-` prefix classes

```html
<!-- Always include these in <head> -->
<link href="https://cdnjs.cloudflare.com/ajax/libs/remixicon/4.6.0/remixicon.min.css" rel="stylesheet">
<link rel="stylesheet" href="../assets/style.css">
```

---

## Page Layout — Sidebar App Shell

Every authenticated page uses this exact structure:

```html
<div class="sc-app">
  <aside class="sc-sidebar">
    <a href="../index.html" class="sc-logo">
      <i class="ri-heart-pulse-fill"></i> ShareCare
    </a>

    <div class="sc-sidebar-section">Section Label</div>
    <ul class="sc-sidebar-menu">
      <li><a href="page.html" class="sc-sidebar-item active">
        <i class="ri-icon-name"></i> Label
      </a></li>
    </ul>

    <div class="sc-sidebar-footer">
      <div class="sc-user-chip">
        <img src="..." alt="User">
        <div>
          <div class="sc-user-name" id="userName">Loading...</div>
          <div class="sc-user-role">Patient</div>
        </div>
        <i class="ri-logout-box-r-line sc-logout" onclick="logOut()"></i>
      </div>
    </div>
  </aside>

  <div class="sc-main">
    <div class="sc-topbar">
      <div>
        <div class="sc-topbar-title">Page Title</div>
        <div class="sc-topbar-sub">Subtitle</div>
      </div>
      <div class="sc-topbar-right">
        <!-- action buttons here -->
      </div>
    </div>
    <div class="sc-content">
      <!-- page content here -->
    </div>
  </div>
</div>
```

---

## Sidebar Navigation — Patient

```html
<div class="sc-sidebar-section">Medicine</div>
<ul class="sc-sidebar-menu">
  <li><a href="dashboard.html" class="sc-sidebar-item"><i class="ri-file-list-3-line"></i> My Requests</a></li>
  <li><a href="new-request.html" class="sc-sidebar-item"><i class="ri-add-circle-line"></i> New Request</a></li>
</ul>
<div class="sc-sidebar-section">Community</div>
<ul class="sc-sidebar-menu">
  <li><a href="../community/feed.html" class="sc-sidebar-item"><i class="ri-home-smile-2-line"></i> Feed</a></li>
  <li><a href="../community/new-post.html" class="sc-sidebar-item"><i class="ri-edit-line"></i> New Post</a></li>
  <li><a href="../community/feed.html" class="sc-sidebar-item"><i class="ri-bookmark-3-line"></i> Saved</a></li>
</ul>
```

---

## Script Block — Every Authenticated Page

Every page must load `env.js` before the module script:

```html
<script src="../js/env.js"></script>
<script type="module">
  import { requireAuth, logOut } from '../js/auth.js';
  window.logOut = logOut;

  requireAuth(async (profile) => {
    document.getElementById('userName').textContent = profile.name || 'User';
    // page logic here
  });
</script>
```

---

## Buttons

```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-outline">Outline</button>
<button class="btn btn-ghost">Ghost</button>
<button class="btn btn-danger">Danger</button>
<button class="btn btn-sm">Small</button>
<button class="btn btn-lg">Large</button>
```

---

## Badges & Status

```html
<span class="badge badge-primary">Primary</span>
<span class="badge badge-accent">Accent</span>
<span class="badge badge-success">Success</span>
<span class="badge badge-warning">Warning</span>
<span class="badge badge-danger">Danger</span>
<span class="badge badge-gray">Gray</span>

<!-- Request status badges -->
<span class="status-pending"><i class="ri-time-line"></i> Pending</span>
<span class="status-confirmed"><i class="ri-check-line"></i> Confirmed</span>
<span class="status-ready"><i class="ri-checkbox-circle-line"></i> Ready</span>
<span class="status-collected"><i class="ri-archive-line"></i> Collected</span>
```

---

## Cards

```html
<div class="card card-pad">Content</div>
<div class="card card-pad-lg">Content with more padding</div>
```

---

## Forms

```html
<div class="form-group">
  <label class="form-label">Label</label>
  <div class="input-wrap">
    <i class="ri-mail-line input-icon"></i>
    <input type="text" class="form-input has-icon" placeholder="...">
  </div>
  <div class="form-hint">Hint text</div>
</div>

<textarea class="form-input" style="min-height:120px;"></textarea>

<select class="form-select">
  <option>Option</option>
</select>
```

---

## Disclaimer Banner

Always shown on community pages and any page involving health content:

```html
<div class="disclaimer">
  <i class="ri-information-line"></i>
  <span>This community shares personal experiences only — not medical advice. Always consult your doctor.</span>
</div>
```

---

## Empty State

```html
<div class="empty-state">
  <i class="ri-inbox-line"></i>
  <h3>Nothing here yet</h3>
  <p>Descriptive message about what will appear here.</p>
</div>
```

---

## Community-Specific Patterns

### Post Card (feed)
```html
<a href="post-detail.html?id=..." class="post-card">
  <img src="..." class="post-card-img" alt="...">  <!-- optional -->
  <div class="post-card-body">
    <div class="post-header">
      <img src="..." class="post-avatar" alt="...">
      <div>
        <div class="post-author-name">Name</div>
        <div class="post-author-role">Patient · 2 hrs ago</div>
      </div>
      <span class="badge badge-primary" style="margin-left:auto;">Category</span>
    </div>
    <div class="post-title">Post Title</div>
    <div class="post-excerpt">Excerpt text...</div>
    <div class="post-footer">
      <div class="post-meta">
        <div class="post-meta-item"><i class="ri-thumb-up-line"></i> 12 helpful</div>
        <div class="post-meta-item"><i class="ri-chat-3-line"></i> 5 comments</div>
      </div>
    </div>
  </div>
</a>
```

### Category Pills
```html
<div class="category-pills">
  <div class="pill active"><i class="ri-apps-2-line"></i> All</div>
  <div class="pill"><i class="ri-restaurant-line"></i> Recipes</div>
  <div class="pill"><i class="ri-run-line"></i> Exercise</div>
  <div class="pill"><i class="ri-snack-line"></i> Snacks</div>
  <div class="pill"><i class="ri-heart-3-line"></i> Support</div>
  <div class="pill"><i class="ri-lightbulb-line"></i> Tips & Tricks</div>
  <div class="pill"><i class="ri-question-answer-line"></i> Ask Community</div>
</div>
```

---

## Firebase Version

Always use **Firebase 10.12.0** — never use older versions like 10.7.0:

```javascript
import { ... } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js";
import { ... } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";
```

---

## Key Rules

1. Never hardcode colors — always use CSS variables
2. Never use `window.location.href` for logout — always call `logOut()`
3. Always load `env.js` before any module script
4. Always use `requireAuth()` on authenticated pages
5. `sc-sidebar-item active` — only the current page's link gets `active`
6. Firebase version is always `10.12.0` — never change this
7. All community pages must show the medical disclaimer
8. Post categories: Recipes, Exercise, Snacks, Support, Tips & Tricks, Ask Community