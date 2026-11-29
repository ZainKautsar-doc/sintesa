# Mekanisme Cara Kerja Deteksi Audio Hingga Assistant

## 1. Ringkasan Alur

Deteksi audio pada SINTESA berjalan melalui tahapan berikut:

```text
Pengguna mengunggah file audio atau merekam langsung via mikrofon
        ↓
(Khusus rekaman mikrofon) Browser mengonversi audio ke format .wav (16-bit PCM)
        ↓
Frontend menampilkan preview audio player dan tombol analisis
        ↓
Audio dikirim ke backend melalui HTTP (multipart/form-data)
        ↓
Backend memvalidasi ekstensi, ukuran file, dan membaca segmen audio
        ↓
Backend menjalankan analisis heuristik akustik & model AI Wav2Vec2
        ↓
Backend menggabungkan skor (fusi) untuk memprediksi ORISINIL atau DEEPFAKE
        ↓
Backend membuat visualisasi Mel-Spectrogram Frekuensi dan mengembalikan hasil
        ↓
Frontend menampilkan hasil dan meminta penjelasan ke Assistant
        ↓
Assistant menjelaskan hasil atau menampilkan pesan fallback
```

## 2. Pemilihan File dan Perekaman Langsung Audio

Pengguna dapat memilih file audio dari komputer (*drag-and-drop* atau tombol pilih dokumen) maupun merekam suara langsung melalui mikrofon pada halaman React.

Komponen yang bertugas:

- `frontend/src/components/MediaUploader.tsx`
- `frontend/src/App.tsx`

Format audio yang diterima:

- `.wav`
- `.mp3`
- `.ogg`
- `.flac`
- `.webm`

Batas ukuran maksimal secara default adalah **10 MB**.

### Mekanisme Rekam Suara Langsung (Mikrofon):
1. Browser meminta izin mikrofon via `navigator.mediaDevices.getUserMedia` dengan `echoCancellation: false`, `noiseSuppression: false`, dan `autoGainControl: false` agar karakter akustik suara asli tidak rusak oleh pemrosesan *denoising* browser.
2. Audio direkam menggunakan `MediaRecorder`.
3. Setelah rekaman dihentikan, `blob` audio didekode menggunakan `AudioContext.decodeAudioData()` lalu di-encode langsung di browser menjadi file **`rekaman-mikrofon.wav` (16-bit PCM)** melalui fungsi `encodeWav()` agar kompatibel penuh dengan pustaka pemrosesan audio di backend.
4. Frontend membuat preview pemutar audio menggunakan `URL.createObjectURL(file)`.

Setelah pengguna menekan tombol **Jalankan Analisis Forensik**, frontend memanggil `detectMedia('audio', file)` dan mengubah status menjadi `loading`.

## 3. Pengiriman Audio ke Backend

Fungsi pengiriman audio berada di:

- `frontend/src/services/api.ts`

Audio dikirim menggunakan `multipart/form-data` ke endpoint:

```text
POST http://localhost:8000/api/detect/audio
```

Isi permintaan berupa field bernama `file` yang berisi file audio unggahan atau hasil konversi `.wav` dari rekaman mikrofon.

## 4. Penerimaan, Validasi, dan Ekstraksi Segmen di Backend

Router yang menerima permintaan adalah:

- `backend/app/routers/detect.py`

Langkah yang dilakukan fungsi `detect_audio()`:

1. Backend membaca seluruh isi file dan memvalidasi ekstensi (`AUDIO_EXTENSIONS`) serta ukuran maksimal file.
2. File disimpan sementara menggunakan `tempfile.NamedTemporaryFile` agar dapat dibaca oleh `librosa`.
3. Fungsi `load_audio_segment()` pada `backend/app/services/audio_detector.py` memuat audio dalam mode mono dengan *sampling rate* asli (dibatasi maksimal **24.000 Hz** jika melebihi batas tersebut agar analisis *cut-off* frekuensi tinggi tetap akurat).
4. Jika durasi audio panjang, backend mengambil segmen maksimal **30 detik** di sekitar puncak amplitudo (`argmax(abs(y))`).
5. Jika durasi audio kurang dari 1 detik (`len(y) < sr`), backend mengembalikan error validasi.
6. File sementara selalu dihapus pada blok `finally` setelah pemrosesan selesai.

