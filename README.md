# PVGO Model — Nifty 500 (Streamlit wrapper)

A thin Streamlit app that serves the PVGO dashboard. The dashboard is a
single self-contained HTML file (`pvgo_dashboard.html`) — all markup,
CSS, JavaScript and data are embedded — so this app just displays it
full-width. Every bit of interactivity (Rf/ERP sliders, trailing/forward
toggle, scatter maps, sortable tables, the single-stock click-through
pop-up) keeps working, because it all lives in that one file.

## Files

- `app.py` — the Streamlit app (embeds the HTML).
- `pvgo_dashboard.html` — the dashboard itself (replace weekly; see below).
- `requirements.txt` — just `streamlit`.

## Run it locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

It opens at http://localhost:8501.

## Deploy free on Streamlit Community Cloud

1. Create a **public GitHub repo** and commit all three files
   (`app.py`, `pvgo_dashboard.html`, `requirements.txt`) to it.
2. Go to https://share.streamlit.io, sign in with GitHub, click
   **New app**.
3. Pick your repo, branch `main`, main file `app.py`, then **Deploy**.
   You get a public URL like `https://<your-app>.streamlit.app`.

(Other hosts work too — Render, Railway, or any box that can run
`streamlit run app.py`. If you just want a static page with no Python,
you can host `pvgo_dashboard.html` by itself on Netlify / GitHub Pages /
Cloudflare Pages and skip Streamlit entirely.)

## Keeping it current

The embedded HTML is a **snapshot** of one weekly refresh. To update it,
replace `pvgo_dashboard.html` with the latest version and commit — the
Streamlit app redeploys automatically on push. The latest HTML comes from
the weekly "PVGO Model" refresh (Friday after the NSE close).

To automate, add a GitHub Action that, on a schedule, pulls the newest
`pvgo_dashboard.html` into the repo and commits it. The app needs no code
change — it always reads whatever `pvgo_dashboard.html` is in the folder.

## Notes

- `height=2400` in `app.py` is set so both views fit without an outer
  scrollbar. If you add rows or panels and content is clipped, raise it.
- The pop-up and tooltips use `position: fixed`, which anchors to the
  embedded frame — expected and fine inside Streamlit.
