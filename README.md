# Voice of Jesus Ministry

Voice of Jesus Ministry is a registered nonprofit sharing Bible study, Scripture practice, and learning resources.

**Ministry domain:** [voiceofjesusministry.net](https://voiceofjesusministry.net)

This repository is a fork of the [Voice of Jesus Ministry website](https://github.com/Voice-of-Jesus-Ministry/website). See upstream for the current source, setup instructions, and feature updates. The routes and commands below describe this fork's branch.

## Available in this branch

| Route | Function |
| --- | --- |
| `/` | Ministry introduction, games, and Bible study/recording links |
| `/arcade` | Shared guest practice dashboard |
| `/arcade/bible-quiz` | Ten questions with answer explanations and Scripture references |
| `/arcade/quick-click` | Twenty-second star-catching challenge with pointer and keyboard modes |
| `/tools` | Browser-saved study notes and text download |
| `/account` | Guest progress summary and reset |
| Blog navigation | Links directly to https://voiceofjesusnet.blogspot.com/ |
| `/privacy` | Storage, privacy, and external-link disclosure |

The best result in each game contributes up to 100 practice XP (200 total). 

## Run and verify

Requires Node 22.18 or newer. CI uses Node 22.

```sh
npm ci
npm run dev
```

Open http://localhost:3000. For production verification:

```sh
npm run check
npm start
```

`check` runs TypeScript, gameplay/progress regression tests, and the production build. The GitHub quality workflow also runs `npm audit --omit=dev --audit-level=high`. Dependabot proposes weekly package and GitHub Actions updates.

## Deployment

The ministry has a published [ChatGPT Site](https://voice-of-jesus-ministry.gulfnexus.chatgpt.site). The ministry domain and its `www` address are attached to that Site; SSL validation was pending when checked on December 17, 2026. Verify the current domain and certificate status before relying on the custom domain.

This repository is a separate GitHub fork. Its connection to any live deployment has not been verified. For this branch's deployment notes, see [deployment instructions](docs/deployment.md).

No environment variables, paid API services, auth backend, or payment provider are needed for this guest release. Before enabling real integrations, add authenticated server endpoints, encrypted token storage, revocable authorization, provider allowlists, usage controls, and server-owned scores/rewards. Never collect provider keys in browser storage.

## Audit and next steps

- [Migration decision and source findings](docs/migration-audit.md)
- [Source file and exact-duplicate inventory](docs/source-inventory.json)
- [License and source attribution](THIRD_PARTY_NOTICES.md)

Next: a canonical, corrected Star Match engine; real accounts and verified rewards; one secure cloud-storage connection; one server-backed AI provider. Payments remain deferred.

## Ministry links

- Website: https://voiceofjesusministry.net
- Recordings: https://youtube.com/@voiceofjesusnetwork
- Bible study: Thursdays at 8 pm Eastern
- Community: https://m.me/cm/AbYwya7_jv6a4Y_v/?send_source=cm%3Acopy_invite_link

Application source is GPL-3.0; see `LICENSE` and `THIRD_PARTY_NOTICES.md`. Ministry branding and separately authored content retain their existing ownership.
