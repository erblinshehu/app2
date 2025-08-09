
# Vercel Quick ML (Next.js + Python Serverless)

This version is structured correctly for Vercel:

- Next.js pages live in `/pages`
- Python serverless functions live in `/api` (NOT `pages/api`)
- Frontend calls `/api/train` and `/api/predict`

## Local Dev
```bash
npm i
npm run dev
```

## Deploy
1. Push the contents of this folder *as the repository root*.
   - If your repo has a subfolder, set Vercel Project Settings → Root Directory to that subfolder.
2. Import into Vercel and deploy.
3. Vercel will detect Next.js and the Python functions from `/api` and install `requirements.txt`.

## Notes
- This starter does not persist models. For SaaS, add storage (Vercel Blob, Postgres, or S3) and auth.
