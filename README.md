# KnowTodayFinancial

Responsive HTML, CSS and JavaScript market-dashboard starter.

## Run locally
1. Open this repository in VS Code.
2. Install the Live Server extension.
3. Right-click `index.html` and choose **Open with Live Server**.

## Included
- Responsive desktop and mobile dashboard
- Dark / light theme toggle (saved in browser localStorage)
- Market-category navigation
- 1D / 7D / 1M chart range selector
- Demo cards for metals, stocks, forex and vegetables

## Important data notice
All displayed prices and chart points are illustrative demo values, not current or verified market quotes. Do not use them for trading or financial decisions.

## Next phases
1. Create Supabase project and database tables for instruments, current quotes, historical prices and data providers.
2. Connect trusted providers through Supabase Edge Functions.
3. Keep API credentials in server-side secrets only.
4. Deploy the static frontend using Netlify.

Different markets need different providers and permissions. Indian exchange real-time stock data may require licensed access. Vegetable rates should use official mandi/Agmarknet data where available. Show each quote's source, unit, market/location, timestamp and live/delayed status.