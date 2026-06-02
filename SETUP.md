# PersonaRAG — Project Structure

```
persona-rag/
├── index.html        ← Full app (parsers + vector KB + chat UI)
├── README.md         ← Architecture write-up (required by assignment)
└── SETUP.md          ← This file
```

## How to run

### Option 1 — Open directly in browser
Just double-click `index.html`. No server needed.

### Option 2 — Local server (recommended)
```bash
# Python
python -m http.server 8000

# Node
npx serve .
```
Then open http://localhost:8000

## Add your Anthropic API key
Open `index.html` and replace line:
```js
const ANTHROPIC_API_KEY = 'YOUR_ANTHROPIC_API_KEY_HERE';
```
Get a key at: https://console.anthropic.com

## How to use
1. Click **Load Demo Profile** on the Ingest tab
2. Click **Embed + Index All Sources**
3. Go to **Chat** tab
4. Ask: "What does this person think about remote work?"

## Upload your own data
- **LinkedIn**: Export from linkedin.com/settings → Data Privacy → Get a copy of your data
- **Twitter/X**: Export from x.com/settings → Your Account → Download an archive
- **Instagram**: Export from instagram.com/accounts/privacy_and_security → Download Data
