# TEKNIKAL LOG — GitHub Repository

Repository ini mengandungi aplikasi web TEKNIKAL LOG, Cloudflare Worker API dan skema Cloudflare D1.

## Struktur fail

- `index.html` — aplikasi frontend untuk Cloudflare Pages.
- `worker.js` — API untuk login, aduan, aset, PPM, inventori, cawangan dan pengguna.
- `schema.sql` — jadual dan data asas Cloudflare D1.
- `wrangler.toml` — konfigurasi deploy Worker.

## 1. Sediakan D1

1. Buka Cloudflare Dashboard → Workers & Pages → D1 SQL Database.
2. Pilih database `teknikal-log-db`.
3. Buka tab **Console** dan jalankan kandungan `schema.sql`.
4. Salin Database ID dari halaman database.

## 2. Konfigurasi Worker

1. Dalam `wrangler.toml`, gantikan `MASUKKAN_DATABASE_ID_ANDA` dengan Database ID sebenar.
2. Deploy Worker menggunakan Wrangler dari folder repository:

   ```bash
   npx wrangler deploy
   ```

3. URL Worker akan kelihatan seperti `https://teknikal-log-api.<subdomain-anda>.workers.dev`.
4. Tetapkan secret `INITIAL_ADMIN_HASH` jika perlu? Tidak perlu untuk pemasangan ini kerana akaun admin awal telah dimasukkan melalui `schema.sql`.

> Pastikan nama database dalam `wrangler.toml` sepadan dengan database D1 anda.

## 3. Sambungkan frontend kepada Worker

1. Buka `index.html`.
2. Cari `const API_BASE_URL =`.
3. Gantikan URL contoh dengan URL Worker sebenar, contohnya:

   ```js
   const API_BASE_URL = "https://teknikal-log-api.SUBDOMAIN-ANDA.workers.dev";
   ```

4. Commit perubahan ke GitHub.

## 4. Deploy GitHub ke Cloudflare Pages

1. Push semua fail repository ini ke GitHub.
2. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git.
3. Pilih repository ini.
4. Framework preset: **None**.
5. Build command: kosongkan.
6. Build output directory: `/` atau `.`.
7. Deploy.

## Login pertama

- ID Pengguna: `admin`
- Kata Laluan: `admin123`

**Tukar kata laluan awal dengan segera.** Aplikasi ini menggunakan hash PBKDF2 untuk kata laluan yang dicipta melalui borang pengguna. Untuk penggunaan produksi, tambah kawalan akses yang lebih ketat, had kadar login, dan polisi CORS khusus domain Pages anda.

## Nota penting

- Jangan upload `wrangler.toml` dengan Database ID palsu; masukkan ID sebenar dahulu.
- Frontend akan kekal dalam mod pratonton selagi `API_BASE_URL` masih mengandungi `NAMA-SUBDOMAIN-ANDA`.
- Worker mengeluarkan token sesi semasa login dan frontend menghantar token itu untuk panggilan API seterusnya.
