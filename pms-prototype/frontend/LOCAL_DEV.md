# Frontend Local Development

## Recommended Versions

- Node.js 20.x
- npm 10.x

## Why

`react-scripts` 5 works more reliably on Node.js 20 than on Node.js 24.
Node.js 24 may still start, but it produces compatibility warnings during `npm start`.

## Start

```powershell
cd frontend
npm install
npm start
```

## Notes

- `.env.development` sets `BROWSER=none` so the dev server does not try to open a browser automatically.
- `.nvmrc` is included to document the recommended Node.js major version.
