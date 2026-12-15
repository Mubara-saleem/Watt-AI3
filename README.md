# SmartWatt AI — Vercel-ready prototype

## Deploy
1. Create a GitHub repository, e.g. `smartwatt-ai-vercel`.
2. Upload the contents of this folder to the repository root (not the enclosing folder).
3. Visit https://vercel.com/new and import the GitHub repository.
4. Select **Next.js** and keep default build settings, then click **Deploy**.
5. No environment variables are required.

## Run locally
```bash
npm install
npm run dev
```
Then open http://localhost:3000.

## Important limitations
This is a demo prototype using editable sample machine data. Default tariff rates and the load curve are illustrative, not official MEPCO tariff data. The cost calculation uses a simplified time-share assumption and excludes taxes, fixed charges, demand charges, power-factor penalties and other tariff components. Savings are estimates, not guarantees. Replace sample inputs with verified factory meter readings and the applicable tariff before operational use. The scheduler is advisory only and does not control machinery; real automation requires qualified engineering review and safety interlocks.
