# HaritalarListesi

iOS uygulaması - Konum tabanlı mekan listesi ve harita görüntüleme uygulaması.

## Özellikler

- 📍 **Konum Seçme**: Haritada uzun basarak (2 saniye) mekan konumu seçebilirsiniz
- 📝 **Mekan Kaydetme**: İsim ve not ile mekanları kaydedebilirsiniz
- 📋 **Mekan Listesi**: Kaydedilen tüm mekanları liste halinde görüntüleyebilirsiniz
- 🗺️ **Harita Görüntüleme**: Kaydedilen mekanları haritada görüntüleyebilirsiniz
- 🧭 **Yön Tarifi**: Kaydedilen mekanlara Apple Maps üzerinden yön tarifi alabilirsiniz

## Teknolojiler

- **Swift** - Programlama dili
- **UIKit** - Kullanıcı arayüzü
- **MapKit** - Harita görüntüleme
- **CoreLocation** - Konum servisleri
- **Core Data** - Veri saklama

## Proje Yapısı

### View Controllers

- **ListViewController**: Mekanların listelendiği ana ekran
  - TableView ile mekan listesi gösterimi
  - + butonu ile yeni mekan ekleme
  - Listeden mekan seçerek detay görüntüleme

- **MapsViewController**: Harita ve mekan detay ekranı
  - MapKit ile harita görüntüleme
  - Uzun basma ile konum seçme
  - İsim ve not girişi
  - Mekan kaydetme
  - Yön tarifi özelliği

### Core Data

- **Mekan Entity**: 
  - `id` (UUID) - Benzersiz kimlik
  - `isim` (String) - Mekan adı
  - `not` (String) - Mekan notu
  - `latitude` (Double) - Enlem
  - `longitude` (Double) - Boylam

## Kullanım

1. Uygulamayı açın
2. Sağ üstteki **+** butonuna tıklayın
3. Haritada mekan konumunu seçmek için **2 saniye uzun basın**
4. İsim ve not alanlarını doldurun
5. **Kaydet** butonuna tıklayın
6. Ana ekranda kaydedilen mekanları görüntüleyin
7. Listeden bir mekan seçerek detaylarını görüntüleyin
8. Haritadaki pin'e tıklayıp yön tarifi alabilirsiniz

## Gereksinimler

- iOS 13.0+
- Xcode 12.0+
- Konum izinleri (kullanım sırasında izin istenir)

## İzinler

Uygulama konum servislerini kullanmak için `NSLocationWhenInUseUsageDescription` izni gerektirir. Bu izin `Info.plist` dosyasında tanımlıdır.

## Notlar

- Uygulama Core Data kullanarak verileri cihazda saklar
- Konum seçimi için haritada 2 saniye uzun basmanız gerekir
- Yön tarifi özelliği Apple Maps uygulamasını açar

