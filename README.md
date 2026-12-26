# Veri Bilimi Ödevi

Python ile veri filtreleme, sıralama ve görselleştirme üzerine iki Jupyter Notebook çalışması.

**Kullanılan araçlar:** Python, pandas, NumPy, Matplotlib, seaborn, Jupyter

## 1. Veri filtreleme ve sıralama

[`Veri_filtreleme_sıralama_projesi.ipynb`](Veri_filtreleme_sıralama_projesi.ipynb) · Veri: [`country.csv`](country.csv) (227 ülke, 20 sütun)

- Ülkeleri nüfusa ve kişi başına GSYİH'ye göre sıralama
- Nüfusu 10 milyonun üzerindeki ülkeleri seçme (79 ülke)
- Kişi başına GSYİH'si 10.000 doların üzerindeki ülkeleri seçme (76 ülke)
- Okuryazarlık oranı en yüksek 5 ülke
- Nüfus yoğunluğu en yüksek 10 ülke

Dosyada ondalık sayılar virgülle yazıldığı için ilgili sütunlar önce sayıya çevrilir.

## 2. Veri görselleştirme

[`Veri_Görsellestirme_odevi.ipynb`](Veri_Görsellestirme_odevi.ipynb) · Veri: [`50_Startups.csv`](50_Startups.csv) (50 şirket)

| Grafik | Gözlem |
|---|---|
| Ar-Ge harcaması ve kâr (dağılım) | Çok güçlü pozitif ilişki (korelasyon 0,97) |
| Yönetim harcaması ve kâr (dağılım) | Zayıf ilişki (korelasyon 0,20) |
| Eyaletlere göre ortalama kâr (çubuk) | Florida ≈ 118.774 $, New York ≈ 113.756 $, California ≈ 103.905 $ |
| Harcama türlerinin dağılımı (kutu) | En geniş dağılım pazarlama harcamasında |

Korelasyon neden-sonuç göstermez; veri seti de yalnızca 50 şirketten oluşur.

## Çalıştırma

```bash
git clone https://github.com/nehir89/veri_bilimi_odevi.git
cd veri_bilimi_odevi
pip install -r requirements.txt
jupyter lab
```

Notebook'lar veri dosyalarını aynı klasörden okur.
