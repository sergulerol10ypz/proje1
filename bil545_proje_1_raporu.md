# BIL545 Veri Madenciliği — Proje 1 Raporu
## 2025 Türkiye VIIRS Uydu Verisi Üzerinde FP-Growth ile Birliktelik Kuralı Analizi

---

## 1. Proje Özeti ve Amaç
Bu çalışmanın amacı, NASA FIRMS kapsamında **VIIRS S-NPP** uydusu tarafından **2025 yılı boyunca Türkiye sınırları içerisinde** tespit edilen termal anomali ve aktif yangın verileri (`viirs-snpp_2025_Turkey.csv`) üzerinde **FP-Growth** algoritması kullanarak anlamlı birliktelik kuralları çıkarmaktır. Analiz kapsamında; mevsimsellik, gece/gündüz zaman dilimi, ölçüm güven düzeyi, yangın ışıma gücü ($FRP$) ve parlaklık sıcaklıkları ($bright\_ti4$, $bright\_ti5$) arasındaki gizli ilişkiler **destek (support)**, **güven (confidence)** ve **kaldıraç (lift)** metrikleriyle değerlendirilmiştir.

---

## 2. Çalışma Ortamı ve Ham Veri Yönetimi
* **Geliştirme Ortamı:** Google Colab (Python 3)
* **Temel Kütüphaneler:** `pandas`, `numpy`, `mlxtend==0.25.0`
* **Veri Seti Boyutu:** `39.421` satır ve `15` sütun (`2025-01-01` – `2025-12-31`).
* **Eksik Değer Kontrolü:** Veri setinin tamamında eksik (`NaN`) hücre bulunmamaktadır (`0` eksik değer).
* **Ham Veri Koruması:** Veri bütünlüğünü korumak ve geri dönüşümlü çalışabilmek amacıyla ham veri `df_raw = pd.read_csv("viirs-snpp_2025_Turkey.csv")` komutuyla bellekte sabit tutulmuş, tüm ön işleme ve ayrıklaştırma adımları `df = df_raw.copy()` kopyası üzerinde yürütülmüştür.

---

## 3. Keşifsel Analiz, `nunique()` İncelemesi ve Ayrıklaştırma (`pd.cut`) Gerekçesi

### 3.1. Ham Veri Üzerinde `nunique()` İncelemesi
FP-Growth algoritması ayrık (kategorik/ikili) öğe kümeleri üzerinde çalıştığından, ön işleme öncesinde tüm sütunların benzersiz değer sayıları (`nunique()`) incelenmiştir:

| Değişken | Veri Tipi | `nunique()` | Değerlendirme ve İşlem Kararı |
| :--- | :--- | :---: | :--- |
| `satellite` | Kategorik | 1 | Sabit değer (`N`), ayırt edici bilgi taşımadığı için çıkarıldı. |
| `instrument` | Kategorik | 1 | Sabit değer (`VIIRS`), ayırt edici bilgi taşımadığı için çıkarıldı. |
| `version` | Sayısal/Kategorik | 1 | Sabit değer (`2`), ayırt edici bilgi taşımadığı için çıkarıldı. |
| `daynight` | Kategorik | 2 | `Gunduz` (`D`: 19.332) ve `Gece` (`N`: 20.089) olarak etiketlendi. |
| `confidence` | Kategorik | 3 | `Dusuk_Guven` (`l`), `Normal_Guven` (`n`), `Yuksek_Guven` (`h`) olarak etiketlendi. |
| `type` | Kategorik | 3 | `Bitki_Ortusu_Yangini` (`0`), `Diger_Sabit_Kaynak` (`2`), `Deniz_Kiyisi` (`3`) olarak etiketlendi. |
| `acq_date` | Tarih | 365 | Ay bilgisi çekilerek 4 mevsim (`Kis`, `Ilkbahar`, `Yaz`, `Sonbahar`) türetildi. |
| `frp` | Sürekli Sayısal | 2.660+ | Seyrekliği önlemek amacıyla `pd.cut` ile 4 sınıfa ayrıklaştırıldı. |
| `bright_ti4` | Sürekli Sayısal | 4.500+ | Seyrekliği önlemek amacıyla `pd.cut` ile 4 sınıfa ayrıklaştırıldı. |
| `bright_ti5` | Sürekli Sayısal | 4.300+ | Seyrekliği önlemek amacıyla `pd.cut` ile 4 sınıfa ayrıklaştırıldı. |
| `scan` | Sürekli Sayısal | 45+ | Piksel tarama genişliği `pd.cut` ile 3 sınıfa ayrıklaştırıldı. |

