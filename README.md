# Microsoft Ignite 2027 NYC Community Summit

A static conference website for November 15, 2027, based on the [2026 site](https://github.com/IgniteNYC/2026).

## Local preview

No build or dependencies are required. Run the following from the repository root:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000/> in your browser.

## Deployment

In **Settings → Pages → Build and deployment**, select **GitHub Actions** as the source. The included workflow deploys the static site when changes are pushed to `main` and can also be run manually. The site is served at <https://ignitenyc.github.io/2027/>.