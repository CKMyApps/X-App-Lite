# X-App-Lite v1.3 Clean

A lightweight bilingual (EN/EL) companion for X. No API keys, backend, or independent X timeline. Compose text and use the official X website to publish; search and favorite public profiles, store up to 30 drafts locally. The app never requests an X password.

## Deploy
Upload the **files inside this folder** to the root of `CKMyApps/X-App-Lite` (branch `main`); keep your existing `LICENSE` and `terms.html`. GitHub Pages: Settings → Pages → Deploy from a branch → main → /(root). No custom domain needed.

The app supports browser installation and stores a copy of the public application shell for offline access after the first successful online load. It requests fresh versions whenever the network is available. Opening X to publish, search or view profiles still requires Internet access. Drafts remain in the browser’s local storage. PWA installation depends on browser support.

Independent project; not affiliated with X Corp.
