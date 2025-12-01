# ATTACHED Backend

Backend API proxy for [ATTACHED](https://attached.legal) - FL-142 Schedule of Assets & Debts Generator.

## Setup

### Environment Variables

Set the following environment variable in your deployment platform:

```
ANTHROPIC_API_KEY=your-api-key-here
```

### Deploy to Vercel

1. Import this repository in [Vercel](https://vercel.com)
2. Add `ANTHROPIC_API_KEY` to Environment Variables
3. Deploy

### Local Development

```bash
npm install
ANTHROPIC_API_KEY=your-key node server.js
```

Server runs on `http://localhost:3001`

## Endpoints

- `POST /api/extract` - Proxy to Claude API for document extraction
- `GET /health` - Health check
- `GET /` - API info

## License

Proprietary - Patent Pending
