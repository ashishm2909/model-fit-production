# ModelFit

A static web app for exploring AI models, comparing benchmark evidence, estimating token costs, and getting a model shortlist for a project requirement.



https://github.com/user-attachments/assets/e6f8d219-0339-4f43-bc86-48da18af86ed



## Live Production Link 
https://modelfit.devtocraft.workers.dev/

## Run locally

You need Python 3 (or any static web server). From this folder:

```sh
python3 -m http.server 8000
```

Open <http://127.0.0.1:8000/>. Use a web server rather than opening `index.html` as a `file://` URL: browsers restrict live requests from local files.

## Deploy

### GitHub Pages

1. Create a GitHub repository and upload the files in this folder to its root.
2. In **Settings → Pages**, choose **Deploy from a branch**, select your branch and `/ (root)`.
3. Open the published Pages URL and check model feeds, currency conversion, and browser console.

GitHub Pages does not apply the `_headers` file. The app also has a Content Security Policy meta tag, but host-level security headers are preferable where supported. GitHub Pages does not provide configurable response headers for static sites; use a host such as Cloudflare Pages if you need the `_headers` rules applied.

### Cloudflare Pages or Netlify

Upload this folder as the site root (or connect the GitHub repository with this folder as the project root). This is a static site: no build command and no dependencies are required. Both hosts support `_headers`-style response header configuration.

## Live data and limitations

The app fetches public model/provider, benchmark, and currency data from the sources configured in `model-fit.js` and the Content Security Policy. Data is fetched by each visitor's browser; refresh the page to retry a failed feed. Some providers may rate-limit or change public endpoints. The app may show cached or unavailable data when a source is down; check the source and its fetched timestamp before making a production purchasing decision.

Prices and token volumes are estimates. They exclude your hosting, taxes, retries, tools, embeddings, vector database, and other infrastructure unless shown. Latency and benchmark results depend on the provider, region, workload, and measurement method; they are not an uptime or quality guarantee.

No API secret is required for the public catalog experience. Do not put private API keys in `model-fit.js`, HTML, or any browser-delivered file. If you add authenticated inference, put credentials behind a server-side API and apply authentication, quotas, abuse protection, and monitoring there.

## Files

- `index.html` — default site entry point.
- `model-fit.html` — named app page; same content as `index.html`.
- `model-fit.js` — app logic and public data integrations.
- `_headers` — security and cache headers for compatible static hosts.
- `SECURITY.md` — deployment and data-handling notes.

If you change `model-fit.js`, update the version query (`?v=...`) on its `<script>` tag in both HTML files to help browsers fetch the latest copy.

## Before a public launch

- Choose and add a license if you want to grant reuse rights; this package intentionally does not assume one.
- Set up your own uptime/error monitoring and verify source terms, quotas, and attribution requirements.
- Test on your target host and mobile devices, and review the data sources' current availability and terms.
