# Panduan Pengecekan Lokal, Build, dan Deployment ke GitHub Pages

Dokumen ini menjelaskan alur lengkap mulai dari mengedit konten, mengecek tampilan secara lokal, menjalankan production build Hugo, hingga deployment ke GitHub Pages (`https://aonillah21.github.io/`).

---

## 1. Arsitektur Branch

Repositori ini menggunakan 3 branch dengan tanggung jawab terpisah:

1. **`development`** — Source code Hugo (`hugo.yaml`, `data/`, `content/`, `layouts/`, `assets/`, `static/`, `.github/workflows/`).
   - Semua perubahan desain dan konten dilakukan di branch ini.
   - Folder `public/` diabaikan oleh `.gitignore` dan **tidak** di-commit ke `development`.
2. **`build`** — Hasil compile static website (isi folder `public/`).
   - Diperbarui otomatis oleh GitHub Actions setiap kali ada `push` ke `development`.
   - File lama yang tidak lagi dihasilkan oleh Hugo otomatis ikut terhapus dari branch `build`.
3. **`master`** — Branch production yang tayang di GitHub Pages (`/` root).
   - **Jangan** merge langsung dari `development` ke `master`.
   - Update ke `master` hanya dilakukan lewat review dan **merge commit** dari `build` ke `master`.

```text
development (source Hugo)
   │  git push origin development
   ▼
GitHub Actions (hugo --minify --gc)
   │  update otomatis
   ▼
build (hasil static public/)
   │  review & merge commit (PR / git merge)
   ▼
master (GitHub Pages production)
```

---

## 2. Prasyarat Lokal

Project ini menggunakan **Hugo Extended versi `0.171.0`** (sama dengan versi yang di-pin di `.github/workflows/hugo.yml`).

Cek apakah `hugo` sudah terbaca di terminal PowerShell baru:

```powershell
hugo version
```

Jika belum terbaca di sesi terminal saat ini, jalankan langsung dari lokasi instalasi:

```powershell
& "$env:LOCALAPPDATA\Programs\hugo\hugo.exe" version
```

Output yang diharapkan mengandung `hugo v0.171.0` dan `extended`.

---

## 3. Mengedit Konten Portofolio

Sebelum cek lokal atau build, lengkapi placeholder yang ada di:

- **`data/portfolio.yaml`**: Mengatur teks hero, status ketersediaan, ringkasan, marquee teknologi, layanan/capabilities, bio, metrik, daftar skill (`language`, `framework`, `tool`), kontak, dan link footer.
- **`content/projects/*.md`**: Mengatur daftar project (`jubelio-chat.md`, `working-report-project.md`, `io-project.md`) serta halaman detail masing-masing project.
  - Pastikan tidak memublikasikan informasi rahasia perusahaan, screenshot internal, atau detail arsitektur privat.

---

## 4. Pengecekan Secara Lokal (Local Preview)

1. Pastikan Anda berada di branch `development`:

   ```powershell
   git checkout development
   ```

2. Jalankan server lokal Hugo:

   ```powershell
   hugo server -D
   ```

   *(Jika `hugo` belum ada di `PATH` sesi ini, gunakan `& "$env:LOCALAPPDATA\Programs\hugo\hugo.exe" server -D`.)*

3. Buka alamat yang muncul di terminal (biasanya `http://localhost:1313/`) di browser, lalu periksa:
   - **Tampilan visual & responsivitas:** Cek ukuran desktop dan mobile (gunakan DevTools toggle device).
   - **Navigasi & Drawer Mobile:** Pastikan tombol menu mobile membuka/menutup drawer dengan benar dan semua link section (`#home`, `#about`, `#skills`, `#projects`, `#contact`) mengarah ke bagian yang tepat.
   - **Filter Skills:** Klik tab `All`, `Languages`, `Frameworks`, dan `Tools` (juga bisa dicoba dengan tombol panah kiri/kanan pada keyboard).
   - **Halaman Project & 404:** Klik judul project atau *View details* (misalnya `/projects/jubelio-chat/`, `/projects/`) dan coba URL acak untuk memastikan halaman `404` tampil rapi.
   - **Aset & Foto:** Pastikan foto profil (`/firman.jpg`) dan favicon (`/icon/F-logo.ico`) tampil tanpa error di tab Network/Console browser.
   - **Konten:** Pastikan tidak ada placeholder `[...]` yang terlewat atau informasi sensitif sebelum dipublikasikan.

