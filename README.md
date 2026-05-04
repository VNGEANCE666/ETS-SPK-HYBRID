# SPK Rekomendasi Beasiswa — Model Hibrid AHP-SAW-KMKK

> Sistem Penunjang Keputusan berbasis model driven untuk ETS Mata Kuliah Sistem Penunjang Keputusan

🔗 **Live Demo:** [GitHub Pages URL setelah di-push]

## 📋 Tentang Sistem

Aplikasi SPK (Sistem Penunjang Keputusan) ini mengimplementasikan **model hibrid** yang mengintegrasikan:
- **AHP** (Analytic Hierarchy Process) — pembobotan kriteria
- **SAW** (Simple Additive Weighting) — perangkingan alternatif
- **KMKK** (Klasifikasi Multi-Kriteria berbasis Konsistensi) — validasi & klasifikasi

**Kasus:** Seleksi Penerima Beasiswa Mahasiswa  
**Kriteria:** IPK, Penghasilan Orang Tua, Tanggungan Keluarga, Aktivitas Organisasi, Prestasi

## 🏗️ Arsitektur Sistem

```
📦 SPK Beasiswa
├── 🗄️  Database Layer  → localStorage (live database, persisten)
├── 🔢  Model Base      → AHP + SAW + KMKK (pure JavaScript)
└── 🖥️  UI Base         → HTML5 / CSS3 / Vanilla JS
```

## 🚀 Deploy ke GitHub Pages

```bash
# 1. Clone atau buat repo baru
git init
git add .
git commit -m "Initial commit: SPK Beasiswa AHP-SAW-KMKK"

# 2. Push ke GitHub
git remote add origin https://github.com/USERNAME/spk-beasiswa.git
git push -u origin main

# 3. Aktifkan GitHub Pages
# Settings → Pages → Source: main branch → / (root)
```

Akses di: `https://USERNAME.github.io/spk-beasiswa/`

## 📖 Fitur

| Modul | Fitur |
|-------|-------|
| Database | CRUD kandidat, export CSV, data sampel |
| Kriteria | Definisi 5 kriteria dengan tipe benefit/cost |
| AHP | Matriks perbandingan interaktif, uji CR, visualisasi bobot |
| SAW | Normalisasi, scoring, ranking visual |
| KMKK | Klasifikasi fuzzy 4 kelas, validasi konsistensi |
| Hasil | Ranking final, kartu top-3, rekomendasi |
| Laporan | Mini skripsi 6 bab terintegrasi |

## 🎓 Konteks Akademik

- **Mata Kuliah:** Sistem Penunjang Keputusan (SPK)
- **Jenis Tugas:** ETS (Evaluasi Tengah Semester)
- **Model:** Model Driven DSS dengan algoritma hibrid
- **Deliverable:** Aplikasi SPK + Laporan Mini Skripsi

## 📚 Referensi

- Saaty, T.L. (1980). The Analytic Hierarchy Process. McGraw-Hill.
- Fishburn, P.C. (1967). Additive utilities with incomplete product sets. Operations Research.
- Turban et al. (2011). Decision Support Systems and Intelligent Systems. Prentice Hall.
