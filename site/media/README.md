# Site media

Demo videos for the site live here. Make them with `scripts/prepare-demo-video.sh <video> <name>` so they stay small and start playing quickly.

- `vitaan-erp-demo-en.mp4` / `vitaan-erp-demo-ta-v2.mp4` with their `-poster.jpg`: the VITAAN ERP demo in English and Tamil, shown on its product page with a language switch. A version shows only when its MP4 is here at build time.

Versions are listed in `src/data/media.ts`. To show a YouTube video instead, change the entry there to `kind: "youtube"` with the link.

When a video's content changes, give the new file a new name (for example `-v2`) so browsers and the CDN don't keep serving the old one.
