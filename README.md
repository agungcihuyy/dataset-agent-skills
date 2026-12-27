# Dataset Agent Skills (GitHub AI Skills & Plugins Scraper)

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![GitHub API](https://img.shields.io/badge/GitHub-REST%20API-black)
![License](https://img.shields.io/badge/License-MIT-green)

Dataset dan proyek **Jupyter Notebook** untuk mencari, mengumpulkan, dan merapikan data repositori **AI Agent Skills & Plugins** (seperti `SKILL.md`, plugin Antigravity seperti `agy-fast` & `antislop`, Claude Code skills, Cursor skills, dll.) di seluruh GitHub menggunakan **GitHub REST API**.

## Fitur Utama

- **Pencarian Multi-Query & Anti-Duplikat:** Mencari lintas topik dan kata kunci AI skills/plugins sekaligus, lalu menggabungkan hasilnya tanpa duplikat berdasarkan jumlah *stars*.
- **Penanganan Rate Limit Otomatis:** Memantau header *rate limit* GitHub API (`403` / `429`) dan menunggu otomatis sebelum melanjutkan.
- **Scan File `SKILL.md`:** Memindai struktur repo teratas untuk menemukan file `SKILL.md`, termasuk parsing *YAML frontmatter* multi-baris (`name` dan `description`).
- **Output Terpisah (`raw/` & `clean/`):**
  - `output/clean/` — CSV standar (`,`) dan CSV khusus **Microsoft Excel Indonesia** (`;`), kolom ringkas, tanggal rapi, dan bebas duplikat.
  - `output/raw/` — Data mentah lengkap (CSV & JSON) langsung dari GitHub API.

## Struktur Folder

```text
dataset-agent-skills/
├── notebooks/
│   └── github_ai_skills_scraper.ipynb   # Notebook utama scraper
├── output/
│   ├── clean/                           # Dataset sudah dirapikan (siap baca)
│   └── raw/                             # Dataset mentah / belum dirapikan (JSON & CSV)
├── .env.example                         # Template konfigurasi GITHUB_TOKEN
├── .gitignore                           # Mencegah .env ikut ter-push
├── LICENSE                              # Lisensi MIT
├── README.md                            # Dokumentasi proyek
└── requirements.txt                     # Daftar dependency Python
```

## Instalasi & Setup

1. **Clone repositori ini**
   ```bash
   git clone https://github.com/agungcihuyy/dataset-agent-skills.git
   cd dataset-agent-skills
   ```

2. **Install dependency**
   ```bash
   pip install -r requirements.txt
   ```

3. **Siapkan GitHub Personal Access Token (Disarankan)**
   - Buat **Fine-grained Personal Access Token** gratis di [GitHub Settings → Tokens](https://github.com/settings/tokens) dengan akses **`Public repositories`** (read-only).
   - Salin `.env.example` menjadi `.env`, lalu isi token kamu:
     ```env
     GITHUB_TOKEN=github_pat_xxxxxxxxxxxxxxxxxxxx
     ```
   - Tanpa token tetap bisa berjalan (10 pencarian/menit, 60 request/jam). Dengan token, limit naik menjadi **30 pencarian/menit** dan **5.000 request/jam**.

> **Keamanan:** File `.env` sudah terdaftar di `.gitignore` agar token pribadi kamu tidak pernah ikut ter-upload ke GitHub.

## Cara Menjalankan

1. Buka `notebooks/github_ai_skills_scraper.ipynb` di VS Code / editor favorit kamu (pilih kernel Python, lalu klik **Run All**), **atau** jalankan lewat browser:
   ```bash
   jupyter notebook notebooks/github_ai_skills_scraper.ipynb
   ```
2. Ubah daftar kata kunci (`QUERIES`), minimal stars (`MIN_STARS`), atau jumlah halaman (`MAX_PAGES`) di **Cell 2** sesuai kebutuhan.
3. Jalankan semua cell dari atas ke bawah — hasil otomatis tersimpan di folder `output/clean/` dan `output/raw/`.

## Format Output (`output/`)

### 1. `output/clean/` — Sudah Dirapikan (Siap Baca)
| File | Deskripsi |
| :--- | :--- |
| `github_ai_skills.csv` | Daftar repositori bersih (pemisah `,`) |
| `github_ai_skills_excel_id.csv` | Daftar repositori khusus Microsoft Excel Indonesia (pemisah `;`) |
| `skill_md_files.csv` | Daftar skill unik dari file `SKILL.md` (pemisah `,`) |
| `skill_md_files_excel_id.csv` | Daftar skill unik khusus Excel Indonesia (pemisah `;`) |

### 2. `output/raw/` — Data Mentah (Belum Dirapikan)
| File | Deskripsi |
| :--- | :--- |
| `github_ai_skills.csv` | Data mentah repositori (semua kolom asli API) |
| `github_ai_skills.json` | Data mentah lengkap repositori (JSON) |
| `skill_md_files.csv` | Data mentah seluruh file `SKILL.md` sebelum deduplikasi |
| `skill_md_files.json` | Data mentah lengkap file `SKILL.md` (JSON) |

**Kolom `output/clean/github_ai_skills.csv`:**
`No` · `Repository` · `Stars` · `Forks` · `Bahasa` · `Deskripsi` · `Topik` · `Lisensi` · `Terakhir Update` · `URL`

**Kolom `output/clean/skill_md_files.csv`:**
`No` · `Repository` · `Stars` · `Nama Skill` · `Deskripsi Skill` · `Lokasi File` · `URL`

## Lisensi

Proyek ini dirilis di bawah lisensi [MIT](LICENSE).
