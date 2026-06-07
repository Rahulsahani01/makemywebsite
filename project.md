Design a multi-screen web application UI for a SaaS platform called "PortfolioAI" — an AI-powered service that converts a user's resume into a professional portfolio website.

---

## Brand & Style

- Modern, clean, professional SaaS aesthetic
- Color palette: Deep navy (#0F172A) as primary, electric indigo (#6366F1) as accent, white backgrounds for content areas
- Font: Inter or similar sans-serif
- Subtle gradients, rounded corners (12px), card-based layouts
- Inspired by tools like Linear, Vercel, and Notion

---

## Screens to Design

### 1. Landing Page (Marketing)
- Hero section: headline "Turn Your Resume Into a Portfolio Website in Minutes", subheadline, CTA button "Get Started Free"
- Features section: 3 cards — Upload Resume, Pick a Template, Publish Instantly
- Pricing section: 2 plans (Free Preview / Pro Publishing at ₹499/month)
- Simple navbar: Logo, Features, Pricing, Login, Sign Up button

### 2. Authentication Screen
- Clean centered card
- Tabs: "Sign Up" and "Log In"
- Fields: Email, Password (and Name for signup)
- Google OAuth button
- Minimal, no distractions

### 3. Dashboard (Post Login)
- Left sidebar navigation: Dashboard, My Resume, Templates, My Site, Settings
- Main area shows:
  - Status card: Current step in progress (e.g., "Resume uploaded — Pick a template")
  - Resume status card: filename, parse status (Parsed / Processing / Failed)
  - Site status card: slug URL, status badge (Draft / Published), "View Site" button
  - Quick action buttons: Upload New Resume, Change Template, Publish Site

### 4. Resume Upload Screen
- Large dashed drag-and-drop zone: "Drop your PDF or DOCX here"
- File browse button
- Supported formats note
- Upload progress bar
- After upload: show extracted JSON fields in an editable form:
  - Name, Title, Summary (textarea)
  - Skills (tag input)
  - Experience (repeatable card: Company, Role, Duration, Description)
  - Education (repeatable card)
  - Projects (repeatable card: Name, Description, URL)
- Save & Continue button

### 5. Template Selection Screen
- Grid of portfolio template cards (4 templates):
  - Modern Developer
  - Creative Designer
  - Minimal Portfolio
  - Student Portfolio
- Each card: thumbnail preview image, template name, category badge, "Select" button
- Selected state: highlighted border with checkmark
- "Preview with My Data" button at bottom

### 6. Live Preview Screen
- Full-width preview of the selected template rendered with user's data
- Top bar with: "← Back to Templates", template name, "Looks Good — Publish" CTA button
- The preview itself should show a realistic portfolio layout:
  - Hero with name and title
  - Skills section
  - Experience timeline
  - Projects grid

### 7. Publish / Payment Screen
- Plan selection: Free (preview only) vs Pro (₹499/month — custom URL, hosting, CDN)
- Slug/username input field: portfolio.company.com/[your-slug]
- Availability check indicator (green checkmark or red X)
- Razorpay payment button
- After payment: success state with confetti, showing the live URL

### 8. My Site Screen (Post Publish)
- Live URL displayed prominently: portfolio.company.com/rahul with copy button
- Site stats: Views (mock), Last Updated date
- Action buttons: Edit Content, Change Template, Unpublish
- Danger zone: Delete Site

---

## Component Notes

- Use a consistent sidebar for all authenticated screens
- Mobile responsive layouts for all screens
- Show loading/skeleton states where async operations occur (resume parsing, publishing)
- Use status badges: grey = Draft, yellow = Processing, green = Published, red = Failed
- Toast notifications for success/error actions

---

## User Flow to Represent

Sign Up → Upload Resume → Review Extracted Data → Choose Template → Preview → Pay & Publish → View Live Site





UI guidance : 
Frontend (Next.js + TypeScript + Tailwind)
├── app/
│   ├── page.tsx              → Landing page
│   ├── login/page.tsx        → Auth
│   ├── dashboard/page.tsx    → Dashboard
│   ├── upload/page.tsx       → Resume upload
│   ├── templates/page.tsx    → Template picker
│   ├── preview/page.tsx      → Live preview
│   └── publish/page.tsx      → Payment + publish
│
├── app/api/                  → API routes (replaces some Express endpoints)
│   ├── auth/
│   ├── resumes/
│   └── sites/
│
└── components/
    └── templates/
        ├── ModernDeveloper.tsx
        ├── CreativeDesigner.tsx
        └── MinimalPortfolio.tsx