# VoxCPM2 Colab

Notebook Google Colab **tidak resmi** dengan antarmuka web Gradio untuk
[VoxCPM2](https://huggingface.co/openbmb/VoxCPM2), model text-to-speech
open-source dari OpenBMB.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/freyzamarshall02/VoxCPM2-Colab/blob/main/ColabVoxCPM.ipynb)

## Fitur
- Voice Design: buat suara dari deskripsi teks, mis. `(A young woman, gentle voice)Halo!`
- Controllable Cloning: tiru warna suara dari klip referensi, gaya bisa diatur
- Ultimate Cloning: referensi + transkrip untuk kemiripan maksimal
- Auto-transcribe audio referensi dengan Whisper (mendukung bahasa Indonesia)
- Model diunduh otomatis saat Submit pertama, dengan progress bar
- Progress bar generate, log lengkap, dan link publik `gradio.live`

## Cara pakai
1. Klik tombol **Open In Colab** di atas.
2. Runtime → Change runtime type → pilih **GPU** (T4 cukup, ~8 GB VRAM).
3. Jalankan sel, lalu buka link `https://xxxx.gradio.live` yang muncul di log.
4. Isi teks (opsional: upload audio referensi), lalu klik **Submit**.

## Tips
- Audio referensi: 5 sampai 30 detik, satu pembicara, bersih dari noise.
- Gaya/emosi: tulis deskripsi dalam kurung di awal teks,
  mis. `(angry, fast-paced)Teks yang diucapkan`.
- Kosongkan kolom transkrip untuk Controllable Cloning.
- Hasil bisa berbeda tiap percobaan, coba generate 1 sampai 3 kali.

## Catatan
- Link `gradio.live` bersifat sementara dan mati saat sel dihentikan.
- Di GPU T4 generate bisa lebih lambat dari angka resmi (RTX 4090).

## Penggunaan yang bertanggung jawab
Dilarang memakai proyek ini untuk meniru orang lain tanpa izin, penipuan,
atau disinformasi. Beri label pada konten hasil AI.

## Kredit
- [VoxCPM / VoxCPM2](https://github.com/OpenBMB/VoxCPM) oleh OpenBMB (Apache-2.0)
- [Gradio](https://github.com/gradio-app/gradio)
- [Whisper](https://huggingface.co/openai/whisper-large-v3-turbo) oleh OpenAI

Repo ini tidak berafiliasi dengan OpenBMB atau ModelBest.
Model dan bobot tunduk pada lisensi aslinya.
