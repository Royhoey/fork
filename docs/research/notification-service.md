# Which hosted notification services could Cadence use?

Research for [issue #2](https://github.com/Royhoey/fork/issues/2). Sources are vendor docs, vendor pricing pages and the npm registry, read on 2026-12-05. Pages were read through a fetch tool that summarises them, so re-check any figure on the linked page before relying on it. Nothing was tried hands-on. The vendor choice belongs to [issue #4](https://github.com/Royhoey/fork/issues/4).

Cadence's needs: in-app only, a free tier, secure per-user auth, local dev and tests without an API key, React 19 + React Router 8 (SSR) + Tailwind, one server process.

## Shortlist and recommendation

1. **Knock (recommended).** Free tier covers the in-app feed and preferences, feed items are kept indefinitely, there are hooks for a custom Tailwind UI, and user tokens are signed locally with an expiry. The main risk is the price step from $0 to $250/month.
2. **Novu.** Cheapest first paid step ($30/month), the easiest prebuilt component to style with Tailwind, and self-hostable as an exit. Free tier is tight: 5 workflows and (per the docs) 30-day inbox retention.
3. **Courier.** No monthly fee after the free tier (per send), 1-year inbox retention. Prebuilt UI is themed by object, and each user token needs a call to Courier.

Not shortlisted: **MagicBell** (1,000 deliveries/month free, then $249) and **SuprSend** (preferences only from $250/month).

Pick Novu over Knock if the likely spend just past the free tier matters more than inbox history and workflow headroom.

## Pricing

| Service | Free tier | Next step | Free-tier catches |
|---|---|---|---|
| [Knock](https://knock.app/pricing) | 10,000 messages/month, not hard-capped | $250/month + usage: 50,000 messages, then $0.005 each | Knock branding; 30-day logs |
| [Novu](https://novu.co/pricing) | 10,000 workflow runs/month | Pro from $30/month: 30,000 runs, then $1.20 per 1,000. Team from $250 | [5 workflows, 30-day inbox retention](https://docs.novu.co/platform/developer/limits); 24-hour activity log; Novu branding; 3 members; 2 environments |
| [Courier](https://www.courier.com/pricing) | 10,000 sends/month | $0.005 per send, and on that plan the first 10,000 are billed too | One send = one template to one recipient; test environments count |
| [SuprSend](https://www.suprsend.com/pricing) | 10,000 notifications/month | Essentials $100/month (50,000, then $2 per 1,000); Business $250 | No preferences below Business; SuprSend branding; 30-day logs |
| [MagicBell](https://www.magicbell.com/pricing) | 1,000 deliveries/month, 1 project | $249/month: 50,000, then $0.0025 | Small allowance; each channel counts |

Novu's pricing page says "24 hours" for free-tier activity feed retention and its limits page lists inbox retention (30 days) and activity retention (1 day) separately. The 30-day figure should be confirmed in a real account.

## Fit

| | Knock | Novu | Courier | SuprSend | MagicBell |
|---|---|---|---|---|---|
| Prebuilt React inbox | [Yes](https://docs.knock.app/in-app-ui/react/overview) | [Yes](https://docs.novu.co/platform/inbox/setup-inbox) | [Yes](https://www.courier.com/docs/sdk-libraries/courier-react-web) | [Yes](https://docs.suprsend.com/docs/react-in-app-feed) | [Yes](https://www.magicbell.com/docs/libraries/react-headless) |
| Headless | [Hooks](https://docs.knock.app/in-app-ui/react/headless/feed) | [Hooks](https://docs.novu.co/platform/inbox/headless-mode) | [`useCourier()`](https://www.courier.com/docs/sdk-libraries/courier-react-web) | [Hooks](https://docs.suprsend.com/docs/react-sdk-headless-feed) | [JS client](https://www.magicbell.com/docs/libraries/magicbell-js); React hooks not verified |
| Styling | [`--rnf-` CSS variables, `rnf-` classes](https://docs.knock.app/in-app-ui/feeds/styling) | [`appearance` prop accepts Tailwind classes](https://docs.novu.co/.mintlify/skills/inbox-integration/references/branding-and-styling.md) | [Theme objects](https://www.courier.com/docs/in-app/customize-preferences) | [`theme` prop, slots](https://docs.suprsend.com/docs/react-in-app-feed) | [`magicbell--` classes, CSS variables](https://www.magicbell.com/docs/libraries/react-headless) |
| React peer range (npm) | 17-19 (`@knocklabs/react` 0.15.1) | 18-19 (`@novu/react` 3.21.1) | >=18 (`@trycourier/courier-react` 9.3.7) | >=16.8 (`@suprsend/react` 1.6.0) | >=16.8 (`@magicbell/react` 1.14.0) |
| User auth | [RS256 JWT signed by your server](https://docs.knock.app/in-app-ui/security-and-authentication); "enhanced security mode" is **off by default** | [HMAC-SHA256 of subscriber ID](https://docs.novu.co/platform/inbox/prepare-for-production), opt-in toggle; no expiry documented | [Scoped JWT issued by Courier's API](https://www.courier.com/docs/in-app/authenticate-users); set `expires_in` or it never expires | [ES256 JWT](https://docs.suprsend.com/docs/client-authentication); enhanced security toggle | [HS256 JWT](https://www.magicbell.com/docs/api/authentication/user) |
| Server trigger | [`@knocklabs/node`](https://github.com/knocklabs/knock-node), [idempotency key](https://docs.knock.app/send-notifications/triggering-workflows/api) | [`@novu/api`](https://docs.novu.co/platform/workflow/trigger-workflow) | [Send API / Node SDK](https://www.courier.com/docs/in-app/send-to-the-inbox) | [Workflow trigger API](https://docs.suprsend.com/reference/trigger-workflow-api) | [`POST /broadcasts`](https://www.magicbell.com/docs/api/reference) |
| Realtime | [WebSocket](https://docs.knock.app/in-app-ui/feeds/socket-behavior) | [Built into hooks](https://docs.novu.co/platform/inbox/headless-mode) | [Live connection](https://www.courier.com/docs/in-app/how-the-inbox-behaves) | [Socket](https://docs.suprsend.com/docs/react-sdk-headless-feed) | [Persistent connection](https://www.magicbell.com/docs/channels/in_app) |
| Preferences | [All plans](https://knock.app/pricing); [`usePreferences`](https://docs.knock.app/in-app-ui/react/headless/preferences) | [`<Preferences />`](https://docs.novu.co/platform/inbox/react/components/preferences), [`usePreferences`](https://docs.novu.co/platform/sdks/react/hooks/use-preferences) | [`<CourierPreferences />` or client](https://www.courier.com/docs/in-app/customize-preferences); free-plan availability not confirmed on pricing page | [Business and up](https://www.suprsend.com/pricing) | [`UserPreferences`](https://www.magicbell.com/docs/libraries/react-headless) |
| Inbox retention | [Feed items indefinitely](https://docs.knock.app/manage-your-account/data-retention) | [30 days free, 90 paid](https://docs.novu.co/platform/developer/limits) | [1 year](https://www.courier.com/docs/in-app/how-the-inbox-behaves) | Not verified | Not verified |

## Local dev and tests without an API key

I found no documented offline emulator for any of these services.

- Novu has the closest things: [keyless mode](https://docs.novu.co/platform/inbox/setup-inbox) renders `<Inbox />` with no props, but against Novu's cloud with temporary 24-hour data, so it does not test Cadence's own events. [Local Studio](https://docs.novu.co/framework/studio) tunnels to Novu Cloud. [Self-hosting](https://docs.novu.co/community/self-hosting-novu/overview) needs API, worker, WebSocket and dashboard services plus Redis, MongoDB and object storage: too heavy as a test dependency.
- Knock and Courier offer separate non-production environments, which still need keys.

So Cadence has to supply this itself, whichever vendor wins, in the same shape as the `.outbox/` mail fallback: one server-side `notify()` with a vendor transport when a key is set and a local transport otherwise; tests use the local one. The vendor's React provider cannot be relied on without a key, so the UI also needs a keyless path. That favours a headless approach: Cadence's own Tailwind inbox, fed by either the vendor hooks or local data. This is a design inference for [issue #7](https://github.com/Royhoey/fork/issues/7), not a vendor claim.

## Notes per service

**Knock.** Server signing with [`signUserToken`](https://github.com/knocklabs/knock-node) defaults to a 1-hour expiry, and the client has an `onUserTokenExpiring` refresh callback. Without enhanced security mode, the public key alone can act as any user, so turning it on is mandatory. The pricing page lists unlimited workflows and environments on all plans.

**Novu.** The 5-workflow cap binds if the catalog ([issue #3](https://github.com/Royhoey/fork/issues/3)) maps each notification type to its own workflow (20 on Pro). Without the HMAC toggle, anyone who guesses a subscriber ID can read that inbox. The docs show a React Router `routerPush` prop.

**Courier.** Token issuing is a network call from Cadence's server and [the SDKs do not refresh tokens](https://www.courier.com/docs/in-app/authenticate-users). [Inbox and Toast render client-side only](https://www.courier.com/docs/sdk-libraries/courier-react-web) (stated for Next.js).

**SuprSend.** The current package is `@suprsend/react`; [`@suprsend/react-inbox` is unsupported](https://docs.suprsend.com/docs/react-inbox-integration).

**Others.** NotificationAPI's pricing URL now redirects to [Pingram](https://www.pingram.io/pricing), whose pricing is built around email, SMS and voice budgets; not evaluated further. Engagespot was not evaluated: its official pricing page could not be loaded.

## Not verified

- SSR behaviour under React Router 8 for any SDK. No vendor page read documents it. Plan to mount the inbox client-side and confirm in a prototype.
- That Knock's enhanced security mode is available on the Free plan (not listed on the pricing page either way).
- Exactly what Knock counts as a "message" for in-app, and its rate limits for trigger and feed endpoints.
- Novu's real free-tier inbox retention (see above) and what happens past the free limit.
- That Courier's free plan includes inbox and preferences: the pricing page says "all SDKs" but does not name either.
- SuprSend and MagicBell inbox retention.
- EU data residency for Knock, SuprSend and MagicBell.
- Engagespot pricing and features.