### 3.2. Ayrıklaştırma (`pd.cut`) Yapısı ve Dönüşüm Sonrası `nunique()` Doğrulaması
Sürekli değişkenlerin doğrudan işlem öğesi olarak kullanılması veri seyrekliğine (sparsity) ve anlamlı kuralların kaybolmasına yol açacağından `pd.cut` fonksiyonu uygulanmıştır. Özellikle $FRP$ (Fire Radiative Power) değişkeninde `0.0` değerleri termal anomali tespit edilmesine rağmen hesaplanan yangın ışıma gücünün sıfır olduğu özel bir durumu temsil ettiği için ayrı bir **sıfır/yokluk sınıfı** (`FRP_Yokluk_Sifir`) oluşturulmuştur.

Dönüşüm sonrasında her kategorik sütunda `nunique()` ve eksik değer (`isna().sum()`) kontrolü yapılarak tüm kayıtların eksiksiz biçimde hedef sınıflara atandığı doğrulanmıştır:

* **`mevsim` (`nunique() = 4`):** `Yaz` (16.210 — %41,1), `Sonbahar` (12.604 — %32,0), `Ilkbahar` (5.605 — %14,2), `Kis` (5.002 — %12,7).
* **`zaman_dilimi` (`nunique() = 2`):** `Gece` (20.089 — %51,0), `Gunduz` (19.332 — %49,0).
* **`guven_duzeyi` (`nunique() = 3`):** `Normal_Guven` (32.783 — %83,2), `Yuksek_Guven` (4.036 — %10,2), `Dusuk_Guven` (2.602 — %6,6).
* **`kaynak_tipi` (`nunique() = 3`):** `Bitki_Ortusu_Yangini` (35.125 — %89,1), `Diger_Sabit_Kaynak` (4.273 — %10,8), `Deniz_Kiyisi` (23 — %0,1).
* **`frp_sinif` (`nunique() = 4`):**
  * `FRP_Yokluk_Sifir` ($frp = 0.0$): `27` kayıt (%0,07)
  * `FRP_Dusuk` ($0.0 < frp \le 2.7$): `19.697` kayıt (%50,0)
  * `FRP_Orta` ($2.7 < frp \le 10.0$): `13.718` kayıt (%34,8)
  * `FRP_Yuksek` ($frp > 10.0$): `5.979` kayıt (%15,2)
* **`ti4_sinif` (`nunique() = 4`):** `TI4_Dusuk` (9.857), `TI4_Orta` (9.867), `TI4_Yuksek` (9.828), `TI4_CokYuksek` (9.869).
* **`ti5_sinif` (`nunique() = 4`):** `TI5_Dusuk` (9.863), `TI5_Orta` (9.852), `TI5_Yuksek` (9.852), `TI5_CokYuksek` (9.854).
* **`scan_sinif` (`nunique() = 3`):** `Scan_Dar` (23.454), `Scan_Orta` (13.217), `Scan_Genis` (2.750).

---

## 4. FP-Growth Modeli ve Birliktelik Kuralları Analizi

### 4.1. Model Parametreleri
8 kategorik öznitelikten oluşan `39.421` işlem (transaction), `TransactionEncoder` ile ikili (boolean) matrise dönüştürülmüş ve `mlxtend==0.25.0` kütüphanesindeki `fpgrowth` fonksiyonu aşağıdaki eşik değerleriyle çalıştırılmıştır:
* **Minimum Destek (`min_support`):** `0.05` (en az ~1.971 gözlemde birlikte görülme koşulu)
* **Kural Seçim Ölçütü (`metric`):** `lift` (`min_threshold = 1.0`)

### 4.2. En Yüksek `lift` Değerine Sahip Öne Çıkan Kurallar

