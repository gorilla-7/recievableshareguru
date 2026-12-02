# Running and publishing

This is a static HTML redirect page. `index.html` redirects visitors to
`https://www.google.com#` followed by the incoming URL fragment. The imported
page's behavior is unchanged.

Use the **Start application** workflow to preview it. The workflow copies
`index.html` into `dist/` and serves that directory on port 5000 using Python's
standard-library HTTP server. No packages, secrets, or external services are
required.

Publishing uses Replit Static Deployments, not the Python preview server.
The build command copies only `index.html` into `dist/`, and `dist/` is the
public directory. This keeps project configuration and documentation off the
public site. Click **Publish** in Replit to make the site live.
