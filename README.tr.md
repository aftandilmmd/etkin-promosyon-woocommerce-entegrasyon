# Etkin Promosyon Sync

[Etkin Promosyon](https://www.etkinpromosyon.com/) (Birikim Promosyon) toptan satış API'si için kusursuz WooCommerce entegrasyonu. Ürün kataloğunuzu içe aktarmadan günlük güncellemelere kadar her şeyi otomatikleştirin.

> **[Click here for English README](README.md)**

---

> **Bu özel mülkiyetli bir eklentidir.** Kaynak kodu bu repoda yer almamaktadır. Lisans satın almak veya demo talep etmek için lütfen [iletişime geçin](#lisans--i̇letişim).

---

## Neden Etkin Promosyon Sync?

Binlerce promosyon ürünü elle yönetmek yavaş, hataya açık ve maliyetlidir. Bu eklenti, WooCommerce mağazanızı Etkin Promosyon kataloğu ile mükemmel şekilde senkronize tutarak manuel işi ortadan kaldırır -- otomatik olarak.

## Özellikler

### Ürün Yönetimi

- Tam renk varyasyonu desteği ile **basit ve değişken ürün** aktarımı
- Ürün başına **6 adede kadar resim** -- öne çıkan görsel + galeri, otomatik indirme ve ekleme
- Ürün açıklamaları, SKU'lar, katalog sayfa numaraları ve tüm meta veriler WooCommerce alanlarına eşlenir
- Üst/alt ilişkili **hiyerarşik kategori senkronizasyonu** ve kategori küçük resimleri
- MD5 hash ile akıllı **değişiklik algılama** -- yalnızca güncellenen ürünler yeniden senkronize edilir

### Otomatik Senkronizasyon Motoru

- Esnek aralıklarla WP-Cron üzerinden **zamanlanmış senkronizasyon** (15 dk, 30 dk, saatlik, günde iki kez, günlük, haftalık)
- Ürünler, stok ve fiyatlar için **bağımsız zamanlamalar** -- stoku saatlik, tam ürün senkronizasyonunu günlük çalıştırın
- Her boyuttaki katalog için **akıllı toplu işleme** -- yapılandırılabilir parti boyutları (10--200 ürün) ile otomatik devam
- Sunucu aşırı yüklenmesini önleyen yerleşik **zaman limiti (50s)** ve **bellek koruması (%80 eşik)**
- Çalışan herhangi bir senkronizasyonu ilerleme kaybetmeden istediğiniz an **Duraklatın, Devam Ettirin veya Durdurun**

### Fiyat ve Stok Kontrolü

- **Gerçek zamanlı stok güncellemeleri** -- miktarlar ve stokta/stok dışı durumu doğrudan API'den senkronize edilir
- **Yapılandırılabilir fiyat kâr marjı** -- toptan fiyatların üzerine yüzde veya sabit tutar uygulayın
- Değişken ürünler için varyasyon düzeyinde stok ve fiyat takibi

### Yönetim Paneli

- Aktif senkronizasyon sırasında tüm WordPress admin sayfalarında görünen **canlı ilerleme çubuğu**
- **Senkronizasyon Durumu sayfası** -- son senkronizasyon zamanları, sonraki zamanlanmış çalışmalar, ilerleme takibi ve kontroller
- **Filtrelenebilir log görüntüleyici** -- önem derecesine (debug/info/warning/error) ve senkronizasyon tipine göre filtreleme, sayfalama ve tek tıkla temizlik
- Tam senkronizasyon, kategoriler, ürünler, stok veya fiyatlar için ayrı ayrı **tek tıkla manuel senkronizasyon** butonları
- Canlıya geçmeden önce API kimlik bilgilerini doğrulamak için **bağlantı testi**

### Geliştirici Dostu

- Paket içinde JSON verileri (~3.100 ürün, 75 kategori) ile **test modu** -- API erişimi olmadan geliştirme ve hata ayıklama
- **Çift katmanlı loglama** -- özel veritabanı tablosu + WooCommerce logger entegrasyonu
- Temiz **arayüz tabanlı API mimarisi** -- özel API uygulamaları için kolayca genişletilebilir
- **HPOS uyumlu** -- WooCommerce Yüksek Performanslı Sipariş Depolama ile çalışır
- **Türkçe çeviri** dahildir (tr_TR)

## Gereksinimler

| Gereksinim | Minimum |
|---|---|
| WordPress | 6.0+ |
| PHP | 7.4+ |
| WooCommerce | 7.0+ |

## Nasıl Çalışır?

```
Etkin Promosyon API ──> Eklenti ──> WooCommerce
     (toptan satış)      (senk.)     (mağazanız)
```

1. **Bağlantı** -- Ayarlar'da API kimlik bilgilerinizi girin ve bağlantıyı test edin
2. **Yapılandırma** -- Senkronizasyon zamanlamalarını, parti boyutlarını ve fiyat marjını ayarlayın
3. **Senkronizasyon** -- İlk tam senkronizasyonu çalıştırın veya zamanlayıcının halletmesini bekleyin
4. **İzleme** -- Senkronizasyon Durumu panosundan ilerlemeyi gerçek zamanlı takip edin

Eklenti, Etkin Promosyon API'sinden ürün verilerini, kategorileri, stok seviyelerini ve fiyatları çeker ve WooCommerce ürünlerine eşler. Birden fazla rengi olan ürünler otomatik olarak varyasyonlu değişken ürünler olarak oluşturulur. Resimler indirilerek medya kütüphanesine eklenir. Kategoriler tam hiyerarşileri ile oluşturulur.

## Ekran Görüntüleri

### Ayarlar Sayfası

![Ayarlar Sayfası](screenshots/settings.png)

### Senkronizasyon Durumu Panosu

![Senkronizasyon Durumu](screenshots/status.png)

## Mimari Genel Bakış

Eklenti modüler, sınıf tabanlı bir mimari ile inşa edilmiştir:

- **API Katmanı** -- Production ve test uygulamaları ile arayüz tabanlı tasarım
- **Senkronizasyon Motoru** -- Kategoriler, ürünler, stok, fiyatlar ve resimler için ayrı işleyiciler
- **Toplu İşlemci** -- Otomatik WP-Cron devamı ile kilit tabanlı eşzamanlılık kontrolü
- **Yönetici Arayüzü** -- AJAX destekli etkileşimlerle üç özel sayfa (Ayarlar, Senk. Durumu, Loglar)
- **Veritabanı** -- Senkronizasyon durumu takibi, loglama ve kategori eşlemesi için 3 özel tablo

## Lisans & İletişim

Bu eklenti **özel mülkiyetli yazılımdır**. Kaynak kodu herkese açık değildir.

**Lisans satın almak, demo talep etmek veya özel geliştirme hakkında bilgi almak için:**

- **Yazar:** Aftandil MMD
- **Website:** [pilyus.com](https://pilyus.com)

Tüm hakları saklıdır.

