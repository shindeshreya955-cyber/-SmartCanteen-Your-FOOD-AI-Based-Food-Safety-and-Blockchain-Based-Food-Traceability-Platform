# SmartCanteen

**AI-Powered College Canteen Food Traceability and Fraud Risk Detection Using Permissioned Blockchain with Hands-Free Accessibility**

Safer. Smarter. More Accessible.

## Project map

- `src/`: React, TypeScript, Vite public site and role-aware workspace.
- `backend/`: Express API, Supabase access, bearer-token authorization, and Fabric Gateway.
- `supabase/migrations/`: operational schema, auth profile trigger, and row-level security.
- `ai/`: FastAPI risk indicator and demand-trend baseline.
- `fabric/chaincode/`: Go chaincode; see `fabric/README.md` for deployment with the upstream Fabric test network.

## Local development

Install Node.js 22 or newer. Copy `.env.example` to `.env` and fill only the values for services you have configured.

```powershell
npm install
npm install --prefix backend
python -m pip install -r ai/requirements.txt
npm run dev
npm run dev:api
npm run dev:ai
```

The Vite site is at `http://localhost:5173`, the API at `http://localhost:4000`, and the AI service at `http://127.0.0.1:8000`. Vite proxies `/api` to the backend in development. Start each `dev:*` command in its own terminal. `npm run build` builds the frontend; `npm run build:api` compiles the backend; `npm run test:ai` runs risk-service unit tests.

## Supabase setup

Create a Supabase project, then apply every file in `supabase/migrations/` in filename order, using the Supabase CLI (`supabase db push`) or SQL editor. The later migrations add self-service profile fields and requested-role handling; skipping them can leave role requests in the wrong approval state. Configure `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` only in the backend environment. Configure `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` for the browser; the anon key is public and RLS is mandatory. Enable email authentication and, in Authentication > URL Configuration > Redirect URLs, allow `http://localhost:5173/reset-password` plus the matching `/reset-password` URL for each deployed site. Password reset emails return to that route so users can choose a new password. Student, Manager, Staff, and Supplier accounts have immediate access; only Admin requests require administrator approval. Each role gets its own role-aware dashboard and navigation.

## Fabric setup

Install Docker Desktop, Go 1.23+, and the matching Hyperledger Fabric binaries. Follow the network and chaincode instructions in `fabric/README.md`. Keep enrollment certificates, TLS certificates, and private keys server-side and out of source control. `FABRIC_ENABLED` must stay `false` until the real channel and Gateway identity are ready. Batch creation intentionally fails closed without a committed Fabric transaction.

## Truthful demo states

The dashboard's initial metrics and chart are explicitly marked **Sample preview**. Operational modules call the API and show a connection/error state rather than substituting sample records. Public batch lookup returns only a restricted field projection. “Blockchain Verified” requires a live Fabric evaluation whose returned batch ID and creation transaction reference match the Supabase record. The AI service emits an explainable indicator, not a fraud finding.

Camera preview and voice navigation use browser APIs where available. Camera-based face/head tracking, smile rewards, QR camera scanning/generation, Android client, complete operational CRUD screens, PDF/Excel exports, and live Supabase/Fabric deployment still require implementation or external configuration; they are not represented as complete by this starter integration.
