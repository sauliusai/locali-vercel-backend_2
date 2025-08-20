
# Locali — Vercel Backend (Beginner Friendly)

This is a tiny **Next.js** backend you will deploy on **Vercel**. It exposes three endpoints your Lovable app can call:

- `POST /api/translate-text` — Fetch a web page, extract headings + paragraphs, translate with OpenAI.
- `POST /api/translate-image` — Accept an image (JSON base64 OR multipart upload), OCR+translate text (returns same image + text pairs).
- `POST /api/translate-email` — Same as translate-image, but `kind="email"`.

## 0) Prerequisites
- A free **GitHub** account
- A free **Vercel** account
- An **OpenAI API key**

## 1) Run Locally (optional)
1. Install Node 18+
2. `npm install`
3. Create `.env.local` with: `OPENAI_API_KEY=sk-...`
4. `npm run dev` → http://localhost:3000

## 2) Deploy to Vercel (step-by-step for beginners)
1. Create a new GitHub repo (e.g., `locali-vercel-backend`).
2. Upload this folder's **contents** (everything inside) into that repo **root**.
3. Go to **vercel.com → New Project → Import Git Repository** and choose your repo.
4. Click **Deploy** (defaults are fine).
5. After deploy, open **Project → Settings → Environment Variables** → add:
   - `OPENAI_API_KEY = your OpenAI key`
6. Click **Redeploy** or trigger a new deployment.
7. Copy your project URL, e.g., `https://locali-vercel-backend.vercel.app`.

## 3) Connect Lovable
In your Lovable app's Settings (the ones we added in the prompt), set:
- `API_BASE = https://<your-vercel-project>.vercel.app`
- `ROUTE_TEXT = /api/translate-text`
- `ROUTE_IMAGE = /api/translate-image`
- `ROUTE_EMAIL = /api/translate-email`

## 4) Test
- Website tab: enter a URL + target language → **Analyze & Translate** → you should see summary + segments.
- Ads/Email tabs: upload a PNG/JPG/WebP + target language → **Translate** → you’ll see the original image and a list of translated texts.

> Note: This MVP returns the **same image** back. To render translated text onto the image, we need an extra step (OCR boxes + redraw). We can add that later.
