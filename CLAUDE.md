# StudyWings

Academic learning and resource-management platform for engineering students.

## Product identity
- Product name: StudyWings
- Purpose: Centralized access to academic notes, PYQs, syllabus, study resources and AI-powered practice.
- Target users: students, approved contributors and administrators.
- Brand personality: modern, professional, trustworthy, clean and student-friendly.
- Keep branding consistent across page titles, navigation, metadata and the interface.

## Stack
- React + TypeScript + Vite
- Tailwind CSS
- React Router
- lucide-react
- react-pdf
- zod
- Supabase: Postgres, Auth, Storage, RLS and Edge Functions (Deno)
- Anthropic Messages API called only from a Supabase Edge Function
- Cloudflare hosting (Workers static assets; `wrangler.jsonc`, `public/_headers`)

Use compatible package versions and commit the lockfile. Do not upgrade major dependencies without checking compatibility.

## Academic domain
Hierarchy:
departments > regulations > semesters > subjects > units > unit_topics

Resource types:
notes | pyq | syllabus

Roles:
student | contributor | admin

Contributor access:
- Keep `profiles.role` separate from contributor request status.
- A user may request contributor access, but cannot grant it to themselves.
- Only an authorized admin can approve or reject a contributor request.
- A rejected or pending contributor request does not grant contributor permissions.

Resource workflow:
- Contributor submissions have status pending | approved | rejected.
- Rejection requires a reason.
- Students can see only approved, non-deleted resources.
- Admin actions write to admin_audit_logs.
- Keep submission records and published resource records distinct, with traceable ownership and source submission references.

## Security
- Security is enforced by Supabase RLS and trusted server-side checks. Frontend role checks are UX only.
- Never expose service-role keys, Anthropic keys or other secrets in frontend code.
- Store secrets in Supabase Edge Function secrets or server environment variables.
- Storage bucket `resources` is private; PDF only; maximum 20 MB by default; use signed URLs.
- Validate authorization, ownership, input and file metadata on the server.
- Users cannot update their own role or privileged request status.
- SECURITY DEFINER functions must set a safe search_path and perform explicit authorization checks.
- Never trust user-supplied IDs or role values without server-side authorization.
- Log sensitive admin actions in admin_audit_logs.

## Responsive design — mandatory
- Build mobile-first; responsiveness is required from the design-system session onward, not postponed until the final session.
- Support phones, tablets, laptops and desktop computers.
- Test at 375px, 390px, 430px, 768px, 1024px, 1280px, 1440px and 1920px.
- No unintended horizontal scrolling, clipped content or overlapping controls.
- Desktop sidebars must adapt to a usable mobile navigation pattern.
- Forms, dialogs, tables, filters, cards and PDF controls must work on narrow screens.
- Use responsive CSS Grid/Flexbox and fluid sizing.
- Use touch-friendly controls; aim for at least 44px touch targets.
- Test portrait and landscape orientations where relevant.

## UI/UX and accessibility
- Use a consistent design system for colors, typography, spacing, borders, radius and shadows.
- Keep the interface clean and professional; avoid excessive gradients and decoration.
- Provide loading, empty, error, success, disabled, hover and keyboard-focus states.
- Use semantic HTML, accessible labels, keyboard navigation and sufficient contrast.
- Use confirmation dialogs for destructive actions.
- Do not use fake statistics, fake academic content or misleading success messages.
- All buttons, links and forms must perform their advertised actions.

## Engineering quality
- No mock data in production flows and no hardcoded academic records.
- Academic content and dashboard statistics must come from Supabase.
- Validate inputs on frontend and backend.
- Prevent duplicate submissions where relevant.
- Paginate large lists and select only required database columns.
- Reuse `src/components/ui` before creating new UI components.
- Keep components small, typed, reusable and maintainable.
- Use lazy-loaded routes and suitable Suspense fallbacks.
- Handle storage/database partial failures and avoid orphaned files.
- Every data-driven page must handle loading, empty, error and success states.

## AI rules
- AI generation must use real unit_topics from the database; never silently fall back to generic knowledge.
- Verify JWT, validate inputs, enforce server-side quotas and handle provider errors.
- Keep provider keys in Edge Function secrets.
- Validate model output with zod before saving or returning it.
- Make model name configurable through an environment variable.

## Project structure
src/
  components/
    ui/
    admin/
    pdf/
  pages/
    auth/
    admin/
    contributor/
    student/
  layouts/
  hooks/
  services/
  types/
  context/
  lib/
supabase/
  migrations/
  functions/

## Development rules
- Edit only files named in the current task unless a necessary dependency is identified; explain any extra file touched.
- Do not rewrite working modules without a clear reason.
- Run `npx tsc --noEmit` after relevant changes.
- Run `npm run build` before completing major milestones.
- Keep replies concise: list changed files, checks run and any remaining manual checks.
- Do not claim checks passed unless they were actually run.

## Current phase
Session 18 — documentation and deployment
