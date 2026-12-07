# Tarih Testleri – Android Studio Projesi

9, 10 ve 11. sınıf tarih test oyunlarını tek uygulamada toplayan WebView tabanlı projedir (çevrimdışı, açık tema).

## Android Studio'da açma
File > Open > `TarihTestleri` klasörü > Sync. `local.properties` yoksa Android SDK yolunu `sdk.dir=...` ile tanımlayın.

## .aab oluşturma
Build > Generate Signed App Bundle / APK > Android App Bundle > release.

## Play Store için
- `applicationId "com.tarih.testoyunu"` değerini kendi benzersiz paket adınızla değiştirin.
- Her yeni yüklemede `versionCode` değerini artırın.

## İçerik
`app/src/main/assets/`: `index.html` (ana menü) ve tema test sayfaları (`tarih9_unite1.html` ...).
