# general

Kumpulan rule & skill untuk AI coding agent.

## 1. AntiSlop Skill (UI, Copywriting, Kode)

Berisi core rulebook, rules, dan 7 skill dari [`miqdadbadjuber/anti-slop`](https://github.com/miqdadbadjuber/anti-slop) (MIT License, Copyright (c) 2026 Miqdad Badjuber).

- [`antislop.md`](./antislop.md) — Core rulebook (filter untuk UI, web page, copywriting, dan komentar kode generik)
- [`GUIDE.md`](./GUIDE.md) — Panduan penggunaan & instalasi per agent
- [`rules/`](./rules) — Rule file (`antislop.md`, `antislop.mdc`)
- [`skills/`](./skills):
  - `antislop`
  - `antislop-code`
  - `antislop-copywriting`
  - `antislop-human`
  - `antislop-layoutmobile`
  - `antislop-pixel`
  - `antislop-ui`
- [`LICENSE`](./LICENSE) — Lisensi MIT asli dari `miqdadbadjuber/anti-slop`

## 2. Skill Skripsi, Akademik & Penulisan Bahasa Indonesia

Dua skill terbaik berbahasa Indonesia (keduanya lisensi MIT):

### [`skills/naskah-id/`](./skills/naskah-id)
Dari [`nothinx/naskah-id`](https://github.com/nothinx/naskah-id) (MIT License, Copyright (c) 2026 nothinx).
Khusus untuk menulis dan menyunting karya ilmiah berbahasa Indonesia: **skripsi, tesis, disertasi, artikel jurnal SINTA, proposal hibah, makalah, laporan penelitian, tinjauan pustaka, dan abstrak**.

Keunggulan:
- Mengikuti kaidah **EYD V** dan **KBBI** (`references/ejaan-eyd-v.md`, `references/kata-baku.md`, `references/kalimat-efektif.md`)
- Mendeteksi & menghilangkan pola tulisan khas AI dalam naskah Indonesia (`references/pola-ai.md`)
- Menjaga integritas akademik: angka, hasil, nama, dan sitasi tidak diubah; memakai penanda `[PERLU DATA: ...]` dan `[PERLU RUJUKAN: ...]` bila kurang
- Dilengkapi skrip bantu (`scripts/periksa.py`, `scripts/openalex.py`)
- Catatan: folder `contoh/` dari upstream tidak disertakan karena lisensi terpisah (CC BY-SA 4.0)

### [`skills/humanizer-indonesia/`](./skills/humanizer-indonesia)
Dari [`adhiprib/humanizer-indonesia`](https://github.com/adhiprib/humanizer-indonesia) (MIT License).
Menyunting teks bahasa Indonesia agar lebih luwes, tidak kaku, dan tidak terasa seperti keluaran AI atau terjemahan literal (`references/id-ai-tells.md`, `scripts/metrik.py`).

## Lisensi & Atribusi

- [`miqdadbadjuber/anti-slop`](https://github.com/miqdadbadjuber/anti-slop) — MIT License
- [`nothinx/naskah-id`](https://github.com/nothinx/naskah-id) — MIT License (disertakan di `skills/naskah-id/LICENSE`)
- [`adhiprib/humanizer-indonesia`](https://github.com/adhiprib/humanizer-indonesia) — MIT License (disertakan di `skills/humanizer-indonesia/LICENSE`)
