# StudyWings — deployment checklist

Work through this list for every production release. Order matters: **database first, then Edge Functions, then the frontend.** Tick an item only after doing it.

## 1. Before releasing

- [ ] `npm ci && npm run build` passes locally; `npm run lint` shows no errors.
- [ ] All changes are committed and pushed; note the commit being released.
- [ ] No secrets in Git: `.env.local` is untracked; `git grep -n -i "service_role\|sk-ant"` finds nothing in `src/`.
- [ ] Migration files are sequential (`0001` … `00NN`) and none was edited after being applied.

## 2. Environment variables and secrets

| Where | Name | Notes |
|---|---|---|
| Cloudflare Worker → Settings → Build → Variables | `VITE_SUPABASE_URL` | Public; build-time |
| Cloudflare Worker → Settings → Build → Variables | `VITE_SUPABASE_ANON_KEY` | Public; build-time; protected by RLS |
| Supabase Edge Function secrets | `ANTHROPIC_API_KEY` | Secret; never in Cloudflare or Git |
| Supabase Edge Function secrets | `ANTHROPIC_MODEL` | Model id used for generation |

- [ ] Cloudflare **build** variables set (not runtime Worker variables: Vite reads them at build time).
- [ ] `npx supabase secrets list` shows `ANTHROPIC_API_KEY` and `ANTHROPIC_MODEL`.
- [ ] The service-role key exists only in Supabase (Edge Functions get it automatically).

## 3. Database migrations

```bash
npx supabase db push --remote --dry-run   # review the list
npx supabase db push --remote             # answer Yes at the prompt
```

- [ ] Dry run lists only the expected new migrations.
- [ ] Push finished without errors.
- [ ] Types regenerated if the schema changed, and the frontend built against them.
- [ ] Supabase dashboard → Database → Advisors (security and performance) shows no new warnings.

## 4. Storage

- [ ] Bucket `resources` exists, is **private**, allows only `application/pdf`, limit 20 MB.
- [ ] Storage policies match `0003_storage.sql` as amended by `0005` and `0011` (no public read, no contributor overwrite).

## 5. Edge Functions

```bash
npx supabase functions deploy resource-access
npx supabase functions deploy generate-questions
```

- [ ] Both functions deployed with JWT verification on.
- [ ] Function logs show no startup errors.

## 6. Frontend (Cloudflare Workers static assets)

- [ ] Worker `studywings-project` connected to the GitHub repository; build command `npm run build`; deploy command `npx wrangler deploy`; production branch `main`.
- [ ] Deployment succeeded; build log shows the pdf.js worker copied and `wrangler deploy` uploading `./dist` (from `wrangler.jsonc`).
- [ ] Live responses include `X-Frame-Options: DENY` and `X-Content-Type-Options: nosniff` (from `public/_headers`).
- [ ] Deep links (e.g. `/departments`, `/admin`) load directly, confirming the SPA rewrite.

## 7. Domain and HTTPS

- [ ] Custom domain added in Cloudflare → Worker → Settings → Domains & Routes (the domain's DNS must be on Cloudflare).
- [ ] HTTPS certificate issued (automatic) and HTTP redirects to HTTPS.
- [ ] Supabase Auth **Site URL** set to the production URL; **Redirect URLs** include `/login` and `/reset-password` on the production domain.
- [ ] Email confirmations on, minimum password length ≥ 8, custom SMTP configured.

## 8. Backup and restore

- [ ] Know the project's backup coverage: Supabase Pro and higher take daily backups (Point-in-Time Recovery is an add-on); the Free plan has **no** automatic backups.
- [ ] Before risky migrations, take a manual dump and store it securely outside the repo:
  ```bash
  npx supabase db dump --remote -f backup-schema.sql
  npx supabase db dump --remote --data-only -f backup-data.sql
  ```
- [ ] Storage files are **not** included in database backups. Keep a separate copy of the `resources` bucket if losing PDFs is unacceptable.
- [ ] Restore has been rehearsed on a separate project: apply the schema dump, then the data dump, then re-upload Storage objects with the same paths.

## 9. After deployment

- [ ] Run section 9 (production smoke test) of [TESTING.md](TESTING.md).
- [ ] First admin exists (see README → Creating the first admin) and can open Admin → Overview.
- [ ] Admin → Resources → Storage health reports no problems.
- [ ] Watch Cloudflare Worker logs (Observability) and Supabase Edge Function logs for errors during the first hour.
- [ ] Tag the release in Git (for example `v3.0`) and push the tag.

## Rollback

- Frontend: Cloudflare → Worker → Deployments → roll back to the previous version (or `npx wrangler rollback`).
- Edge Functions: redeploy from the previous Git tag.
- Database: migrations are forward-only. Write a new migration that reverses the change, or restore from backup as a last resort (this loses data written since the backup).
