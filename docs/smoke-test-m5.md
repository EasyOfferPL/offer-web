# M5 smoke test and acceptance evidence

Run date: 2026-12-20
Branch: `fe-019-m5` (based on `preview/ui-polish`)
Environment: production Docker image `easyoffer/offer-web:local` (Vite production
build served by `nginx:stable-alpine`), served same-origin on
`http://127.0.0.1:8088`, backed by `offer-service` local Compose stack with the
persisted dataset (`22 123` offers, `29` categories, sources `JUST_JOIN_IT` and
`THE_PROTOCOL_IT`). Data and UI are real — `mock:api` was not used.

## Deployment checks (FE-019)

| Check | Expected | Result |
| --- | --- | --- |
| `GET /healthz` | `200`, body `ok` | PASS (`healthy` from container healthcheck) |
| `GET /` | `200`, `index.html`, `Cache-Control: no-cache` | PASS |
| `GET /offers/17` (SPA deep link) | `200`, same app shell | PASS |
| `GET /api/offers?size=2` via nginx | `200`, JSON from backend | PASS, `totalElements=22123` |
| `GET` / `POST /api/v1.0/admin/datasets` | blocked at edge `404` | PASS (both `404`) |
| Static `/assets/index-*.js` | `200`, long-lived cache | PASS, `max-age=31536000` |
| Security headers | present | PASS (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`) |
| Secret/admin scan of `src/` | no matches | PASS (clean) |
| Secret/admin scan of image bundle | no matches | PASS (clean; only `/api` base path present) |
| Production build / lint / tests | green | PASS (`npm run build`, `npm run lint`, `20/20` tests) |

## Browser smoke test (FE-017)

All routes were opened in Chromium against `http://127.0.0.1:8088` with zero
console errors.

| Scenario | Result |
| --- | --- |
| `/offers` default list | PASS — dataset stats `22123` offers, `1107` pages, `29` categories; cards render with humanized source and rounded salary block (`16px`, same as card) |
| Title filter via UI form (`Oracle Forms and Reports Developer`) | PASS — URL keeps `titles=...`, 1 result, salary `130 – 160 PLN / hour (net)` shown in rounded salary box |
| Source filter via UI form (`THE_PROTOCOL_IT`) | PASS — URL keeps `sources=THE_PROTOCOL_IT`, `3355` offers / `168` pages, 20 cards on page |
| Click offer card → `/offers/22116` | PASS — SPA navigation works, hero, meta cards, technologies, `Open original posting`, no UUID/Created/Updated/raw technical fields |
| `/analytics` overview | PASS — cards for Technologies, Trends, Salaries, Completeness |
| `/analytics/technologies` | PASS — stats `21711` eligible / `11929` technologies, ranked table with counts, share and denominator; no technical scope meta block |
| `/analytics/technologies/trend?technologyName=Java&dateFrom=2026-01-01&dateTo=2026-11-25` | PASS — 11 monthly rows including zero months, chart + exact table; no technical `Period field` / `Month assignment` block |
| Inverted analytics range (`2026-11-25` → `2026-01-01`) | PASS — UI blocks before request, shows “The start date must be on or before the end date.”, no API call made |
| `/analytics/salaries` | PASS — salary groups render with currency/unit/type/employment kept separate; exploratory groups marked; no technical scope block |
| `/analytics/completeness` | PASS — `22123` vacancies; Just Join It `18768 eligible`, The Protocol It `3355 eligible`, per-field usable/unusable/eligible counts shown |
| Production-only route `/dev/ui-states` | PASS — not registered in production router (falls through to not-found page) |

Notes:

- Offer descriptions are empty because the persisted backend schema has no
  description column/field data; the details page shows the designed empty state
  and the link to the original posting. This is a backend data limitation, not
  a deployment regression.
- Environment/Docker engine: Docker Desktop `29.9.3`.

## Acceptance screenshots (FE-020)

Captured from the production nginx container with real backend data:

- [Offers list](evidence/m5/offers-list.png)
- [Offer details](evidence/m5/offer-details.png)
- [Technology popularity](evidence/m5/analytics-technologies.png)
- [Technology trend (Java)](evidence/m5/analytics-trends.png)
- [Salary distribution and trend](evidence/m5/analytics-salaries.png)
- [Data completeness](evidence/m5/analytics-completeness.png)

The stack is ready to be published on an assigned public hostname with the same
image and `BACKEND_UPSTREAM` pointing at the deployed backend.
