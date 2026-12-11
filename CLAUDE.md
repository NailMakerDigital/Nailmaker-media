# nailmaker-media: rules for Claude and Grace

Purpose: give each NailMaker social video and post image a public URL so Buffer can attach it.
Public URL patterns (Cloudflare Workers static assets, deploys on push to main):
- https://media.nailmakerdigital.co.uk/tiktok/<file>.mp4 for TikTok videos
- https://media.nailmakerdigital.co.uk/social/<file>.png for Facebook and LinkedIn post images (David's decision, 11 Dec 2026)

- Only add finished, approved-content social videos (MP4, H.264, 1080x1920, 3 to 60 seconds, under 20 MB) and post images (PNG or JPG, 1080x1350, under 5 MB).
- Name files `tiktok/YYYY-MM-DD-<short-slug>.mp4` and `social/YYYY-MM-DD-<short-slug>.png` for new posts (launch files keep their tt-post-N names).
- Never commit anything private: no client data, no children's names or faces, no keys, no JLR content.
- Never delete or overwrite a video or image a scheduled Buffer post points to.
- After pushing, check the URL returns 200 before using it in Buffer.
- TikTok posts in Buffer use schedulingType "notification": David adds the sound in TikTok himself.
