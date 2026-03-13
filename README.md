# Creative Brief Agent — Oswald Marketing

No build step. No Vite. Just Node + Express + one HTML file.

---

## Run Locally

```bash
npm install
ANTHROPIC_API_KEY=sk-ant-your-key node server.js
```

Then open http://localhost:3000

---

## Deploy to Vercel

### 1. Rename gitignore
```bash
mv gitignore.txt .gitignore
```

### 2. Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_ORG/creative-brief-agent.git
git push -u origin main
```

### 3. Import to Vercel
- Go to vercel.com → Add New Project → import the repo
- Vercel will detect the `vercel.json` config automatically

### 4. Add Environment Variable
In Vercel project settings → Environment Variables:
```
ANTHROPIC_API_KEY = sk-ant-your-key-here
```

### 5. Deploy — done.

---

## Files

```
creative-brief-agent/
├── index.html    ← entire frontend (vanilla JS, no framework)
├── server.js     ← Express server + API proxy
├── package.json  ← only one dependency: express
├── vercel.json   ← deployment config
└── .gitignore
```
