# YEKA Teknoloji — Website

Marketing site for **YEKA** (*Yapay Zeka Entegrasyon ve Kurgu Ağı*), an AI-powered autonomous customer-management platform for small and mid-sized businesses.

🌐 Live at **[yekateknoloji.com](https://yekateknoloji.com)**

## What YEKA does

The platform handles inbound customer contact without a human in the loop:

- **Voice AI phone assistant** — answers calls in natural speech and books appointments
- **WhatsApp & Instagram automation** — responds to inquiries and sends product information
- **Google Calendar integration** — appointments written straight to the business calendar
- **Call recording and transcription** — with CRM hand-off

> The voice engine behind the phone assistant lives in a separate repository: [voice-ai-sip-server](https://github.com/ecaliskaner/voice-ai-sip-server).

## Site structure

A single-page site with client-side routing. Sections: Solutions, Sesli AI (Voice AI), Fiyatlandırma (Pricing), and Giriş Yap (Login).

Content is in **Turkish**.

## Tech stack

| Concern | Choice |
|---|---|
| Markup | Single-file `index.html` |
| Styling | Tailwind CSS |
| Typography | Plus Jakarta Sans (Google Fonts) |
| Icons | Font Awesome 6.4 |
| Scripting | Vanilla JavaScript — routing and interactions, no framework |
| Hosting | GitHub Pages with a custom domain (`CNAME`) |

## Local development

No build step — open the file directly:

```bash
open index.html
```

Or serve it over HTTP if you want routing to behave exactly as in production:

```bash
python -m http.server 8000
```

## Deployment

Pushing to the default branch publishes via GitHub Pages. The `CNAME` file pins the custom domain to `yekateknoloji.com`.