## 5. Pemuatan Model AI

Detektor audio berada di:

- `backend/app/services/audio_detector.py`

Model yang digunakan secara default adalah:

```text
MelodyMachine/Deepfake-audio-detection-V2
```

Model dipilih melalui variabel `AUDIO_MODEL_ID` pada `backend/app/config.py`.

Pada permintaan pertama, `AudioDetector.load()` membuat pipeline Hugging Face bertipe `audio-classification` dengan *thread lock* agar aman dari pemuatan ganda.

Backend memilih perangkat secara otomatis:

- GPU CUDA jika tersedia (`device=0`).
- CPU jika GPU CUDA tidak tersedia (`device=-1`).

Setelah berhasil dimuat, objek *classifier* disimpan pada instance detektor agar permintaan berikutnya tidak perlu mengunduh atau memuat ulang model dari awal.

## 6. Proses Prediksi Audio (Heuristik Akustik + Neural Network)

Proses prediksi pada `AudioDetector.predict()` menggabungkan dua pendekatan:

### A. Analisis Forensik Akustik Heuristik (`analyze_acoustic_heuristics`)
Dilakukan pada *sampling rate* asli (hingga 24 kHz) untuk mendeteksi ciri khas *Text-to-Speech* (TTS) atau *neural vocoder*:
1. **Keheningan Digital Ekstrem (*Zero Ambient Noise*):** Mendeteksi rasio frame dengan energi RMS mendekati nol mutlak (`< 0.0008` / `< 0.0001`).
2. **Cut-off Frekuensi Tinggi:** Pada `sr >= 20000`, memeriksa penurunan energi tajam di atas `10.5 kHz` (`drop_ratio < 0.08`); pada `sr` lebih rendah, memeriksa `spectral_rolloff` 85% di bawah `4800 Hz`.
3. **Variabilitas Intonasi (*Pitch Perturbation*):** Menggunakan `librosa.pyin` untuk mendeteksi transisi vokal yang terlalu mulus secara sintetis (`jitter_proxy < 0.035`).
4. **Spectral Flatness:** Mendeteksi segmen frekuensi sintetis terisolasi (`min_flatness < 1e-5`).

Jika akumulasi skor kecurigaan `confidence_boost >= 0.30`, flag `tts_suspect` bernilai `True`.

### B. Inferensi Model Neural Network (Wav2Vec2)
1. Sinyal audio di-*resample* ke **16.000 Hz** (`librosa.resample`) dan dinormalisasi amplitudonya (`y_16k / max(abs(y_16k))`).
2. Sinyal dikirim ke pipeline `audio-classification`.
3. Label keluaran model dinormalisasi oleh `normalize_label()` menjadi `ORISINIL` (mengandung `real`, `bonafide`, `authentic`, `original`, `label 0`) atau `DEEPFAKE` (mengandung `fake`, `deepfake`, `spoof`, `synthetic`, `label 1`).

### C. Fusi Skor & Keputusan Akhir
- Jika `tts_suspect` aktif dan `raw_fake_score >= 0.35`:
  `combined_fake = (0.80 * raw_fake_score) + (0.20 * min(1.0, boost))`
- Selain itu:
  `combined_fake = (0.90 * raw_fake_score) + (0.10 * min(1.0, boost))`
- Skor dijepit pada rentang `0.01` hingga `0.99`, dan probabilitas `ORISINIL = 1.0 - DEEPFAKE`.
- **Ambang batas klasifikasi:** Prediksi ditetapkan sebagai **`DEEPFAKE`** apabila probabilitas `DEEPFAKE >= 0.65`, dan **`ORISINIL`** jika di bawahnya (untuk mencegah *false-positive* pada rekaman mikrofon langsung).

## 7. Penentuan Tingkat Risiko

Tingkat risiko ditentukan oleh fungsi `risk_level()` berdasarkan kombinasi prediksi dan *confidence*:

| Prediksi | Confidence | Risiko |
|---|---:|---|
| DEEPFAKE | ≥ 80% | TINGGI |
| DEEPFAKE | < 80% | SEDANG |
| ORISINIL | ≥ 80% | RENDAH |
| ORISINIL | < 80% | PERLU VERIFIKASI |

