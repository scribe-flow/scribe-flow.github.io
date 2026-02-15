# Sentinel's Journal

## 2024-05-22 - [CSP for Static Sites]
**Vulnerability:** Missing Content Security Policy (CSP) and Referrer-Policy on a static GitHub Pages site.
**Learning:** Static sites often rely heavily on CDNs (Tailwind, KaTeX, Google Fonts), requiring careful CSP construction. 'unsafe-inline' is often necessary for CDN-based Tailwind and import maps without a build step.
**Prevention:** Implement strict CSP meta tags early. Use 'strict-origin-when-cross-origin' for referrer policy.
