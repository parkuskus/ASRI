# Prompt video 00:30–00:48 — target pengguna ASRI

**Aset yang harus diunggah bersama prompt:**

- `target/student.png` → mahasiswa
- `target/office-worker.webp` → pekerja penuh waktu
- `target/caregiver.webp` → pengurus keluarga

**Catatan aset:** `student.png` menggantikan gambar mahasiswa lama yang bertanda air. Gambar pengurus keluarga menampilkan seseorang mendampingi pengguna kursi roda; perlakukan itu sebagai **salah satu contoh** peran pengurus keluarga, bukan gambaran semua keluarga.

**Narasi terpisah (00:30–00:48):**

> “ASRI bisa membantu mahasiswa menyesuaikan waktu berobat dengan kuliah dan tugas, pekerja penuh waktu mencari jadwal di sela jam kerja, serta pengurus keluarga menyiapkan kunjungan dan informasi kesehatan beberapa anggota keluarga.”

## Prompt siap salin

```text
Create an 18-second premium UI/UX showcase sequence for three ASRI user groups, using ONLY the three uploaded character images. Horizontal 16:9, 1920×1080, 30 fps, pure white #FFFFFF background throughout. No logo, mascot, app mockup, invented screen, photographs, video footage, extra characters, or decorative scenery.

Show one user group at a time in the same carefully aligned layout: its original 3D character artwork large on the LEFT, with the headline and one short explanatory sentence on the RIGHT. Preserve each supplied image's recognizable shape, colors, and proportions. Do not redraw, modify, or animate limbs/faces. Do not imply that the caregiver image represents every type of family caregiver.

Typography: Poppins throughout. Headline Poppins SemiBold, approximately 72 px at 1920×1080, navy #213551. Supporting line Poppins Regular, approximately 34 px, muted navy #47586E. Keep all text within generous safe margins. Use teal #08756E / #168B83 only for subtle labels, small lines and UI accents; maintain strong contrast against white.

Timeline and EXACT Indonesian on-screen copy:
00:00–00:06  LEFT: student image
                RIGHT headline: "Mahasiswa"
                RIGHT supporting line: "Atur waktu berobat di sela kuliah dan tugas."
00:06–00:12  LEFT: office-worker image
                RIGHT headline: "Pekerja penuh waktu"
                RIGHT supporting line: "Cari jadwal yang sesuai dengan jam kerja."
00:12–00:18  LEFT: caregiver image
                RIGHT headline: "Pengurus keluarga"
                RIGHT supporting line: "Siapkan kunjungan dan informasi kesehatan keluarga."

Entrance for each user group: the image and text appear together as a polished UI pop-in — a subtle 3% scale-up from 97% plus opacity fade, and a small 20 px upward settle over approximately 0.35 seconds. No elastic bounce, spin, or dramatic zoom. On exit, reverse the same direction briefly, then introduce the next group in the identical layout. One group fully exits before the next takes its place.

Persistent motion WHILE each group remains visible: a very faint technical alignment grid or thin teal contour lines near the image, a small moving teal accent along a short horizontal rule under the headline, and a restrained slow pulse on a tiny circular marker. This motion should repeat quietly without moving the character or the text itself; it conveys a futuristic product-design showcase, not a sci-fi HUD. Keep the center of attention on the person and the readable words. The white background must remain white, not gray or gradient. Avoid flashing, flicker, dense particles, floating cards, neon and glassmorphism.

Synchronize the changes of group with the separately recorded narration. Hold each finished layout for several seconds so it can be read, and leave the last group visible briefly before the next section. Visual only; no generated speech, music, sound effects or lip movement. If exact Poppins lettering cannot be rendered reliably, output the clean image-and-motion layers without text and add the three text pairs in the editor afterward.
```

**Penyuntingan final:** tambahkan *voice-over* terpisah; jika memakai subtitel penuh, posisikan di bagian bawah agar tidak menimpa teks di kanan. Pastikan hak pakai ketiga aset sebelum diunggah.
