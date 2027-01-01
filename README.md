# Spice Bazaar

Baharat kavanozlarını sıraladığın çarşı temalı sıralama bulmacası. Gizli katmanlar, baharat rafı koleksiyonu.

- Oyun: `www/index.html` (tek dosya, internet gerektirmez)
- Diller: English, Türkçe, Español, Português, Deutsch, Français, Bahasa Indonesia, Italiano (telefon diline göre otomatik)
- Android: Capacitor ile paketlenir; her yüklemede GitHub Actions APK + AAB derler ve **Releases** sayfasına koyar.
- Reklam: `www/reklam.js` içinde AdMob birimleri (alt banner, bölüm arası, varsa ödüllü video); uygulama kimliği `build.yml` içinde.
- İlk kurulum: depo ayarlarına `YUKLEME_PAROLA` gizli değişkeni eklenir, sonra "Yükleme Anahtarı Oluştur" iş akışı bir kez çalıştırılır.
