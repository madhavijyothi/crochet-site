# Crochet Your Way

A static storefront for handmade crochet products, built for Netlify.

## What is included

- Marketplace-style product catalog
- Search, category filters, and sorting
- Cart drawer with quantity controls
- Order request form using Netlify Forms
- WhatsApp/email order handoff
- Decap CMS admin at `/admin/`
- Product photos managed through `assets/uploads`
- Editable catalog in `products.json`

## Edit Products

After deploying to Netlify, enable Netlify Identity and Git Gateway, then visit:

```text
https://crochetyourway.netlify.app/admin/
```

You can add product names, prices, stock, categories, photos, badges, and Amazon or Flipkart links from the admin.

## Local Preview

Run a simple static server from this folder:

```bash
ruby -run -e httpd . -p 8888 -b 127.0.0.1
```

Then open:

```text
http://127.0.0.1:8888
```

## Location Monitor

The live location alert app is available at:

```text
http://127.0.0.1:8888/location-monitor.html
```

## Setup Notes

Replace `REPLACE_WITH_YOUR_WHATSAPP_NUMBER` in `index.html` with your WhatsApp number, including country code.
