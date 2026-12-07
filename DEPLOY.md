# Deploy Fily

This is a static site package. Extract all files in this folder to the **root of an HTTPS website** (keep `index.html`, `assets/`, `pdfjs/`, `manifest.webmanifest`, `_headers`, and `sw.js` together). Do not open `index.html` with `file://`: service workers and PWA installation require a secure origin. Configure the host to serve the site over HTTPS and fall back to `index.html` for navigation requests.

The included `_headers` file tells Netlify to serve `/manifest.webmanifest` as `application/manifest+json`. This matters because the live Netlify deployment was observed serving that file as `application/octet-stream`, which can prevent Chrome from recognizing the install manifest. For other hosts, set the same response `Content-Type: application/manifest+json` for `/manifest.webmanifest` in that host's configuration.

Open the HTTPS address in a supported browser. In Chrome on Android, use the browser menu and choose **Install app** or **Add to Home screen**; on desktop, use the install icon or browser menu if offered. The app's install button may also appear when the browser supports the install prompt. Availability and wording differ by browser and OS. Load the app online once so the service worker can cache the interface and processing engines; afterward, the cached app can open offline. Keep the complete folder deployed so updates and missing cache assets remain available.

Fily processes selected media locally; files are not uploaded. On-device processing still consumes RAM, CPU, and temporary storage. Large videos may exceed a phone's capacity even when the app is installed and offline. PDF processing is limited to files up to 25 MB and 30 pages, with a per-page canvas budget; split large documents first. Balanced and Smallest PDF modes rasterize pages and can remove searchable text and interactive features. Keep originals when those matter.

This package has not been tested on the user's Infinix Hot 12i. Browser installation support and performance vary by device.
