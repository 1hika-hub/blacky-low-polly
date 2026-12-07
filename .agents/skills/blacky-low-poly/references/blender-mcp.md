# Blender MCP di proyek ini

Proyek menggunakan add-on Blender Lab di dalam Blender dan server Python `blender-mcp` pada klien. Keduanya berkomunikasi lewat socket lokal. Server yang diarsipkan memiliki versi paket 1.0.2, sedangkan ekstensi Blender memiliki versi 1.0.0. Instalasi Blender Steam juga bisa dipakai. Pilih executable Blender yang benar pada mesin yang sedang digunakan.

## Memulai sesi

1. Jika repo baru diklon dan folder `tools/blender_mcp` kosong, jalankan `git submodule update --init tools/blender_mcp` dari akar repo. Commit yang dipakai proyek adalah `dbbf836ad4b1025f14a2b3b504c43903f39e0b04`.
2. Untuk pemasangan baru, gunakan paket add-on di `tools/mcp-1.0.0.zip` melalui **Install from Disk** di Blender. Aktifkan ekstensi dan start server pada preferensinya. Pasang paket Python dari `tools/blender_mcp/mcp` dalam environment yang dipilih untuk klien, lalu daftarkan executable `blender-mcp` sebagai server stdio. Jika sudah tersambung, langsung gunakan sesi tersebut.
3. Periksa koneksi lewat `get_blendfile_summary_datablocks`, `get_blendfile_summary_path_info`, lalu `get_objects_summary`. Jika beberapa jendela Blender terbuka, cocokkan file/scene yang dikembalikan dengan karakter yang akan direvisi. Saat meneliti file lain, versi alat berakhiran `_for_cli` dapat membukanya di latar belakang.
4. Gunakan ringkasan objek untuk parent, modifier, material, dan koleksi. Untuk API atau konsep yang belum jelas, cari dengan `get_python_api_docs`, `search_api_docs`, atau `search_manual_docs`. Untuk perubahan yang perlu Python, set mode, active object, dan selection secara eksplisit. Setelah pose berubah, perbarui dependency graph sebelum membaca posisi dunia. Gunakan tangkapan viewport atau kamera untuk memeriksa hasilnya.

Di submodule, `readme_tools.rst` berisi daftar alat, `mcp/blmcp/data/prompts.yml` berisi aturan kerja, dan direktori `mcp/blmcp/data/api` serta `manual` menyimpan dokumentasi yang dapat dicari secara luring. ZIP add-on berasal dari sumber yang sama. Lihat lisensi Blender MCP di `tools/blender_mcp/LICENSE`. [Dokumentasi Blender Lab](https://www.blender.org/lab/mcp-server/) · [Snapshot sumber yang dipakai](https://projects.blender.org/lab/blender_mcp/src/commit/dbbf836ad4b1025f14a2b3b504c43903f39e0b04)
