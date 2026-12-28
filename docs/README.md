# Panduan Membaca Dokumentasi POS Retail

Repo ini punya dokumen aktif dan dokumen historis. **Mulai dari dokumen aktif**;
dokumen historis hanya untuk konteks keputusan lama dan bukan acuan implementasi.

## Urutan baca yang disarankan

### Untuk pembeli / evaluasi produk
1. [`README.md`](../README.md) — ringkasan produk, fitur aktual, quick start, akun demo.
2. [`DEPLOYMENT.md`](../DEPLOYMENT.md) — panduan server lengkap (Nginx, env, Supervisor, backup).
3. [`docs/LICENSE_BUSINESS_RULES.md`](LICENSE_BUSINESS_RULES.md) — aturan lisensi & white-label.
4. [`docs/CMS_WHITE_LABEL_USER_GUIDE.md`](CMS_WHITE_LABEL_USER_GUIDE.md) — operasional CMS & brand.
5. [`CHANGELOG.md`](../CHANGELOG.md) — riwayat versi & perubahan.

### Untuk developer / integrasi
1. [`README.md`](../README.md) — fitur & setup lokal.
2. [`docs/DEPLOYMENT.md`](DEPLOYMENT.md) — alur rilis versi baru dari `main`.
3. [`docs/API.md`](API.md) — kontrak API v1 (`/api/v1`).
4. [`docs/API_CONTRACT_MOBILE_PARITY.md`](API_CONTRACT_MOBILE_PARITY.md) — kontrak untuk aplikasi Flutter.
5. [`docs/TESTING.md`](TESTING.md) — lapisan pengujian & perintah verifikasi.
6. [`docs/ERD.md`](ERD.md) — referensi relasi tabel utama.
7. [`docs/FLUTTER_BRANDING.md`](FLUTTER_BRANDING.md) — branding aplikasi Flutter.

### Laporan snapshot (bukan acuan harian)
- [`docs/FINALIZATION_PROGRESS.md`](FINALIZATION_PROGRESS.md)
- [`docs/FINALIZATION_REPORT.md`](FINALIZATION_REPORT.md)

## Dokumen aktif

| Dokumen | Isi |
|---|---|
| [`README.md`](../README.md) | Fitur aktual, quick start, akun demo, scheduler |
| [`DEPLOYMENT.md`](../DEPLOYMENT.md) | Setup server & update/rilis (bagian 13) |
| [`docs/DEPLOYMENT.md`](DEPLOYMENT.md) | Runbook rilis versi pendek |
| [`docs/API.md`](API.md) | Kontrak API v1 |
| [`docs/API_CONTRACT_MOBILE_PARITY.md`](API_CONTRACT_MOBILE_PARITY.md) | Kontrak API mobile/Flutter |
| [`docs/TESTING.md`](TESTING.md) | Strategi & perintah pengujian |
| [`docs/CMS_WHITE_LABEL_USER_GUIDE.md`](CMS_WHITE_LABEL_USER_GUIDE.md) | Panduan operasional CMS & white-label |
| [`docs/LICENSE_BUSINESS_RULES.md`](LICENSE_BUSINESS_RULES.md) | Aturan bisnis lisensi |
| [`docs/FLUTTER_BRANDING.md`](FLUTTER_BRANDING.md) | Branding build Flutter |
| [`docs/ERD.md`](ERD.md) | Entity Relationship Diagram |
| [`CHANGELOG.md`](../CHANGELOG.md) | Riwayat perubahan per versi |

## Dokumen historis (jangan dijadikan acuan implementasi)

Dokumen berikut menggambarkan kondisi/rencana lama (mis. era panel Filament yang
sudah dihapus) dan sudah diberi banner `DOKUMEN HISTORIS`:

- [`docs/PRD.md`](PRD.md) — PRD awal; status fitur terkini ada di catatan atas + README.
- [`docs/ARCHITECTURE.md`](ARCHITECTURE.md) — arsitektur era Filament.
- [`docs/CMS_WHITE_LABEL_ARCHITECTURE.md`](CMS_WHITE_LABEL_ARCHITECTURE.md)
- [`docs/CMS_WHITE_LABEL_AUDIT.md`](CMS_WHITE_LABEL_AUDIT.md)
- [`docs/FEATURE_SCORECARD.md`](FEATURE_SCORECARD.md)
- [`docs/FINAL_AUDIT_REPORT.md`](FINAL_AUDIT_REPORT.md)
- [`docs/TILLORA_MIGRATION.md`](TILLORA_MIGRATION.md)
- [`docs/ui-ux-redesign-audit.md`](ui-ux-redesign-audit.md)
- [`docs/ui-ux-redesign-implementation.md`](ui-ux-redesign-implementation.md)

## Aturan singkat

- Cek fitur aktual → `README.md` bagian **Features**.
- Cek cara deploy/update → `DEPLOYMENT.md` bagian 13.
- Cek endpoint → `docs/API.md`.
- Jika dokumen historis berbeda dengan kode, **kode + README + CHANGELOG yang menang**.
