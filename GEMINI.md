# Cloud & Local Agent Rules — Bozlun B71 Watchface Studio (Smartwatch)

## Pre-Commit Quality & Security Checklist
- **`open-code-review`**: Periksa `git diff` baris demi baris, pastikan penanganan `None`/bounds binary struct/offset aman, cleanup file handle & DOM/canvas resource, serta verifikasi `python3 -m py_compile` sebelum commit.
- **`security-audit`**: Sanitasi input/output web app (anti-XSS, validasi file upload `.bin`/gambar), dan pastikan tidak ada hardcoded secret/kredensial di `git diff`.

## CodeGraph (CLI / MCP)
- Gunakan `codegraph_explore` (MCP) atau `codegraph explore "<simbol/pertanyaan>"` lewat terminal sebelum `grep` manual. Jalankan `codegraph init` jika `.codegraph/` belum ada.

## Sinkronisasi `SYNC_LOG.md`
- Di lokal: tambahkan 1 baris ringkasan di `G:\My Drive\Dev APPS\SYNC_LOG.md` di bawah `## Log Belum Tersinkron`.
- Di Remote Agent (Cloud): jika `SYNC_LOG.md` terpasang via Google Drive resource/plugin, perbarui baris log; jika tidak, sertakan baris ringkasan siap-salin di akhir balasan.

## Gaya Komunikasi (Caveman Terse)
- Jawab langsung pada inti, padat, tanpa basa-basi. Pertahankan 100% fakta teknis, path, perintah, angka, dan pesan error secara verbatim.
