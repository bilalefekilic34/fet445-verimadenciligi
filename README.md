# Ağ Trafiğinde Saldırı Tespiti (CIC-IDS2017)

**Data Kartalları · FET445 Veri Madenciliği**

**Sunum video linki:** https://www.youtube.com/watch?v=55XUv4t0CRE

> **Araştırma sorusu:** Ağ akışı istatistiklerine bakarak hangi bağlantılar saldırı trafiği olarak sınıflandırılabilir?

Bu projede ağ akışlarını BENIGN (0) / Attack (1) olarak ayıran üç model kurup karşılaştırdık: Lojistik Regresyon, Random Forest ve LightGBM.

**Kısa cevap:** Modeller, örneğini daha önce gördükleri saldırıları paket içeriğine bakmadan çok yüksek başarıyla ayırıyor. Hiç görmedikleri saldırı türlerinde ise başarı belirgin şekilde düşüyor.

## Sonuçlar

Test kümesi: 504.194 akış, 85.036 saldırı (%16,9). Hedefimiz PR-AUC ≥ 0,95 ve F1 ≥ 0,94 idi; üç model de bu hedefi geçti.

| Model | PR-AUC | F1 | Precision | Recall | Yanlış alarm | Kaçan saldırı | Yeni saldırılarda F1* |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Lojistik Regresyon | 0,9851 | 0,9684 | 0,9657 | 0,9710 | 2.929 | 2.463 | 0,65 |
| Random Forest | 0,9999 | 0,9978 | 0,9970 | 0,9986 | 254 | 120 | 0,54 |
| **LightGBM (seçilen)** | 0,9999 | 0,9984 | 0,9981 | 0,9987 | 164 | 107 | 0,44 (0,21-0,54) |

\* Test kümesinden ayrı bir deney: eğitim bölümünde Pazartesi-Çarşamba ile eğitip Perşembe-Cuma'yı tahmin ettik (eşik 0,5). Random Forest 3, LightGBM 5 farklı tohumun ortalamasıdır; Lojistik Regresyon tek tohumla çalıştırıldı.

![Modellerin test skorları](grafikler/06_skorlar.png)

![Saldırı türüne göre yakalama oranı](grafikler/06_turler.png)

**Öne çıkan bulgular**

- Tekrar eden satırları silmeden bölseydik, testteki saldırıların %28,4'ü eğitimde de birebir bulunacaktı.
- Lojistik Regresyon'da en büyük kazanç model ayarından değil, ön işlemeden geldi: F1, StandardScaler ile 0,873 iken Quantile dönüşümüyle 0,965 oldu (60 bin satırlık örneklemde).
- F1'i 0,968 olan Lojistik Regresyon, web saldırılarını neredeyse hiç yakalayamadı.
- Bot trafiği en zor türlerden biri: testte Random Forest %89,2, LightGBM %80,8 yakaladı.

## Proje yapısı

```text
fet445-verimadenciligi/
├── README.md
├── ipynbler/                                      # Not defterleri
│   ├── bilal_efe_01_veri_hazirligi.ipynb
│   ├── yigit_ali_02_kesifsel_veri_analizi.ipynb
│   ├── bilal_efe_03_lojistik_regresyon.ipynb
│   ├── yigit_ali_04_random_forest.ipynb
│   ├── yusuf_05_lightgbm.ipynb
│   ├── yusuf_06_final_test.ipynb
│   └── 05_lightgbm.ipynb                          # LightGBM defterinin önceki sürümü
├── html_kopyalari/
│   └── DataKartallari_html/                       # 6 defterin tarayıcıda açılan kopyaları
└── grafikler/                                     # Grafikler; ön ek defter numarasıdır (01_ - 06_)
```

Kod çalıştırmadan incelemek için `html_kopyalari/DataKartallari_html/` içindeki dosyaları tarayıcıda açmak yeterli.

## Not defterleri

| Sıra | Defter | Ne yapıyor? | Ürettiği dosyalar |
| --- | --- | --- | --- |
| 1 | `bilal_efe_01_veri_hazirligi` | 8 CSV'yi birleştirir, temizler, eğitim/test olarak böler | `cicids2017_temiz.parquet` |
| 2 | `yigit_ali_02_kesifsel_veri_analizi` | Dağılım, korelasyon, PCA ve öznitelik seçimi (yalnızca eğitim verisi) | `secilen_oznitelikler.json` |
| 3 | `bilal_efe_03_lojistik_regresyon` | Ölçekleme karşılaştırması, ayar araması, katsayılar | `model_lojistik.joblib`, `sonuc_lojistik.json` |
| 4 | `yigit_ali_04_random_forest` | Ağaç sayısı ve derinlik, ayar araması, öznitelik önemi | `model_random_forest.joblib`, `sonuc_random_forest.json` |
| 5 | `yusuf_05_lightgbm` | Öğrenme hızı, ayar araması, SHAP, kaçan saldırılar | `model_lightgbm.joblib`, `sonuc_lightgbm.json` |
| 6 | `yusuf_06_final_test` | Test kümesinde üç modelin karşılaştırılması | `final_sonuclar.csv`, `final_turler.csv`, `final_tahminler.parquet`, `final_imza.json` |

Bu ara dosyalar, modeller ve ham veri klasörde yer almıyor; defterler çalıştırıldığında oluşur.

> `05_lightgbm.ipynb` önceki sürümdür ve geçici veriyle çalıştırılmıştır. Sonuçlar için `yusuf_05_lightgbm.ipynb` kullanılmalı. İki defter aynı adlı model ve sonuç dosyalarına yazar; eski sürümün sonuç dosyasında 6. defterin beklediği bazı alanlar yoktur.

