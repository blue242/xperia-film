# TODO — Xperia Film Mini App

## Selesai (Tahap 1 — Data Pipeline & Poster Engine)
- [x] Bangun arsitektur modular 9 file di `~/DOPESSORNO/xperia_film_sync/` (Termux Realme) dengan proteksi *anti-lock* `.session` di `$TMPDIR`.
- [x] Ekstraksi & pengayaan metadata **286 Film**, **18 Series (214 episode)**, dan **74 Donghua (1.589 episode)**.
- [x] Konversi & validasi **100% poster lokal `.webp`** (378 poster + 12 hero backdrop widescreen `.webp`) beserta `accent_color`.

## Selesai (Tahap 2 — Frontend Luxury UI/UX & Live GitHub Pages Deployment)
- [x] Bangun arsitektur frontend modular Anti-Monolith (`20+` file terpisah di bawah `src/`) menggunakan React 18, TypeScript, Vite 6, dan Tailwind CSS.
- [x] Implementasi atmosfer *Glassmorphism*, *Dynamic Ambient Aurora Glow* (`800ms`), dan SVG logo kustom `BrandLogo.tsx`.
- [x] Implementasi `PosterCard.tsx` 4-sudut penuh warna sesuai kategori (Film HD/Multi-part, Pita Vertikal `EPS` LK21 untuk Series, Pita Miring `COMPLETED` / `🔥` Anichin untuk Donghua).
- [x] Implementasi `HeroCarousel.tsx` widescreen swipeable, `ContinueWatchingBar.tsx` berlapis emas, `ContentRail.tsx` bertombol `SEMUA`, serta prinsip **Zero Dead Text** menuju `CatalogGridView.tsx` (Grid 3 Kolom, Load More per 36 item).
- [x] Implementasi 5 menu navigasi bawah (`Beranda`, `Film`, `Series`, `Donghua`, `Jelajah` + `Simpanan Gua`), `SearchOverlay.tsx` instan, `RouletteModal.tsx` (*Cinema Roulette*), dan `InfoRequestModal.tsx`.
- [x] Implementasi `DetailModal.tsx` lengkap pemilih Multi-part Film, Season/Episode Series berpenanda `✓`, pemilih Resolusi (`Otomatis`/`4K`/`1080p`/`720p`) & toggle urutan episode Donghua, serta integrasi penuh SDK `Telegram.WebApp`.
- [x] Buat skrip bantu `scripts/setup_telegram_bot.py` & `scripts/sync_and_deploy.ps1`, setup GitHub Actions `.github/workflows/deploy.yml`, dan deploy live ke `https://blue242.github.io/xperia-film/`.

## Selesai (Tahap 3 — Audit & Perbaikan Menyeluruh Mekanika Scroll Sentuh Mobile)
- [x] Hapus pengunci `touch-pan-x` pada `ContentRail.tsx` dan seragamkan seluruh strip horizontal dengan `.horizontal-rail-scroll` + `draggable={false}` pada poster/backdrop agar scroll vertikal halaman mulus 100%.
- [x] Optimasi gestur swipe `HeroCarousel.tsx` berbasis `useRef` (0% re-render saat sentuh, `touch-action: pan-y`).
- [x] Sentralisasi kunci scroll viewport modal di `App.tsx`, stabilisasi handler penutup dengan `useCallback`, dan rapikan CSS global (`luxury.css`).

## Selesai (Tahap 4 — Integrasi Penuh Bot `@xperiafilm_bot` & Branding)
- [x] Ekspor aset foto profil resmi `public/bot-avatar.jpg` (`640x640` RGB JPEG) dan lengkapi meta OpenGraph + `apple-touch-icon` di `index.html`.
- [x] Upgrade `scripts/setup_telegram_bot.py` untuk `setMyProfilePhoto`, menu WebApp `🎬 Buka Katalog`, bio, deskripsi, `/start`, dan `--verify-only`.

## Selesai (Tahap 5 — Multi-Device One-Command Sync `upmini`)
- [x] Upgrade `collector_series.py` untuk live scan `@Gudang_Series_Terbaru` (impor *read-only* `series_index` di `~/DOPESSORNO/media_hub`, fallback ke `series_catalog.json`).
- [x] Tambahkan union sumber donghua lintas HP (`donghua.json` + `donghua_sources.json` non-rahasia) di `collector_donghua.py` & mode cepat `--only all|film|series|donghua` di `run_sync.py` + `exporter.py`.
- [x] Tambahkan auto-discovery live channel publik Donghua berbendera `🇮🇩` lintas akun (`blue` & `Forge`) di `config_sync.py` (`load_all_donghua_credentials`) & `collector_donghua.py` (`discover_live_flagged_donghua_channels` dengan pengecualian channel gudang non-donghua & notifikasi channel Private), serta perbarui IP LAN Realme `.2` di `scripts/sync_and_deploy.ps1`.
- [x] Daftarkan SSH deploy key `github-xperia-film` (read-write) ke `blue242/xperia-film`, pasang `upmini.sh` -> `/data/data/com.termux/files/usr/bin/upmini`, serta clone `xperia_film_repo` di **Realme** dan **Xperia**.
- [x] Upgrade `scripts/sync_and_deploy.ps1` (deteksi otomatis Realme/Xperia/ARP port 8022 -> remote `upmini` -> `git pull --rebase`), tambah `upmini.cmd`, dan tambah script `"sync"` di `package.json`.
- [x] Tambah anti-cache fetch JSON (`?v=` + `cache: 'no-store'`) di `src/hooks/useCatalogData.ts` & meta anti-cache di `index.html`, serta pasang filter `_EXCLUDED_DONGHUA_USERNAMES` di `_ingest()` `collector_donghua.py` + bersihkan 2 entri/poster salah kategori (`film_fast_update`, `Gudang_Series_Terbaru`).

## Pekerjaan Tertunda / Opsional Ke Depan
- [ ] Opsional: Aktifkan Main Mini App via `@BotFather` (`/setmainapp` -> `@xperiafilm_bot`) bila ingin `has_main_web_app=true` untuk direct link `https://t.me/xperiafilm_bot?startapp`.
- [ ] Opsional: Menjadwalkan Task Scheduler Windows mingguan untuk `upmini.cmd` bila diinginkan sinkronisasi terjadwal otomatis.
