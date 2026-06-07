# Catlyn Portfolio Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a complete one-page Vue/Tailwind portfolio for Catlyn Joy Segui from her resume.

**Architecture:** Keep the app as a single Vue SFC because the project is a tiny portfolio starter and the content is static. Use arrays in `<script setup>` for experience, skills, education, and metrics, then render reusable section patterns in the template.

**Tech Stack:** Vue 3, Vite, Tailwind CSS 4.

---

## File Structure

- Modify `src/App.vue`: full portfolio content, data arrays, layout, interactions, and scoped CSS polish.
- Create `src/style.css`: Tailwind import, global typography, smooth scrolling, and base background.
- Modify `src/main.js`: import global styles.
- Modify `index.html`: set language, title, meta description, and theme color.

### Task 1: Metadata And Styling Entry

**Files:**
- Modify: `index.html`
- Modify: `src/main.js`
- Create: `src/style.css`

- [ ] **Step 1: Add global CSS entry**

Create `src/style.css` with Tailwind imported and global base rules:

```css
@import "tailwindcss";

:root {
  font-family: "Aptos", "Segoe UI", system-ui, sans-serif;
  color: #09214a;
  background: #f4f8fc;
  font-synthesis: none;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
  background: #f4f8fc;
}

button,
a {
  -webkit-tap-highlight-color: transparent;
}
```

- [ ] **Step 2: Import the stylesheet**

Update `src/main.js`:

```js
import { createApp } from 'vue'
import './style.css'
import App from './App.vue'

createApp(App).mount('#app')
```

- [ ] **Step 3: Update page metadata**

Update `index.html` with `lang="en"`, title `Catlyn Joy Segui | Client Service Portfolio`, a resume-focused description, and theme color `#0a4ea3`.

### Task 2: Portfolio Page

**Files:**
- Modify: `src/App.vue`

- [ ] **Step 1: Replace starter component**

Build `App.vue` with:

```vue
<script setup>
const metrics = [
  { value: '2023-present', label: 'Client Service Associate at BDO Unibank' },
  { value: 'BA Communication', label: 'New Era University graduate' },
  { value: '2 industries', label: 'Banking and consultative sales experience' },
  { value: '5 core skills', label: 'Service, relationships, inquiries, accounts, communication' },
]

const experiences = [
  {
    company: 'BDO Unibank Inc',
    years: '2023 - Present',
    role: 'Client Service Associate',
    body: 'Assists clients with banking transactions, account inquiries, and financial products while maintaining accurate records, resolving concerns, and following bank policies and procedures.',
  },
  {
    company: 'JBW Floor Center Inc',
    years: '2022 - 2023',
    role: 'Sales Representative',
    body: 'Promoted tile products to residential and commercial clients, prepared quotations, provided product consultations, and maintained customer relationships to support sales growth.',
  },
]

const skills = [
  'Customer Service Excellence',
  'Client Relationship Management',
  'Communication Skills',
  'Customer Inquiry Resolution',
  'Account Management Support',
]

const education = [
  {
    level: 'Bachelor Degree',
    title: 'Bachelor of Arts Major in Communication',
    school: 'New Era University',
    year: 'Graduate | 2022',
  },
  {
    level: 'Senior High School',
    title: 'Humanities and Social Sciences',
    school: 'New Era University Integrated School',
    year: 'Graduate | 2018',
  },
]
</script>
```

Then render hero, metrics, about, experience, skills, education, and contact sections using Tailwind classes.

- [ ] **Step 2: Add scoped visual polish**

Use scoped CSS for subtle background grid, animated entrance, print-friendly basics, and reduced-motion handling.

### Task 3: Verification

**Files:**
- No code files

- [ ] **Step 1: Build**

Run: `npm run build`

Expected: Vite build exits with code 0 and creates `dist`.

- [ ] **Step 2: Browser check**

Run the dev server and inspect the page at desktop and mobile widths. Confirm the hero is visible first, text does not overlap, contact links work, and Tailwind styles are applied.
