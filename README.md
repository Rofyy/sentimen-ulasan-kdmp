# Aplikasi Analisis Sentimen KDMP

Dashboard analisis sentimen komentar TikTok mengenai program Koperasi Desa Merah Putih.

## Menjalankan secara lokal

1. Buat virtual environment.
2. Install dependensi:
   `pip install -r requirements.txt`
3. Jalankan aplikasi:
   `streamlit run app.py`

## Deploy ke Streamlit Community Cloud

- Repository: pilih repository GitHub yang berisi file-file project ini.
- Branch: `main`
- Main file path: `app.py`

Pastikan file `model_logreg_kdmp.joblib`, `hasil_label_sentimen_kdmp.csv`, dan
`hasil_prediksi_kdmp.csv` berada di direktori yang sama dengan `app.py`.