## 8. Pembuatan Visualisasi Mel-Spectrogram

Setelah prediksi selesai, backend membuat visualisasi **Mel-Spectrogram Frekuensi** melalui `generate_spectrogram_base64()` pada `backend/app/services/audio_detector.py`:

1. Menghitung *Mel-Spectrogram* dengan `librosa.feature.melspectrogram(y=y, sr=sr, n_mels=128)`.
2. Mengonversi daya spektrum ke skala desibel (`librosa.power_to_db`).
3. Merender grafik spektrum menggunakan `matplotlib` (`cmap="magma"`, latar gelap `#020617`).
4. Menyimpan hasil grafik ke buffer PNG dan mengonversinya menjadi string `data:image/png;base64,...`.

Mel-Spectrogram membantu pengguna melihat distribusi energi frekuensi terhadap waktu (termasuk pola garis atau pemotongan frekuensi atas yang sering muncul pada audio sintetis).

## 9. Respons Hasil dari Backend

Backend mengembalikan objek respons JSON yang berisi:

- `media_type`: `"audio"`
- `filename`: nama file audio
- `prediction`: `"ORISINIL"` atau `"DEEPFAKE"`
- `confidence`: tingkat keyakinan prediksi
- `probabilities`: probabilitas `ORISINIL` dan `DEEPFAKE`
- `risk_level`: tingkat risiko (`TINGGI`, `SEDANG`, `RENDAH`, atau `PERLU VERIFIKASI`)
- `processing_time_ms`: durasi pemrosesan dalam milidetik
- `forensic_visual_base64`: gambar Mel-Spectrogram dalam format *base64*
- `forensic_visual_label`: `"Mel-Spectrogram Frekuensi"`

## 10. Penyajian Hasil pada Antarmuka

Komponen frontend yang menampilkan hasil:

- `frontend/src/components/DetectionResult.tsx`
- `frontend/src/components/SecurityChatbot.tsx`

Antarmuka menampilkan banner prediksi (`ORISINIL` / `DEEPFAKE`), *badge* tingkat risiko, persentase *confidence*, durasi inferensi, *progress bar* probabilitas kedua kelas, serta gambar **Mel-Spectrogram Frekuensi**.

## 11. Panggilan Assistant setelah Analisis

Begitu state `result` diperbarui, `SecurityChatbot` menjalankan `useEffect()` untuk memanggil API chat secara otomatis dengan pesan awal:

```text
Tolong jelaskan hasil deteksi ini dan apa yang harus saya lakukan.
```

Endpoint yang dipanggil:

```text
POST http://localhost:8000/api/chat
```

Frontend mengirim `detection_context` (`media_type`, `prediction`, `confidence`, `risk_level`) dan riwayat percakapan melalui `sendChat()` pada `frontend/src/services/api.ts`.

## 12. Pemrosesan & Output Assistant di Backend

Router `backend/app/routers/chat.py` meneruskan permintaan ke `backend/app/services/openrouter_service.py`:

1. Menyusun `SYSTEM_PROMPT` agar jawaban singkat dan padat (maksimal 60–80 kata dalam 2–3 poin penting).
2. Menyertakan konteks hasil deteksi audio (`media_type: audio`, `prediction`, `confidence`, `risk_level`).
3. Mengirim permintaan ke API OpenRouter menggunakan model utama dan daftar model *fallback* gratis (dengan *retry* otomatis jika terjadi antrean/HTTP `429`).
4. Jika seluruh layanan eksternal sedang antre atau API key belum diatur, backend mengembalikan ringkasan *local fallback* berdasarkan konteks deteksi agar hasil tetap informatif.

## 13. Catatan Penting

- Analisis AI bersifat probabilistik, bukan bukti mutlak.
- Kualitas mikrofon, kompresi file (`.mp3`/`.webm`), dan kebisingan ruangan dapat memengaruhi skor prediksi.
- Gunakan verifikasi silang (misalnya menghubungi pihak terkait lewat saluran resmi atau pertanyaan verifikasi personal) apabila audio berisiko tinggi atau dicurigai sebagai *voice cloning*.
