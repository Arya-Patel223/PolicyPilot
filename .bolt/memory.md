# Project memory

## Product intent & audience

- **PolicyPilot Enterprise** — front-end prototype for an enterprise policy and compliance management web app.
- Audience: companies needing to manage internal policies and compliance in one dashboard.
- Core screens: Dashboard, AI Copilot, Policies, Search, Upload, Compliance, Reports, Team, Billing, Settings.

## Brand personality & voice

- Enterprise/professional tone with modern, polished presentation.
- AI features foregrounded (dedicated "AI Copilot" screen, "Ask AI" button, "AI" badge).

## Visual design & UX direction

- Single dashboard layout: collapsible sidebar navigation + top bar.
- Top bar contains policy search shortcut, "Ask AI" button, notifications, light/dark mode toggle.
- Styling via Tailwind with light/dark theming already implemented.
- Built on a reusable component library (consistent components across screens).

## Decisions, constraints & rationale

- Framework: Vite + React.
- Currently a **demo with sample data only**: hard-coded user profile (Jane Doe), no sign-in, no database, no persistence.
- No changes made to the website in this turn (read-only inspection).
- Inferred candidate next step: connect to Supabase for real persistence of policies, team members, and uploads (not yet confirmed by user).

## Open questions & assumptions

- Backend choice (Supabase suggested but not confirmed) and data model are undecided.
- Auth flow and real user accounts not yet specified.
- AI Copilot integration (real API vs. mock) unknown.
- Scope of "Compliance" and "Reports" features beyond demo charts is unclear.