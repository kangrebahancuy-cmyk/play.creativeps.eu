# growserver-cache-kit

Kit file untuk repo **growserver-cache** — membuat situs sepenuhnya mandiri:
web client self-hosted + paket data 341 MB **dibangun lokal** dari aset
`public/growtopia` (tanpa mengunduh dari creativeps, tanpa batas 100 MB GitHub).

## Cara pakai

1. Di komputer lokal, masuk ke folder root repo growserver-cache, lalu jalankan:

   ```cmd
   curl -fsSL -o setup.cmd https://raw.githubusercontent.com/kangrebahancuy-cmyk/play.creativeps.eu/main/growserver-cache-kit/setup.cmd
   setup.cmd
   ```

2. `setup.cmd` mengunduh semua file kit ke posisinya, membuat `.env`, lalu
   memberi tahu perintah git selanjutnya (add/commit/push).

3. Setelah push, tunggu GitHub Action **"Sync web client cache"** di repo
   growserver-cache selesai — Action inilah yang menyinkronkan aset
   `public/growtopia` byte-exact dengan paket resmi (runner GitHub yang
   mengunduh dari creativeps, bukan komputer Anda).

4. `git pull` lalu `pnpm dev` — paket `ReGrowtopia-<versi>.data` dibangun
   otomatis dari aset lokal (sha256 identik dengan paket resmi).

## Isi kit

| File | Tujuan |
| --- | --- |
| `setup.cmd` | Installer satu-perintah (Windows) |
| `files/scripts/build-data.mjs` | Bangun .data lokal dari public/growtopia |
| `files/scripts/sync-client.mjs` | Verifikasi file client + auto-build .data |
| `files/scripts/capture-client.mjs` | (runner) ambil file client dari live/mirror |
| `files/scripts/sync-assets.mjs` | (runner) sinkronkan aset byte-exact + cek sha256 |
| `files/workflow/sync-client.yml` | GitHub Action → .github/workflows/ |
| `files/package.json` | + script build:cache, izin build esbuild/sharp |
| `files/README.md` | README growserver-cache (dokumentasi lengkap) |
| `files/.env.example` | Template konfigurasi |
| `files/.gitignore` | Ignore .data 341 MB, .env, dst. |
| `files/public/_headers` | COOP/COEP untuk /play |
