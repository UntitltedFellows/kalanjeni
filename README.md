# Kalanjeni

A photo-led lookbook and editable catalogue for Kalanjeni in Lagos.

**Live site:** https://kalanjeni.opaldeck64.chatgpt.site  
**Owner dashboard:** https://kalanjeni.opaldeck64.chatgpt.site/admin

The lookbook uses the photos and videos supplied for Kalanjeni. Visitors can filter the gallery, view media in full, and enquire on WhatsApp. The dashboard lets an authorized owner add, update, hide and delete catalogue items and photos, with a photo storage usage summary. Prices are optional and no payment is taken on the site.

## Development

This is a Vinext/React app built for ChatGPT Sites with Cloudflare D1 for catalogue records and R2 for uploaded photos.

```bash
npm ci
npm run db:generate
npm run dev
```

The tracked `.openai/hosting.json` identifies the Site and bindings. Do not commit local environment files or credentials. The published Site is managed through its Sites source repository; this public GitHub repository is a source mirror and does not auto-deploy.

## Content

The lookbook lives in `app/storefront.tsx`, with media under `public/media/`. The editable catalogue is backed by D1 and is managed through `/admin`. New catalogue entries are visible immediately after saving. Use the dashboard for confirmed descriptions, prices and availability.
