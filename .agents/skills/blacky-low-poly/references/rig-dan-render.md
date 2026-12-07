# Rig, kontak, dan render

## Pilih file sesuai pose

Kelima file utama Rika memakai armature `Rika | Pose Rig` dengan 35 tulang. Di workspace `Rika Posing`, buka Pose Mode. Lihat bone collections untuk mengisolasi kontrol. `Root` menggeser karakter, sedangkan `Pelvis`, `Spine`, dan `Chest` membentuk gestur tubuh. Rotasi lengan FK membawa gitar. Bone `Guitar` mengatur sudut di titik genggam.

| Varian | Parent bone Guitar | Posisi yang diperiksa |
| --- | --- | --- |
| Rika dasar dan Seraphim | `Hand.R` | Gitar mengikuti tangan kanan. Pada Seraphim, periksa juga gaun pendek dan veil dari sisir ke bahu. |
| Ascendant | `Hand.L` | Gitar terangkat, tangan kanan di kerah. Pose asset `Rika \| Ascendant stance` tersedia di file. |
| Shoulder carry | `Hand.R` | Gitar di belakang bahu, senar dan pickup menghadap kamera. Tersedia action `Rika \| Shoulder carry`. |
| Bridal turntable | `Hand.R` | Action rig `Rika \| planted shoulder carry idle` dan action orbit `Rika \| seamless camera orbit`. |

Delapan kontrol `Hem` mengatur kelonggaran rok di sekitar kaki. Gunakan `Scarf.L`, `Scarf.R`, dan kontrol ujungnya untuk mengikuti kerah. Untuk menguji rantai Ascendant, gerakkan lengan serta torso dalam beberapa pose. Hook menempatkan titik jalur, lalu Geometry Nodes menyebar mata rantai berselang arah. Pastikan kait tetap bertemu dan seluruh lengkung melewati belakang tubuh. [Catatan posing asli](catatan-blender.md) · [Rantai belakang](../assets/Rika/Seraphim/Ascendant/Rika%20-%20Rear%20chains.png)

## Memeriksa masalah yang berulang

| Yang terlihat | Tindakan dan bukti yang perlu dilihat |
| --- | --- |
| Genggaman tampak seram, terlepas, atau menembus gitar | Pakai bantalan empat jari dan ibu jari pendek di sisi berlawanan. Dua garis lipatan cukup untuk grip Rika. Pada Vesper X, perubahan bentuk grip menurunkan mesh dari 796 ke 160 segitiga. Periksa dua sisi leher gitar, lalu tekuk siku untuk mengecek pertemuan manset dan telapak. [Grip di bahu](../assets/Rika/Seraphim/Ascendant/Rika%20-%20Shoulder%20carry%20grip.png) · [Grip di atas kepala](../assets/Rika/Seraphim/Ascendant/Rika%20-%20Grip%20detail.png) |
| Tangan tampak bengkok saat gitar di bahu | Sejajarkan siku, lengan bawah, pergelangan, dan telapak dari sudut keluhan. Jaga manset cukup pendek agar pergelangan terlihat. Sesudah merotasi gitar, bandingkan muka bersenar dari kamera utama. [Profil pergelangan](../assets/Rika/Seraphim/Ascendant/Rika%20-%20Shoulder%20carry%20wrist%20profile.png) |
| Kaki tampak melangkah padahal karakter sedang diam | Periksa profil untuk posisi kaki di bawah pinggul. Pada turntable, cek tumit dan ujung sepatu terhadap lantai, lalu bandingkan posisi telapak sepanjang putaran. Pose still shoulder carry punya satu tumit terangkat. [Video kaki menapak](../assets/Rika/Seraphim/Ascendant/Turntable/Rika%20-%20Bridal%20turntable.mp4) · [Profil pose Ascendant](../assets/Rika/Seraphim/Ascendant/Rika%20-%20Side%20stance.png) |
| Rantai atau gaun terlihat rapi dari depan saja | Lihat belakang dan samping pada pose utama serta satu variasi lengan. Periksa jarak rantai ke rok, klip di kait, ujung prop ke lantai, dan kelim ke kaki. [Tampak belakang shoulder carry](../assets/Rika/Seraphim/Ascendant/Rika%20-%20Shoulder%20carry%20rear.png) |

## Turntable yang dapat diulang

Pilih scene `Rika | Ascendant` di file Bridal turntable dan kamera `Turntable | portrait camera`. Contoh proyek memakai 768 × 744, frame 1–157 pada 30 fps, durasi sekitar 5,23 detik dan tanpa audio. Biarkan kamera mengorbit saat kedua kaki tetap pada lantai. Untuk perubahan durasi, pertahankan jarak sudut per frame melintasi sambungan. Frame pembuka yang diekspor dua kali akan menimbulkan jeda.

Putar MP4 hasil ekspor setidaknya dua kali. Bandingkan langkah gerak terakhir → pertama dengan dua frame berurutan di tengah. Perhatikan telapak, ujung bilah, helai rambut, rantai, dan ruang kosong di tepi gambar. [Scene turntable](../assets/Rika/Seraphim/Ascendant/Turntable/Rika%20-%20Bridal%20turntable.blend) · [Video pembanding](../assets/Rika/Seraphim/Ascendant/Turntable/Rika%20-%20Bridal%20turntable.mp4)