4. Tekan `Ctrl + C` di terminal untuk menghentikan `hugo server`.

---

## 5. Build Produksi Secara Lokal

Untuk mensimulasikan proses build yang dijalankan oleh GitHub Actions:

```powershell
Remove-Item -Recurse -Force public -ErrorAction SilentlyContinue
hugo --minify --gc
```

Periksa hal berikut setelah build selesai:

1. Command keluar tanpa `ERROR` maupun `WARN`.
2. Folder `public/` berisi output lengkap:
   - `public/index.html`
   - `public/404.html`
   - `public/sitemap.xml`
   - `public/index.xml`
   - `public/robots.txt`
   - `public/css/main.min.<hash>.css` dan `public/js/main.min.<hash>.js`
   - `public/projects/index.html` serta halaman detail project
   - `public/firman.jpg`, `public/icon/F-logo.ico`, dan `public/images/...`
3. Jalankan `git status` untuk memastikan folder `public/` tidak muncul sebagai untracked files di branch `development`.

---

## 6. Push ke GitHub & Otomatisasi Build (`development` → `build`)

### A. Push Awal (Jika `build` dan `development` Belum Ada di Remote)

Karena branch `build` dan `development` dibuat secara lokal terlebih dahulu, push keduanya ke `origin` saat Anda siap:

```powershell
git push -u origin build
git push -u origin development
```

### B. Alur Kerja Harian Setelahnya

1. Commit perubahan Anda di branch `development`:

   ```powershell
   git status
   git add <file-yang-diubah>
   git commit -m "chore: update portfolio content"
   git push origin development
   ```

2. GitHub Actions (`.github/workflows/hugo.yml`) akan otomatis:
   - Menjalankan `hugo --minify --gc` dengan Hugo Extended `0.171.0`.
   - Menambahkan file `.nojekyll`.
   - Memvalidasi file penting (`index.html`, `sitemap.xml`, `index.xml`, `projects/index.html`, aset statis).
   - Menyinkronkan isi `public/` ke branch `build` (termasuk menghapus file lama yang sudah tidak ada) tanpa menyentuh `master`.

3. Pantau status workflow di tab **Actions** pada repositori GitHub Anda hingga berstatus hijau (Success).

---

## 7. Review & Deployment ke Production (`build` → `master`)

Setelah workflow selesai memperbarui branch `build`, production di `master` **tidak** otomatis berubah. Lakukan langkah berikut untuk menayangkan perubahan:

### Opsi 1: Melalui Pull Request di GitHub (Direkomendasikan)

1. Buka repositori di GitHub → tab **Pull requests** → **New pull request**.
2. Set **`base: master`** ← **`compare: build`**.
3. Review daftar perubahan file di tab **Files changed** (pastikan aset dan halaman HTML sudah sesuai).
4. Klik **Merge pull request** dan **WAJIB pilih `Create a merge commit`**.
   - **Hindari** *Squash and merge* atau *Rebase and merge* agar riwayat branch `build` dan `master` tetap terhubung rapi untuk merge berikutnya.

### Opsi 2: Melalui Git CLI Lokal

```powershell
git fetch origin
git diff origin/master..origin/build --stat
git checkout master
git pull origin master
git merge --no-ff origin/build -m "deploy: merge verified build into master"
git push origin master
git checkout development
```

---

## 8. Verifikasi GitHub Pages Production

1. Di GitHub, buka **Settings → Pages** dan pastikan konfigurasi tetap:
   - **Source:** `Deploy from a branch`
   - **Branch:** `master` / `/ (root)`
2. Tunggu workflow `pages build and deployment` selesai di tab **Actions**.
3. Buka `https://aonillah21.github.io/` (gunakan hard refresh `Ctrl + F5` jika cache browser masih menyimpan versi lama) dan cek:
   - Halaman utama, gambar `/firman.jpg`, CSS/JS minifikasi termuat dengan status HTTP `200`.
   - Halaman `/projects/` dan detail project dapat diakses.
   - `https://aonillah21.github.io/sitemap.xml` dan `https://aonillah21.github.io/index.xml` aktif dan valid.