## Veri

[CIC-IDS2017](https://www.unb.ca/cic/datasets/ids-2017.html) veri setinin `MachineLearningCSV.zip` dosyası kullanıldı.

| | Ham | Temiz |
| --- | --- | --- |
| Satır | 2.830.743 | 2.520.966 |
| Öznitelik | 78 | 63 |
| Saldırı oranı | %19,7 | %16,9 |

Temizlik adımları:

- 8 sabit ve 7 kopya sütun silindi.
- Tekrar eden satırlar (308.381) ve aynı değerlere farklı etiket verilmiş satırlar (7.020) bölmeden önce çıkarıldı. İki grup kısmen örtüşüyor.
- Sonsuz değerler ve negatif akış süreleri eksik sayıldı; modellerde medyanla dolduruldu.
- Veri, saldırı türüne göre tabakalanarak %80 eğitim (2.016.772) ve %20 test (504.194) olarak bölündü.
- Gün ve saldırı türü bilgisi modellere öznitelik olarak verilmedi.

## Nasıl çalıştırılır?

Defterler Python 3.13 ile çalıştırıldı. GPU gerekmiyor.

**1. Veriyi hazırlayın.** `MachineLearningCSV.zip` dosyasını indirip bir çalışma klasörüne koyun.

**2. Ortamı seçin.**

*Google Colab:* Drive'da `MyDrive/fet445/` klasörünü açıp zip dosyasını içine koyun. Defterler Drive'ı kendisi bağlar.

*Kendi bilgisayarınız:* Paketleri kurun ve çalışma klasörünü `FET445` ortam değişkeniyle gösterin (Linux/macOS):

```bash
pip install numpy pandas pyarrow matplotlib scipy scikit-learn lightgbm joblib jupyter
export FET445=/calisma/klasorunuzun/tam/yolu
jupyter notebook
```

`FET445` tanımlı değilse defterler, çalıştıkları dizindeki `fet445/` klasörünü kullanır.

**3. Defterleri 1'den 6'ya sırayla çalıştırın.** 3, 4 ve 5 numaralı defterler ilk defterin çıktısına, 4 numaralı defter ayrıca 2'nin öznitelik listesine, 6 numaralı defter de üç modele ihtiyaç duyar.

Bilmekte fayda var:

- Grafikler bu klasördeki `grafikler/` yerine çalışma klasörünün içindeki `grafikler/` klasörüne kaydedilir.
- 6 numaralı defter ilk çalışmada test tahminlerini ve modellerin imzasını kaydeder. Sonradan bir model değişirse bilerek hata verip durur; böylece test sonucuna bakıp model değiştirmenin önüne geçilir.
- Tüm eğitim verisiyle son eğitim 2 çekirdekli bir makinede Lojistik Regresyon için 135, Random Forest için 402, LightGBM için 87 saniye sürdü. Ayar aramaları ve çapraz doğrulama buna dahil değil.

## Yöntem

- **Ölçüt:** Her akışa "normal" diyen bir model bile testte %83 doğruluk aldığı için PR-AUC ve F1 esas alındı.
- **Ayar araması:** 200 bin satırlık alt örneklemde `RandomizedSearchCV`, 5 katlı çapraz doğrulama.
- **Karar eşiği:** Eğitim verisindeki katman dışı (OOF) tahminlerde F1'i en yüksek yapan değer: Lojistik Regresyon 0,435, Random Forest 0,693, LightGBM 0,851.
- **Test:** Test kümesi model ve eşik seçiminde kullanılmadı, yalnızca final karşılaştırmada açıldı.
- **Tekrarlanabilirlik:** Rastgelelik tohumu 42.

## Sınırlılıklar

- Veri 2017'de laboratuvarda üretildi ve her saldırı türü tek bir günde yapıldı. Gerçek ağlarda başarı daha düşük olabilir.
- Veri setinin etiketlerinde ve akış oluşturma adımında bilinen hatalar var (Engelen vd., 2021).
- Testte yalnızca 2 Heartbleed, 4 Sql Injection ve 7 Infiltration örneği var; bu türler için kesin bir sonuç çıkarılamaz.
- Yalnızca birebir aynı satırlar silindi. Çok benzer satırlar hem eğitimde hem testte bulunabilir.
- Random Forest ve LightGBM'in olasılıkları iyi kalibre değil; doğrudan yüzde olarak okunmamalı.

## Ekip: Data Kartalları

| Üye | Defterler |
| --- | --- |
| Bilal Efe KILIÇ | 1 - Veri hazırlığı, 3 - Lojistik Regresyon |
| Yiğit Ali ÇOLAKOĞLU | 2 - Keşifsel veri analizi, 4 - Random Forest |
| Muhammet Yusuf ÜNLÜ | 5 - LightGBM, 6 - Final test |

## Kaynaklar

1. I. Sharafaldin, A. H. Lashkari, A. A. Ghorbani, "Toward Generating a New Intrusion Detection Dataset and Intrusion Traffic Characterization", ICISSP, 2018.
2. G. Engelen, V. Rimmer, W. Joosen, "Troubleshooting an Intrusion Detection Dataset: the CICIDS2017 Case Study", IEEE SPW, 2021.
3. L. Breiman, "Random Forests", Machine Learning, 45(1), 2001.
4. G. Ke vd., "LightGBM: A Highly Efficient Gradient Boosting Decision Tree", NeurIPS, 2017.
