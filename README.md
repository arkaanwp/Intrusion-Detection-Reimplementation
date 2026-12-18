# Intrusion Detection pada Dataset NSL-KDD

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1SCuBXQjSMSpmil7T8PWLHTOm0yZdCMwa?usp=sharing)

Implementasi ulang notebook Kaggle [Understanding Intrusion Detection](https://www.kaggle.com/code/anirudh257/understanding-intrusion-detection) (anirudh257). Model mengklasifikasikan koneksi jaringan ke 5 kelas (normal, dos, probe, r2l, u2r) setelah seleksi fitur bertahap: standar deviasi, feature importance ensemble, dan korelasi.

## Hasil

| Model (tahap final, 19 fitur) | Akurasi |
| --- | --- |
| Extra Trees | 76,41% |
| Gradient Boosting | 75,80% |
| Random Forest | 75,56% |
| AdaBoost | 75,21% |
| MLP | 31,29% |

Recall kelas r2l dan u2r masih di bawah 2%. Pembahasan lengkap ada di [laporan](laporan/).

## Isi Repositori

- `intrusion_detection_reimplementasi.ipynb`: notebook implementasi
- `data/`: dataset NSL-KDD (`KDDTrain+.txt`, `KDDTest+.txt`)
- `laporan/`: laporan PDF

## Menjalankan

Buka lewat tombol Colab di atas, atau jalankan secara lokal:

```bash
pip install -r requirements.txt
jupyter notebook intrusion_detection_reimplementasi.ipynb
```

## Referensi

- anirudh257, [Understanding Intrusion Detection](https://www.kaggle.com/code/anirudh257/understanding-intrusion-detection)
- nidhirastogi, [Intrusion Detection](https://www.kaggle.com/code/nidhirastogi/intrusion-detection/data)
- Dataset: [NSL-KDD](https://github.com/defcom17/NSL_KDD)

---
Arkaan Wisnu Pratama (103112430118), S1 Teknik Informatika, Telkom University Purwokerto
