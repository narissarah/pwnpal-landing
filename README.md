# PwnPal Landing Page

AI-Powered Penetration Testing, Delivered via Chat.

**Live:** [pwnpal.onalyst.com](https://pwnpal.onalyst.com)

## About

PwnPal is an AI-powered penetration testing service delivered through chat platforms (Telegram, Discord, WhatsApp, Signal, Slack). This repository contains the landing page.

## Features

- Single-file deployment (`index.html`) — no build tools required
- Dark theme with cybersecurity aesthetic
- Animated terminal demo with typewriter effect
- GSAP ScrollTrigger for scroll-based reveal animations
- Glassmorphism cards with gradient borders
- Mobile-first responsive design
- Accessible: semantic HTML, ARIA labels, `prefers-reduced-motion` support
- Open Graph meta tags for social sharing
- SVG icons — no heavy image assets

## Deploy

### GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings > Pages**
3. Set source to `main` branch, root directory
4. Your site will be live at `https://<username>.github.io/<repo>/`

### Custom Domain

Add a `CNAME` file with your domain:

```
pwnpal.onalyst.com
```

### Any Static Host

Just serve `index.html`. Works with Netlify, Vercel, Cloudflare Pages, or any web server.

## Tech Stack

- HTML5, CSS3 (custom properties, glassmorphism, gradient borders)
- [GSAP](https://greensock.com/gsap/) + ScrollTrigger (via CDN)
- [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (Google Fonts)
- Intersection Observer API for demo chat animation
- M3 Material Design motion easing curves

## License

Copyright 2026 PwnPal by Aurora Vitalis. All rights reserved.
