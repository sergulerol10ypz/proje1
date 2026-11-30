# proje1 proje1/README.md
ilk proje ödevim
# BIL545 - Proje 1: Orman Sıcak Nokta Verilerinde Birliktelik Analizi (B Seçeneği)

## 1. Sunum Videosu
* **Video Bağlantısı:** <img width="1477" height="620" alt="image" src="https://github.com/user-attachments/assets/b3a99d2f-3db5-4352-a094-3785eed901cf" />
Google Drive Sunum Videosu Bağlantısını Buraya Ekleyin]
* *Not: Bağlantı paylaşım ayarı "Bağlantıya sahip olan herkes görüntüleyebilir" olarak ayarlanmıştır.*

## 2. Veri Seti, Hedef ve Bölüm 1 Şüpheli Öznitelik Değerlendirmesi
* **Veri Yapısı ve Hedef:** Türkiye orman yangını sıcak nokta örüntülerini incelemek amacıyla kurgulanan veri setinde hedef değişken olarak yüksek yangın ışıma gücü durumu (`high_frp_hedef=HighFRP_Evet`) ele alınmıştır.
* **Ham Veri Koruması ve `nunique()` Kontrolü:** Tüm ayrıklaştırma ve dönüştürme işlemleri ham veri üzerine yazılmadan bir kopya üzerinde yürütülmüştür. Sütunların farklı değer sayıları `nunique()` ile izlenerek tek gruba düşen veya sabit kalan sütunlar kontrol edilmiştir.
* **Şüpheli / Yanıltıcı Öznitelikler:** Hedefin doğrudan türetildiği enerji sütunu (`frp`) kural üretiminde yanıltıcı etki üretmemesi için hariç tutulmuş; sıcaklık, nem, rüzgâr, yağış ve parlaklık (`bright_k`) değişkenlerinin ilişkisi Bölüm 1 değerlendirmesiyle birlikte ele alınmıştır.

## 3. Sayısal Ayrıklaştırma, Öznitelik Seçimi ve `mlxtend` Kurulumu
* **Sürüm ve Uyarı Yönetimi:** `fpgrowth` uyumu için `mlxtend==0.25.0` sabitlenmiş, `mlxtend` içe aktarımından sonra `jupyter_client` kaynaklı `DeprecationWarning` mesajları filtrelenmiştir.
* **Ayrıklaştırma Sınırları ve Gerekçeleri:**
  * Çoğunluğu `0` olan yağış sütununda (`rain_mm`), sıfır yığılması ve tek kategori oluşumunu önlemek için `0` değeri ayrı bir kategori (`YagisYok_0mm`) olarak ayrılmış ve sıfırdan büyük değerler kendi içinde bölünmüştür.
  * Sıcaklık, nem, rüzgâr ve parlaklık sütunları anlaşılır aralıklara ayrılarak one-hot (`get_dummies`) formatına dönüştürülmüştür.
* **Öznitelik Seçimi ve `max_len` Kullanımı:** Çok uzun kümelerin belleği şişirmesini önlemek için `max_len` sınırı uygulanmış ve yalnızca seçilen öznitelikler kullanılmıştır.

## 4. Birliktelik Kuralları (B Seçeneği) ve Bulgular
* **Hedefe Odaklı Güven ve Lift Hesabı:** Yalnızca sonucu hedef (`high_frp_hedef=HighFRP_Evet`) olan kurallar incelenmiş; sık kümelerin destek (`support`) değerlerinden güven (`confidence`) ve `lift` doğrudan hesaplanmıştır.
* **"Yokluk" Öğelerinin Etkisi:** Neredeyse her kayıtta görünen `"yokluk"` öğeleri (`YagisYok_0mm` gibi) sık kümelerde yer alsa da tek başına yüksek etki kanıtı olarak yorumlanmamış, diğer çevresel koşullarla birlikte değerlendirilmiştir.
* **Yüksek `lift` ve Şüpheli Öznitelik Tartışması:** `lift` değeri yüksek çıkan kurallara ve hedefle yakın ilişki taşıyan özniteliklere şüpheyle yaklaşılmış, uyarılar susturulmadan önce incelenmiştir.
* **Öne Çıkan Kural Örnekleri (Çıktınızla Doldurun):**
  * **Kural 1:** `[Öncül koşulları yazın]` => `high_frp_hedef=HighFRP_Evet` *(Destek: `[x.xx]`, Güven: `[x.xx]`, Lift: `[x.xx]`)* — `[Kısa yorum]`
  * **Kural 2:** `[Öncül koşulları yazın]` => `high_frp_hedef=HighFRP_Evet` *(Destek: `[x.xx]`, Güven: `[x.xx]`, Lift: `[x.xx]`)* — `[Kısa yorum]`
  * **Kural 3:** `[Öncül koşulları yazın]` => `high_frp_hedef=HighFRP_Evet` *(Destek: `[x.xx]`, Güven: `[x.xx]`, Lift: `[x.xx]`)* — `[Kısa yorum]`

## 5. Proje 2 İçin Notlar
* Ayrıklaştırılmış veri yapısı üzerinde Proje 2 adımlarına geçildiğinde gerekli güncellemeler Proje 2'nin ilgili bölümünde uygulanacaktır.
