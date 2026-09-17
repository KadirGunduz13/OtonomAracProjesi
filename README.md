# Otonom Araç Projesi - Sürücü Durum İzleme Sistemi 🚗💤

Bu proje, Raspberry Pi ve OpenCV kullanılarak geliştirilmiş gerçek zamanlı bir sürücü güvenlik sistemidir. Sistem, kamera aracılığıyla sürücünün yüzünü ve gözlerini analiz eder. Sürücünün uyuması veya başının düşmesi (mikro-uyku) durumunda hem donanımsal (Buzzer ve LED) hem de yazılımsal olarak uyarı vererek olası kazaların önüne geçmeyi hedefler.

*Bu proje, Gömülü Sistemler (Embedded Systems) dersi kapsamında donanım ve yazılım entegrasyonu projesi olarak geliştirilmiştir.*

## 🚀 Öne Çıkan Özellikler

* **Gerçek Zamanlı Yüz ve Göz Takibi:** OpenCV Haar Cascade modelleri kullanılarak optimize edilmiş takip sistemi. Performansı artırmak için gözler sadece yüzün üst yarısında aranır.
* **Çoklu Tehlike Algılama Senaryoları:**
  * **Boyun Düşmesi:** Yüz tamamen kadrajdan çıkarsa tehlike olarak algılanır.
  * **Uyku Hali (Göz Kapanması):** Yüz tespit edilip gözler kapalı kalırsa tehlike sayacı başlar.
* **Donanımsal Uyarı (GPIO Entegrasyonu):** Yorgunluk eşiği aşıldığında aktifleşen Sesli Alarm (Buzzer) ve Kırmızı LED bildirimleri.
* **Otonom Mod Simülasyonu:** Sürücü tepkisiz kaldığında ekranda görsel olarak "OTONOM MOD AKTİF" mesajı verilir.

## 🛠 Donanım Gereksinimleri ve Bağlantı Şeması

Bileşenlerin Raspberry Pi GPIO pinlerine (BCM modunda) aşağıdaki gibi bağlanması gerekmektedir:

| Bileşen | GPIO Pini (BCM) | Görevi / Durumu |
| :--- | :--- | :--- |
| **Kırmızı LED** | `GPIO 17` | **Tehlike:** Sürücü uyuduğunda yanar. |
| **Yeşil LED** | `GPIO 23` | **Normal:** Sistem aktif ve sürücü uyanıkken yanar. |
| **Aktif Buzzer** | `GPIO 25` | **Alarm:** Yorgunluk eşiği (`5` kare) aşıldığında öter. |
| **Kamera Modülü** | CSI Portu | `Picamera2` uyumlu Raspberry Pi Kamera Modülü. |

## 💻 Kurulum ve Çalıştırma

Proje **Python 3** ile geliştirilmiştir. Projeyi çalıştırmak için aşağıdaki adımları izleyin:

### 1. Repoyu Klonlayın
```bash
git clone [https://github.com/KadirGunduz13/OtonomAracProjesi.git](https://github.com/KadirGunduz13/OtonomAracProjesi.git)
cd OtonomAracProjesi
```

### 2. Gerekli Kütüphaneleri Yükleyin
```bash
sudo apt-get update
pip install opencv-python RPi.GPIO
```

### 3. Gerekli Model Dosyalarını (XML) İndirin

Uygulamanın görüntü işleme yapabilmesi için Haar Cascade model dosyalarına ihtiyacı vardır. Proje dizinindeyken aşağıdaki komutlarla bu dosyaları doğrudan OpenCV'nin resmi kaynağından indirebilirsiniz:

```bash
wget [https://raw.githubusercontent.com/opencv/opencv/master/data/haarcascades/haarcascade_frontalface_default.xml](https://raw.githubusercontent.com/opencv/opencv/master/data/haarcascades/haarcascade_frontalface_default.xml)
wget [https://raw.githubusercontent.com/opencv/opencv/master/data/haarcascades/haarcascade_eye.xml](https://raw.githubusercontent.com/opencv/opencv/master/data/haarcascades/haarcascade_eye.xml)
```

### 4. Uygulamayı Başlatın

Tüm indirmeler ve donanım bağlantıları tamamlandıktan sonra projeyi çalıştırın:

```bash
python app.py
```

Sistemi güvenli bir şekilde kapatmak ve GPIO pinlerini sıfırlamak için izleme penceresi üzerindeyken klavyeden q tuşuna basabilirsiniz.


#### 👨‍💻 Geliştirici

#### Kadir Gündüz - Yazılım Mühendisliği Öğrencisi
