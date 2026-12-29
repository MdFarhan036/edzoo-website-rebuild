# Edzoo website rebuild

Independent React + Vite implementation of the Edzoo product website.

## Stack
- React
- React Router
- Vite
- Custom CSS and inline SVG icons (no icon or component UI library)

## Run locally
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## Included routes
- /
- /products and all five product detail pages
- /solutions
- /company
- /book-a-demo
- /privacy-policy

## Before production launch
The demo form currently performs client-side validation only and does not transmit submissions. Connect it to an approved API/CRM endpoint. Review and replace the starter privacy notice with approved legal and data-protection wording.
