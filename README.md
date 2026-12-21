# Hava Kalitesi Tahmini

Kirletici ölçümlerinden günün hava kalitesi kategorisini (İyi → Tehlikeli, 6 sınıf) tahmin eden bir sınıflandırma çalışması. Random Forest, XGBoost ve MLP iki farklı veri setinde karşılaştırıldı.

**Furkan Danışık (241230024)**, Konya Teknik Üniversitesi, Uygulamalı Yapay Zeka dersi, bireysel proje

## Veri setleri

| | Veri seti | Satır | Girdiler | Bölme |
|---|---|---|---|---|
| **D1** | [Air Quality Data in India (2015–2020)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india): `city_day.csv` | 24.850 gün (26 şehir) | 11 kirletici, şehir, ay | Tarihe göre: eğitim 2015-01-01 → 2019-12-05 (19.860), test 2019-12-06 → 2020-07-01 (4.990) |
| **D2** | [Global Air Pollution Dataset](https://www.kaggle.com/datasets/hasibalmuzdadid/global-air-pollution-dataset): `global_air_pollution_dataset.csv` | 23.463 şehir | CO, ozon, NO2, PM2.5 alt-indeksleri | Tabakalı %80 / %20 (18.770 / 4.693) |

AQI değeri hedefi doğrudan belirlediği için hiçbir modelde girdi olarak kullanılmadı.

D2'de kategori, alt-indekslerin en büyüğünden neredeyse birebir hesaplanabiliyor. Bu yüzden iki senaryo var:
- **D2-A:** Dört alt-indeksin hepsi girdi.
- **D2-B:** PM2.5 yok (sensör arızası senaryosu). Modellerin asıl karşılaştırması burada.

## Yöntem

1. **Ön işleme:** Hatalı ölçümler (CO = 0, PM2.5 > PM10 vb.) eksik sayıldı. D1'deki eksikler şehir medyanıyla dolduruldu. MLP için log dönüşümü ve standartlaştırma uygulandı. Bütün bu adımlar yalnızca eğitim verisinden öğrenildi.
2. **Çapraz doğrulama:** D1'de tarihe göre 5 kat (geçmişle eğit, sonraki dönemde doğrula), D2'de tabakalı 5 kat.
3. **Sınıf dengesizliği:** Dengeleme yok, sınıf ağırlığı ve SMOTE karşılaştırıldı. Her model ve veri için en iyisi seçildi.
4. **Hiperparametre araması:** Her model için temel ayara ek olarak 10 rastgele ayar denendi; ölçüt makro F1.
5. **Final test:** Seçilen ayarlarla tüm eğitim verisi kullanıldı ve test seti yalnızca bir kez ölçüldü.

**Metrikler:** doğruluk, makro F1, dengeli doğruluk, MCC, karışıklık matrisi.

**Referanslar:** her zaman en sık sınıfı tahmin eden model (çoğunluk sınıfı) ve D2 için model kullanmayan *maksimum kuralı* (en büyük alt-indeksi sınıf sınırlarına göre kategoriye çevirir).

## Sonuçlar (test seti, makro F1)

| | Random Forest | XGBoost | MLP | Çoğunluk sınıfı | Maksimum kuralı |
|---|---|---|---|---|---|
| **D1** | **0,788** | 0,785 | 0,705 | 0,085 | – |
| **D2-A** | 0,989 | 0,989 | 0,972 | 0,099 | **0,993** |
| **D2-B** | 0,450 | **0,452** | 0,390 | 0,099 | 0,281 |

- **D1:** Random Forest ve XGBoost pratikte eşit, MLP geride.
- **D2-A:** Modeller maksimum kuralını geçemiyor. Literatürde bu veri seti için bildirilen %99 civarı doğruluklar, öğrenme olmadan da elde ediliyor.
- **D2-B:** PM2.5 olmadan başarı belirgin biçimde düşüyor. "Tehlikeli" günlerin yalnızca %3'ü bulunabiliyor.
- **Kısıt:** D1'de en önemli özellik "Şehir: Ahmedabad". Model kirleticilerin yanında şehir kimliğini de öğreniyor; bu şehirde CO ölçümleri de şüpheli.

Ayrıntılı sonuçlar `sonuclar/` klasöründe, grafikler `sonuclar/grafikler/` klasöründe.

## Klasör yapısı

```
hava_kalitesi.ipynb        Bütün çalışma (analiz, ön işleme, modeller, final test, grafikler)
city_day.csv               D1 ham verisi
global_air_pollution_dataset.csv   D2 ham verisi
requirements.txt           Kütüphane sürümleri
sonuclar/                  Çapraz doğrulama, arama ve test sonuçları (CSV / JSON)
sonuclar/grafikler/        Model karşılaştırma, karışıklık matrisleri, kayıp eğrileri, özellik önemi
islenmis_veri/             Notebook çalışınca oluşur (repoda yok)
```

## Çalıştırma

Python 3.14 ile denendi.

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows (macOS / Linux: source .venv/bin/activate)
pip install -r requirements.txt
pip install ipykernel          # notebook'u VS Code / Jupyter'de çalıştırmak için
```

Sonra `hava_kalitesi.ipynb` dosyasını açıp `.venv` çekirdeğini seçin ve bütün hücreleri sırayla çalıştırın. Tam çalıştırma 16 çekirdekli bir bilgisayarda yaklaşık 25 dakika sürüyor; en uzun kısım hiperparametre araması. Bütün rastgele işlemlerde `random_state=42` kullanıldığı için sonuçlar her çalıştırmada aynı çıkar. Çekirdek sayısı farklı bir bilgisayarda XGBoost sonuçları üçüncü basamakta küçük farklar gösterebilir.
