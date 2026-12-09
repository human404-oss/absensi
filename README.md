# Grand West Familia 1% MC — Portal Absensi

Website absensi + leaderboard untuk komunitas FiveM (motorcycle club).
Stack: HTML/CSS/JS statis + 1 Vercel Serverless Function + Upstash Redis. Tanpa npm install.

## Fitur
- Loader konvoi motor (MC) animasi
- Daftar/login: Nama IC + Username Discord + Password
- Absen otomatis **4 slot tiap malam: 21:00, 22:00, 23:00, 24:00 WIB** (tiap slot buka 1 jam); tiap absen = **10 poin**
- Rekap mingguan & bulanan + unduh Excel (.xlsx)
- **Kelayakan mingguan** (Layak Reward / Naik Member / Belum Memenuhi) dengan kompensasi **Izin (LOA)** dan **SP**
- Halaman **Struktur**: bagan petinggi berjenjang (tanpa Member/Prospect), klik nama untuk kartu karakter + foto (unggah dari web)
- Aturan, target, dan teks reward ada di `lib/rules.js` (nominal reward isi sendiri di sana)
- Leaderboard (poin terbanyak di atas), daftar anggota, galeri, panduan
- Role: Prospect, Member, Road Captain, Officer, Secretary, Treasurer, Vice President, President (+ Server Owner)
- Ubah role HANYA oleh Server Owner, President, Vice President

## Deploy ke Vercel
1. Upload folder ini ke GitHub (repo baru), lalu Vercel > Add New > Project > Import repo.
   (Framework preset: **Other**, tanpa build command, output dir kosong.)
2. Di project Vercel: **Storage > Create Database > Upstash Redis** (Marketplace), connect ke project.
   Env `KV_REST_API_URL` & `KV_REST_API_TOKEN` otomatis terisi.
3. **Settings > Environment Variables**, tambahkan:

| Nama | Wajib | Isi |
|---|---|---|
| `SESSION_SECRET` | Ya | string acak panjang (>= 32 karakter) |
| `OWNER_DISCORD` | Ya | username Discord Server Owner (huruf kecil) |
| `OWNER_CODE` | Disarankan | kode rahasia owner saat daftar |
| `INVITE_CODE` | Disarankan | kode undangan agar orang luar tidak bisa daftar |
| `POINTS_PER_ABSEN` | Opsional | default 10 |
| `SLOT_HOURS` | Opsional | jam slot absen WIB, default `21,22,23,0` (0 = 24:00) |
| `DEFAULT_ROLE` | Opsional | role anggota baru, default `Prospect` |
| `TEST_OPEN` | Hanya tes | `1` = abaikan jam agar bisa tes kapan saja. JANGAN diaktifkan di produksi |

4. Redeploy. Buka `/api/health` — `storage` harus `redis`.
5. **Dua akun (disarankan):** akun *Owner* = akun admin tersembunyi (tidak muncul di leaderboard/anggota/rekap/struktur, tidak ikut absen, tag diganti simbol mahkota). Akun *karakter* (mis. Treasurer) = daftar biasa, lalu Owner mengubah rolenya di halaman Anggota. Pakai username Discord yang BERBEDA untuk akun Owner, dan isi `OWNER_DISCORD` dengan username itu.
6. Server Owner daftar: tab DAFTAR, isi username sama dengan `OWNER_DISCORD`, centang "Saya Server Owner", isi Kode Owner.

## Jalankan lokal
`node dev-server.js` lalu buka http://localhost:3000 (tanpa Redis data disimpan di memori & hilang saat restart).

## Struktur
- `public/` — halaman, `style.css`, `app.js`, gambar
- `api/[action].js` — satu function untuk semua endpoint
- `lib/` — penyimpanan, auth, aturan role
