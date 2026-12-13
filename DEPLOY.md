# EcoScan: setup and deployment

## How it works
- **Frontend** (`frontend/`): static HTML/CSS/JS. OCR runs in the visitor's browser with Tesseract.js, so the server needs no OCR install.
- **Backend** (`backend/`): Flask API. Matches ingredient text against a SQLite database (seeded from `data/ingredients.json`) and computes the score.
- Unknown ingredients are shown as unknown and excluded from scoring. Alternatives are generic product types labelled as demo.

## Run locally
```
cd backend && pip install -r requirements.txt && python app.py      # http://localhost:5000
cd frontend && python -m http.server 8000                           # http://localhost:8000
```

## Deploy (about 15 minutes, free tiers)
1. **GitHub**: create a repository and push this whole folder.
2. **Backend on Render**: render.com > New > Blueprint (or Web Service) > select the repo.
   - Blueprint uses `render.yaml`. For a manual service: Root Directory `backend`, Build `pip install -r requirements.txt`, Start `gunicorn app:app --bind 0.0.0.0:$PORT`.
   - Copy the URL, e.g. `https://ecoscan-api.onrender.com`. Check `/api/health` returns `{"status":"ok"}`.
3. **Point the frontend at it**: edit `frontend/config.js`, set `window.ECOSCAN_API` to the Render URL, commit and push.
4. **Frontend on Vercel**: vercel.com > Add New Project > import the repo > set **Root Directory** to `frontend`, framework **Other** > Deploy. You get `https://your-project.vercel.app`.
5. **Lock down CORS**: in Render > Environment, set `ALLOWED_ORIGIN` to your Vercel URL (comma-separate multiple origins) and redeploy.
6. **Optional AI summary**: add `ANTHROPIC_API_KEY` in Render > Environment. Without it the summary box is simply hidden.
7. **QR code**: the site's footer QR code encodes whatever URL it is loaded from, so on Vercel it points to your live address automatically. For a printable file: `pip install qrcode[pil]` then `python make_qr.py https://your-project.vercel.app`.

## Things to know
- Render's free tier sleeps after ~15 minutes idle; the first request can take about a minute. For true 24/7 responsiveness use a paid instance, or ping `/api/health` with a free uptime monitor.
- The free-tier SQLite file is rebuilt on each start (scan counts reset). Use Render Postgres if you need persistence.
- Vercel gives a permanent `*.vercel.app` URL; add a custom domain under Project > Domains if wanted.
- The ingredient dataset is a small starter set. Verify and extend it against primary sources (ECHA, EU Ecolabel, CIR) before presenting values as verified.
