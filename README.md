# Dashboard Monitoring Transaksi

Dashboard monitoring transaksi Dummy Transaksi (1.000 baris, 1-31 Januari 2026) dibuat dengan Python dan Streamlit. Tampilan tema gelap, peta Google Maps, filter Regional, dan pilihan periode sebulan penuh atau rentang tanggal.

## Fitur

- 4 kartu KPI dan 1 kartu ringkasan status
- Grafik tren harian (2 garis) dan 7 grafik
- 2 peta Google Maps (per provinsi dan per kota) dengan gradasi hijau ke merah berdasarkan jumlah transaksi gagal
- Filter Regional (Jawa, Sumatera, Kalimantan, Sulawesi, Bali dan Nusa Tenggara)
- Pilihan periode: sebulan penuh atau rentang tanggal tertentu
- Upload file CSV atau Excel baru dan unduh hasil filter sebagai CSV

## Cara menjalankan

1. Buat virtual environment: `py -m venv .venv`
2. Aktifkan: `.venv\Scripts\activate`
3. Instal library: `pip install -r requirements.txt`
4. Jalankan: `streamlit run app.py`
5. Buka http://localhost:8501 di browser

## File

- `app.py`: program dashboard
- `peta.py`: fungsi pembuat peta (Folium, ubin Google Maps)
- `dummy_transaksi.csv`: data transaksi
- `indonesia.geojson`: batas 34 provinsi di Indonesia
- `logo-undira.jpg`: logo Universitas Dian Nusantara

Dibuat untuk Tugas Project Besar, Grafik dan Visualisasi Data (H555K), Universitas Dian Nusantara.