| Öncül (Antecedent) | Sonuç (Consequent) | Support | Confidence | Lift |
| :--- | :--- | :---: | :---: | :---: |
| `guven_duzeyi=Dusuk_Guven` | `ti5_sinif=TI5_CokYuksek` | 0.0604 | 0.9154 | **3.6620** |
| `frp_sinif=FRP_Yuksek` | `ti4_sinif=TI4_CokYuksek` | 0.1217 | 0.8021 | **3.2041** |
| `frp_sinif=FRP_Yuksek`, `zaman_dilimi=Gunduz` | `ti4_sinif=TI4_CokYuksek` | 0.0725 | 0.8712 | **3.4801** |
| `frp_sinif=FRP_Yuksek` | `ti5_sinif=TI5_CokYuksek` | 0.1007 | 0.6637 | **2.6550** |
| `zaman_dilimi=Gece`, `ti4_sinif=TI4_Dusuk` | `frp_sinif=FRP_Dusuk` | 0.1842 | 0.8315 | **1.6641** |
| `mevsim=Yaz`, `kaynak_tipi=Bitki_Ortusu_Yangini` | `guven_duzeyi=Normal_Guven` | 0.3085 | 0.8410 | **1.0113** |

### 4.3. Bulguların Alan Bilgisinin Işığında Yorumlanması
1. **Yüksek Işıma Gücü ($FRP$) ve Termal Kanal Parlaklığı İlişkisi:** `frp_sinif=FRP_Yuksek` $\Rightarrow$ `ti4_sinif=TI4_CokYuksek` kuralında **lift = 3,2041** ve **confidence = 0,8021** elde edilmiştir. Fiziksel olarak aktif ve şiddetli yanma olaylarında orta kızılötesi bant ($I4$, $3.74\,\mu m$) parlaklık sıcaklığının yükselmesi beklenen bir durumdur; gündüz saatleri eklendiğinde güven oranı **%87,12** düzeyine çıkmaktadır.
2. **Düşük Güven Etiketi ve Yüksek $TI5$ Parlaklığı:** `guven_duzeyi=Dusuk_Guven` $\Rightarrow$ `ti5_sinif=TI5_CokYuksek` kuralının **lift = 3,6620** ve **confidence = 0,9154** değerine ulaşması, yüzey sıcaklığının çok yüksek olduğu gündüz/sıcak zemin koşullarında arka plan termal gürültüsünün arttığını ve VIIRS algoritmasının bu kayıtları daha ihtiyatlı (`Dusuk_Guven`) etiketlediğini göstermektedir.
3. **Gece Kayıtlarında Düşük Enerjili Anomaliler:** Gece saatlerinde (`Gece`) düşük $TI4$ parlaklık sıcaklığına sahip kayıtların **%83,15** olasılıkla `FRP_Dusuk` sınıfında yer alması (`lift = 1,6641`), gece soğuyan arka plan nedeniyle küçük ölçekli veya sönümlenmekte olan ısı kaynaklarının bile uydu sensörü tarafından yakalanabildiğini ortaya koymaktadır.
4. **Sıfır/Yokluk (`FRP_Yokluk_Sifir`) Kategorisinin Değerlendirilmesi:** Veri setinde $frp = 0.0$ değerine sahip `27` kayıt (`%0,068` destek) bulunmaktadır. Bu sınıf `min_support = 0.05` eşiğinin altında kaldığı için sık öğe kümelerine dahil olmamıştır; ancak ayrı bir kategori olarak korunması sayesinde, termal parlaklık eşiği aşılsa dahi radyatif enerji hesabı sıfır çıkan sınır/zayıf sinyallerin yüksek enerjili yangın sınıflarını kirletmesi engellenmiştir.

---

## 5. Proje Klasör Yapısı ve Teslimatlar (`proje1/`)

```text
proje1/
├── viirs-snpp_2025_Turkey.csv      # Ham veri seti (39.421 satır, 15 sütun)
├── bil545_proje1_fpgrowth.ipynb    # Google Colab analiz ve FP-Growth kodu
└── README.md                       # Proje analiz raporu
```

* **Sunum Videosu (Google Drive):** `[Google Drive Paylaşım Bağlantısını Buraya Ekleyin]`