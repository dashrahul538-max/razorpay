# Refund demo

Simple local demo for `refund.html` and `refund-history.html`.

How to run:

- Open the files directly in a browser (double-click `refund.html`) or run a minimal local server:

```bash
cd /Users/apple/Documents/razorpay
python3 -m http.server 8000
# then open http://localhost:8000/refund.html
```

Notes:
- This is a client-side demo that uses `localStorage` to store refund records.
- Replace the pages with your own production code and Razorpay integration — do not store secrets in client code.

Deploy to Netlify:

1. Push this repository to GitHub.
2. In Netlify, create a new site from Git.
3. Select this repo and the `main` branch.
4. Netlify uses the build command and publish directory from `netlify.toml`.

Or deploy with Netlify CLI:

```bash
github install netlify-cli
netlify deploy --prod --dir=.
```
