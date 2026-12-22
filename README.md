# lanaruns.auto

A free, static website (GitHub Pages) for scheduling and publishing **photo slideshows** to TikTok through the official TikTok Content Posting API.

| Page | URL after publishing |
|---|---|
| Studio (app) | `https://<user>.github.io/<repo>/` |
| Terms of Service | `https://<user>.github.io/<repo>/terms.html` |
| Privacy Policy | `https://<user>.github.io/<repo>/privacy.html` |

## How it works

1. **Connect** — TikTok Login Kit (OAuth 2.0 + PKCE, state check). The token stays in your browser's local storage; there is no backend.
2. **Build** — photos are resized in the browser to 1080×1920 JPEG (TikTok's photo limits: WebP/JPEG, ≤ 1080p, ≤ 20 MB, 1–35 photos).
3. **Publish** — `POST /v2/post/publish/content/init/` with `media_type: PHOTO`:
   - `post_mode: MEDIA_UPLOAD` → draft in the TikTok inbox (scope `video.upload`)
   - `post_mode: DIRECT_POST` → published immediately (scope `video.publish`; privacy level is picked from `creator_info/query`)
4. **Track** — `POST /v2/post/publish/status/fetch/` until `PUBLISH_COMPLETE`, `SEND_TO_USER_INBOX` or `FAILED`.

## TikTok developer portal checklist

On your app page (Production tab):

- **Basic information**
  - Terms of Service URL → `https://<user>.github.io/<repo>/terms.html`
  - Privacy Policy URL → `https://<user>.github.io/<repo>/privacy.html`
  - Platforms: Web ✓, Web/Desktop URL → `https://<user>.github.io/<repo>/`
- **Products**
  - Login Kit → Web → Redirect URI → `https://<user>.github.io/<repo>/` (must end with `/`, no query or `#`)
  - Content Posting API → turn on **Direct Post** (needed for direct posts; drafts work without it)
  - URL properties → add and verify the domain or URL prefix that hosts your photos (see below)
- **Scopes**: `user.info.basic`, `video.upload`, `video.publish`
- **App review**: a demo video showing the whole flow on this website (connect → add photos → publish → post appears).

> Until the app passes the Content Posting API audit, direct posts are visible only to the account that posted them (private viewing). Drafts work meanwhile.

## Where do photos live? (PULL_FROM_URL)

TikTok's photo endpoint only accepts **photo URLs on a domain or URL prefix you have verified** — it downloads the images itself. Two options:

**A. No backend — sample media.** Leave *Verified media URL prefix* and *Media upload endpoint* empty in Setup. The app posts TikTok's sample image URL so you can test the flow end to end. The post will contain the same placeholder image for every slide.

**B. Real photos — a small upload function.** Create a GitHub repository named `<user>.github.io` (or any repo with Pages), add a `media/` folder, and create a personal access token with **Contents: read/write** for it. Then in Setup:

- Verified media URL prefix: `https://<user>.github.io/` (verify this URL prefix in the portal's URL properties; the whole host is then covered)
- Media upload endpoint: `https://api.github.com/repos/<user>/<user>.github.io/contents/media`

The app calls `PUT <endpoint>?path=media/<postId>/slide-01.jpg` with the JPEG as the request body. A 25-line Cloudflare Worker (free tier) that does the same and returns the public URL works too:

```js
// Cloudflare Worker: PUT /?path=media/abc/slide-01.jpg  (body: image/jpeg)
// Stores the file in an R2 bucket bound as MEDIA and serves it at https://<worker-host>/media/...
export default {
  async fetch(req, env) {
    const url = new URL(req.url);
    const path = url.searchParams.get("path");
    if (req.method === "PUT" && path) {
      if (!/^media\/[a-z0-9]+\/slide-\d{2}\.jpg$/.test(path)) return new Response("bad path", { status: 400 });
      await env.MEDIA.put(path, req.body, { httpMetadata: { contentType: "image/jpeg" } });
      return new Response("ok");
    }
    if (req.method === "GET" && url.pathname.startsWith("/media/")) {
      const obj = await env.MEDIA.get(url.pathname.slice(1));
      if (!obj) return new Response("not found", { status: 404 });
      return new Response(obj.body, { headers: { "Content-Type": "image/jpeg", "Cache-Control": "public, max-age=86400" } });
    }
    return new Response("method not allowed", { status: 405 });
  }
};
```

Then set *Verified media URL prefix* to `https://<worker-host>/media/` and *Media upload endpoint* to `https://<worker-host>/`.

## Limits to expect

- Photos per post: 35 · Photo size ≤ 1080p · ≤ 20 MB each
- 6 post-init requests per minute per user token
- Pending drafts: max 5 in 24 h · daily post caps apply
- Unaudited apps: direct posts are private-viewing only

## Publishing this site

Push these files to the root of a public repository, then **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`**.

Files: `index.html`, `terms.html`, `privacy.html`, `README.md`, `.nojekyll`.
