# Solar & Energy ROI Dashboard

Static web dashboard hosted on GitHub Pages with **Supabase Auth (Email + Password)**.

- **Live URL**: https://ekkarat-c.github.io/solar-energy-roi-dashboard/
- **Security**: Only the non-secret Supabase Publishable Key (`sb_publishable_...`) is included in the frontend. All database tables are locked down with Row Level Security (RLS) to the `authenticated` role only.
- Sign in with your Supabase Auth email & password — no manual API key entry required.
