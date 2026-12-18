flowchart TB
  Browser[Client Browser]
  FE[Frontend: Vercel / Cloudflare / Firebase]
  BE[Backend API: Render Free + /health]
  DB[(PostgreSQL: Neon / Supabase)]
  Media[External Media / Season CSV]

  Browser -->|HTTPS / Static| FE
  Browser -->|HTTPS / REST + JWT| BE
  FE -.->|CORS allowed origin| BE
  BE -->|TLS / SQLAlchemy| DB
  BE -->|HTTPS / Cached| Media
