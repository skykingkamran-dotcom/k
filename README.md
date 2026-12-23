# HONOUR GPT — starter project

A Next.js web app with an Electron desktop shell, Supabase Auth + conversation persistence, OpenAI chat, and OpenAI image generation.

## What is implemented
- Email/password sign-up and sign-in with Supabase Auth.
- Per-user conversation storage with Row Level Security.
- OpenAI Responses API chat endpoint. The API key stays server-side.
- OpenAI image generation endpoint.
- Code-assistant entry point (AI code generation via chat).
- Electron desktop wrapper that loads the deployed web app (or localhost during development).
- Initial MCP/Plugins screen and integration placeholder.

## Not yet implemented
- A real MCP client/connector registry and OAuth consent flow.
- Sandboxed code execution, previewing arbitrary apps, or game runtime.
- Uploads, admin controls, billing, rate limiting, and production observability.
- Desktop auto-updates and signed installers.

Do not treat the placeholders as working integrations. Code execution must run in an isolated sandbox service, not inside the Next.js server process.

## Requirements
- Node.js 20.9+
- A Supabase project
- An OpenAI API key with access to the selected chat and image models

## Setup
1. Copy `.env.example` to `.env.local`.
2. Add the Supabase Project URL and Publishable key from Supabase Dashboard → Project Settings → API.
3. Add your OpenAI API key as `OPENAI_API_KEY`. Never add it to a `NEXT_PUBLIC_` variable or commit `.env.local`.
4. In Supabase Dashboard → SQL Editor, run `supabase/schema.sql`.
5. In Supabase Auth settings, configure your allowed redirect URLs for local and deployed web origins.
6. Install and run:

   ```bash
   npm install
   npm run dev
   ```

7. Open http://localhost:3000.

## Desktop
For local development, start the web app (`npm run dev`) and in another terminal run:

```bash
npm run desktop
```

For a packaged desktop app, deploy the web app first, set `HONOUR_WEB_URL` to its HTTPS URL, then run:

```bash
npm run desktop:pack
```

The Electron shell loads the hosted app; it does not bundle a private API key.

## Model configuration
Set `OPENAI_MODEL` to a model ID available to your OpenAI project. Set `OPENAI_IMAGE_MODEL` to an image model available to your project. Model IDs and API access depend on your account; the app does not assume a GPT-6.3/Astra API exists.

## Security notes
- The Supabase publishable key is designed for client use; RLS protects each user's rows.
- Never expose a Supabase service-role/secret key in the browser.
- OpenAI API calls are server-side only.
- Add request rate limits, usage quotas, logging redaction, and abuse protection before public launch.
