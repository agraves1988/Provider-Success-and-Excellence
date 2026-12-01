# Provider Success and Excellence: how to add content

Everything lives in the `SHELVES` block near the top of the `<script>` in `index.html`.

**Add a video**
1. Upload the .mp4 into `videos/` (H.264 + AAC, 1280 wide plays well everywhere).
2. Add one entry to the shelf it belongs in:
   `{ id:"unique-id", name:"Title", meta:["Short description"], file:"File_Name.mp4", dur:"4:30" }`
   Shelves: `consult` and `vunite` (Consultation Commercial), `conversations` and `trailers` (Circle of Excellence), `hub` (Provider Growth Tools, AMP Operational Hub).
3. Optional: add a thumbnail by putting a base64 image in `POSTERS` and setting `poster:"key"`. Without one, the card shows the two-circle mark.

**Add a Provider Growth Tools resource link:** add `{ title:"Name", note:"Short note", url:"https://..." }` to `HUB_LINKS`.

**Deploy:** upload this whole folder (index.html + videos/) to your host. Cloudflare Pages has a 25 MB per-file limit, so serve the two long conversations (about 40 MB and 49 MB) from Cloudflare R2 or Stream and set `VIDEO_BASE` to that URL, e.g. `const VIDEO_BASE = "https://videos.yourdomain.com/";`

**Fonts:** Bodoni Moda and Jost load from Google Fonts.
