# Panduan Mengubah Data, Konten Project, Tema, dan Aset

Panduan ini menjelaskan cara mengubah teks, daftar skill, project, gambar, ikon, dan tampilan visual portofolio pada branch `development`.

> Untuk cara menjalankan preview lokal, build produksi, dan deployment ke GitHub Pages, lihat [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md).

---

## 1. Peta File yang Sering Diubah

| Kebutuhan | Lokasi File |
| :--- | :--- |
| Judul situs, `baseURL`, favicon, tema default (`dark`/`light`) | [`hugo.yaml`](hugo.yaml) |
| Profil, hero, marquee, capabilities, bio, metrik, skills, kontak, footer | [`data/portfolio.yaml`](data/portfolio.yaml) |
| Daftar dan halaman detail project | [`content/projects/*.md`](content/projects/) |
| Foto profil, favicon, dan gambar project | [`static/`](static/) |
| Warna tema, tipografi, animasi, dan layout CSS | [`assets/css/main.css`](assets/css/main.css) |
| Interaksi menu mobile & filter tab skills | [`assets/js/main.js`](assets/js/main.js) |

---

## 2. Mengubah Data Utama (`data/portfolio.yaml`)

Semua bagian di halaman depan mengambil data langsung dari `data/portfolio.yaml`. Anda cukup mengubah nilainya tanpa menyentuh file HTML di `layouts/`.

### A. Brand & Menu Navigasi

```yaml
brand:
  name: "Firman.dev"
  href: "#home"

navigation:
  - label: "Home"
    href: "/#home"
  - label: "About"
    href: "/#about"
```

### B. Bagian Hero & Foto Profil

```yaml
hero:
  badgeIcon: "terminal"
  badgeText: "Open to Software Engineering roles"
  greeting: "Hello"
  intro: "I'm Firman Aonillah"
  role: "Web Developer"
  summary: "Ringkasan singkat 1–2 kalimat tentang fokus engineering Anda."
  primaryCta:
    label: "Get in touch"
    href: "#contact"
  secondaryCta:
    label: "Explore work"
    href: "#projects"
  portrait:
    src: "/firman.jpg"
    alt: "Firman Aonillah"
  statusCard:
    command: 'git commit -m "ship"'
```

- `badgeIcon` menggunakan nama ikon dari **Material Symbols Outlined** (misalnya `terminal`, `code`, `rocket_launch`, `verified`).
- Pastikan nilai `portrait.src` diawali `/` dan huruf besar-kecilnya **persis sama** dengan nama file di dalam `static/` (karena server GitHub Pages bersifat *case-sensitive*).

### C. Marquee Teknologi

```yaml
marquee:
  ariaLabel: "Core technologies"
  items:
    - "JavaScript"
    - "TypeScript"
    - "React JS"
```

Tambahkan atau hapus item sesuai teknologi utama yang ingin ditampilkan berjalan di pita marquee.

### D. About, Capabilities, dan Metrik

```yaml
about:
  heading: "About me"
  paragraphs:
    - "Paragraf pertama tentang diri Anda."
    - "Paragraf kedua tentang pengalaman dan fokus teknis Anda."
  capabilities:
    - icon: "web"
      title: "Frontend Engineering"
      description: "Deskripsi singkat layanan atau keahlian."
  metrics:
    - value: "10"
      suffix: "+"
      label: "Completed Projects"
```

- Gunakan ikon Material Symbols pada `icon` (contoh: `web`, `dns`, `devices`, `cloud_done`, `terminal`).
- Jika Anda belum ingin menampilkan `metrics`, hapus atau beri komentar `#` pada blok `metrics:`.

### E. Skills & Kategori Tab Filter

```yaml
skills:
  heading: "Skills & Tech Stack"
  subtitle: "Languages, frameworks, and tools used across web and application development."
  categories:
    - id: "all"
      label: "All"
    - id: "language"
      label: "Languages"
    - id: "framework"
      label: "Frameworks"
    - id: "tool"
      label: "Tools"
  items:
    - name: "TypeScript"
      category: "language"
      categoryLabel: "Language"
      description: "Deskripsi singkat penggunaan TypeScript."
```

- Nilai `category` pada setiap item **harus cocok** dengan salah satu `id` di `categories` (`language`, `framework`, atau `tool`) agar tab filter berfungsi.
- Kartu dengan `category: "language"` otomatis memakai warna aksen utama, sedangkan kategori lain memakai warna aksen sekunder.

### F. Kontak & Footer

```yaml
contact:
  heading: "Have a project or role in mind?"
  subtitle: "Let's discuss engineering work and collaboration."
  ctaLabel: "Send an email"
  email: "mailto:firmanaonillah@gmail.com"

footer:
  owner: "Firman Aonillah"
  note: "Built with Hugo."
  links:
    - label: "GitHub"
      href: "https://github.com/aonillah21"
```

- Link dengan awalan `http://` atau `https://` otomatis dibuka di tab baru (`target="_blank" rel="noopener noreferrer"`).
- Link `mailto:` dibuka langsung di aplikasi email pengguna.

---

## 3. Mengelola Project (`content/projects/*.md`)

