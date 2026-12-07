# Muse Skills ID — adaptasi skill untuk Muse

Tiga skill untuk Muse, diadaptasi dari proyek open-source yang sudah ada:
bedah video referensi shot-by-shot, bikin efek suara (SFX) dari perintah
kata-kata, dan sound design soundtrack video dari rekaman asli berlisensi.

Gratis. Skill-skill ini **bukan karya asli** — masing-masing adalah adaptasi
untuk Muse dari karya penulis upstream, dengan atribusi dan lisensi aslinya
tetap disertakan di tiap folder skill (lihat `ATRIBUSI.md`).

## Skill

| Skill | Yang dilakukan | Sumber (karya asli) | Lisensi |
| --- | --- | --- | --- |
| `rea-video` | Bedah video referensi shot-by-shot: rekaman / AI / 3D / kode, plus rencana remake | [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Apache-2.0 |
| `earshot` | SFX lewat perintah kata-kata biasa (foley, ambience, game, drum), tanpa model audio | [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) | MIT |
| `real-sound` | Soundtrack video dari rekaman asli berlisensi (bukan suara generate) | [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) (skill `real-sound`) | MIT |

## Cara instal di Muse

1. Salin folder skill yang mau dipakai ke direktori custom-skills Muse:

```bash
cp -r muse-skills-id/rea-video ~/workspace/custom-skills/
cp -r muse-skills-id/earshot ~/workspace/custom-skills/
cp -r muse-skills-id/real-sound ~/workspace/custom-skills/
```

2. Pasang CLI-nya masing-masing (skill hanya berisi instruksi; programnya
   dipasang terpisah dari repo upstream):

```bash
# rea-video — butuh ffmpeg, Python ≥ 3.10
pip install "rea-video[ocr] @ git+https://github.com/JuneYaooo/rea-video"

# earshot — tanpa model, tanpa GPU
pip install "earshot @ git+https://github.com/Leonxlnx/earshot"
# tambah [listen] bila butuh perintah mendengarkan (unduh model ~1,1 GB)
pip install "earshot[listen,mcp] @ git+https://github.com/Leonxlnx/earshot"
```

   `real-sound` memakai interpreter Python dari venv earshot yang sama
   (lihat "Catatan adaptasi Muse" di `real-sound/SKILL.md`).

3. Beri tahu Muse-mu bahwa skill baru sudah terpasang. Tidak ada langkah
   lain — tidak ada API key, tidak ada signup.

> Catatan: skill ini **belum** terpasang otomatis. Pemasangan ke
> `custom-skills` adalah langkah manual.

## Cara pakai singkat

- **rea-video:** beri Muse sebuah video referensi dan tanya bagaimana
  video itu dibuat, apakah AI atau rekaman, dan bagaimana cara
  mereplikanya. Muse yang bisa melihat gambar bertindak sebagai VLM.
  Tool hanya dukung `--lang zh|en` — pakai `--lang en`, lalu jawab
  dalam bahasa pengguna.
- **earshot:** minta suara dengan kata-kata biasa, mis.
  `earshot make "a soft knock on a wooden door"`. Satu suara sekali
  (`earshot make`), atau satu keluarga sekaligus (`earshot make --set`).
- **real-sound:** beri Muse videomu dan minta soundtrack: daftar cue
  dari gambar, sumber rekaman berlisensi, edit musik, mix, QA, dan mux.

## Atribusi dan lisensi — baca dulu

Ini repo adaptasi, bukan repo karya asli:

- `rea-video` © JuneYaooo, Apache License 2.0 — `rea-video/LICENSE`.
- `earshot` dan `real-sound` © Leon Lin, MIT License —
  `earshot/LICENSE` dan `real-sound/LICENSE`.
- Atribusi lengkap tiap skill ada di `ATRIBUSI.md` di foldernya
  masing-masing.
- Yang diubah dari karya asli hanya bagian "Catatan adaptasi Muse" di
  tiap `SKILL.md`. Isi metode, referensi, skrip, dan template tidak
  diubah. Repo ini tidak menyertakan CLI, venv, atau katalog suara
  dari repo upstream — semua itu dipasang terpisah dari sumber aslinya.

---

## English summary (short)

Three Muse skills adapted from existing open-source projects: rea-video
(reverse-engineer a reference video shot by shot, with a remake plan),
earshot (sound effects from plain words, no audio model), and real-sound
(video soundtracks from real licensed recordings). Each skill folder
carries its upstream attribution (`ATRIBUSI.md`) and original license
(Apache-2.0 for rea-video, MIT for earshot/real-sound). Only a short
"Muse adaptation notes" section was added to each `SKILL.md`; the
upstream method text is unchanged. CLIs are installed separately from
the upstream repos.
