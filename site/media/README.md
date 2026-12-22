# Site media

Demo videos for the site live here. Make them with `scripts/prepare-demo-video.sh` so they stay small and start playing quickly.

- `vitaan-erp-demo.mp4` and `vitaan-erp-demo-poster.jpg`: the VITAAN ERP demo on its product page. The page shows the video only when the MP4 is here at build time.

To show a YouTube video instead, change its entry in `src/data/media.ts` to `kind: "youtube"` with the link.