Setiap file `.md` di dalam folder `content/projects/` (kecuali `_index.md`) akan otomatis:
1. Ditampilkan pada section **Featured Work** di halaman utama (`#projects`).
2. Ditampilkan di halaman daftar `/projects/`.
3. Memiliki halaman detail sendiri di `/projects/<nama-file>/`.

### A. Mengatur Urutan & Tampilan Zig-Zag

Gunakan field `weight` di frontmatter (`1`, `2`, `3`, dst.). Layout otomatis menukar posisi teks dan preview (kiri/kanan) pada setiap item ganjil/genap.

### B. Mode Preview Terminal vs Gambar

**Opsi 1 — Preview Terminal (Default):**

```yaml
previewType: "terminal"
terminalTitle: "nama-project — summary"
terminalLines:
  - '$ project --name "Nama Project"'
  - "[stack] TypeScript, React JS"
  - "[scope] Ringkasan publik singkat"
```

Baris yang diawali `$` otomatis mendapat highlight warna aksen utama pada simbol `$`.

**Opsi 2 — Preview Gambar:**

```yaml
previewType: "image"
previewImage: "/images/nama-project/preview.png"
previewAlt: "Tampilan aplikasi Nama Project"
```

> **Catatan keamanan:** Pastikan gambar dan teks yang dipublikasikan tidak mengandung data sensitif perusahaan, kredensial, URL internal, atau screenshot sistem privat.

### C. Menambah Project Baru

Buat file baru, misalnya `content/projects/project-baru.md`:

```markdown
---
title: "Project Baru"
weight: 4
featured: true
summary: "Ringkasan singkat 1–2 kalimat untuk kartu di halaman utama."
tags:
  - "TypeScript"
  - "Next.js"
role: "Frontend Engineer"
period: "2026"
previewType: "terminal"
terminalTitle: "project-baru — zsh"
terminalLines:
  - '$ project --name "Project Baru"'
  - "[stack] TypeScript, Next.js"
  - "Ready for production."
---

## Overview

Penjelasan lengkap yang aman untuk publik tentang tujuan dan hasil project.

## Responsibilities

- Poin kontribusi pertama.
- Poin kontribusi kedua.

## Technical Stack

- **Language:** TypeScript
- **Framework:** Next.js
```

Untuk menghapus project dari website, cukup hapus file `.md`-nya di `content/projects/` (saat build berikutnya di GitHub Actions, file HTML lamanya di branch `build` juga akan ikut dihapus otomatis).

---

## 4. Mengganti Gambar, Favicon, dan Aset (`static/`)

Semua file di dalam `static/` disalin oleh Hugo langsung ke root website (`public/`):

- **Foto Profil:**
  - Ganti file `static/firman.jpg`, **atau** simpan file baru misalnya `static/images/avatar.webp` lalu ubah `hero.portrait.src` di `data/portfolio.yaml` menjadi `"/images/avatar.webp"`.
- **Favicon:**
  - Ganti `static/icon/F-logo.ico`, atau simpan file baru di `static/icon/` dan perbarui `params.favicon` di `hugo.yaml`.
- **Gambar Project:**
  - Simpan di subfolder terorganisir, misalnya `static/images/nama-project/cover.png`, lalu referensikan sebagai `"/images/nama-project/cover.png"`.
- **Optimasi & Kebersihan:**
  - Kompres gambar besar (disarankan `< 300 KB` untuk web, format `.webp`, `.png`, atau `.jpg`).
  - Hapus aset di `static/images/` yang sudah tidak dipakai agar ukuran repository tetap ringan.

---

## 5. Mengubah Warna Tema & Mode Default (`hugo.yaml` & `assets/css/main.css`)

### A. Mengganti Mode Default (`dark` / `light`)

Ubah di `hugo.yaml`:

```yaml
params:
  defaultTheme: "dark" # ubah ke "light" jika ingin default terang
```

### B. Mengubah Warna Desain Token

Buka `assets/css/main.css`:
- Bagian `:root { ... }` mengatur palet warna **Light Mode**.
- Bagian `html.dark { ... }` mengatur palet warna **Dark Mode**.

Variabel utama yang paling sering disesuaikan:
- `--primary` & `--on-primary`: warna aksen tombol, link aktif, dan indikator.
- `--surface`, `--surface-container`, `--surface-container-low`: warna latar halaman dan kartu.
- `--on-surface`, `--on-surface-variant`: warna teks utama dan teks sekunder.
- `--outline-variant`: warna garis tepi (*border*) kartu dan header.

---

## 6. Cek Hasil & Simpan Perubahan

Setiap selesai mengubah data atau aset:

1. Cek tampilan secara lokal dengan `hugo server -D`.
2. Pastikan build produksi bersih tanpa error dengan `hugo --minify --gc`.
3. Commit dan push perubahan pada branch `development`:

   ```powershell
   git status
   git add .
   git commit -m "content: update portfolio data and projects"
   git push origin development
   ```

4. Setelah GitHub Actions selesai memperbarui branch `build`, review lalu merge `build` ke `master` menggunakan **merge commit** (lihat langkah lengkapnya di [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)).

