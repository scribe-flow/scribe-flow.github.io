## 2024-03-12 - [Missing Security Headers in Static Build]
**Vulnerability:** The application lacks a Content-Security-Policy (CSP) header, which is critical for mitigating Cross-Site Scripting (XSS) and data injection attacks.
**Learning:** Because this project compiles down to static HTML/JS without server-side routes, security headers must be defined directly using `<meta http-equiv="Content-Security-Policy" ...>` tags in `index.html`.
**Prevention:** Ensure static sites always include a robust CSP meta tag, restricting script/style sources to trusted domains and defining worker-src appropriately.
