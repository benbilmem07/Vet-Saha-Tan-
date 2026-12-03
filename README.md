# Vet Saha Tanı — Android APK Derleme Rehberi (GitHub Actions)

Bu proje, `ana_v100.html` uygulamasını **Capacitor** altyapısı ile saran ve **GitHub Actions** üzerinden hiçbir yerel Android Studio / SDK kurulumuna gerek kalmadan otomatik olarak `.apk` dosyasına dönüştüren yapılandırma dosyalarını içerir.

## Klasör Yapısı

- `www/index.html`: Uygulamanın ana kaynak dosyası (`ana_v100.html`).
- `package.json`: Capacitor bağımlılıkları ve betikleri.
- `capacitor.config.json`: Uygulama kimliği (`com.vetsahatani.app`), uygulama adı ve web dizini ayarları.
- `.github/workflows/build-apk.yml`: GitHub'a kod yüklendiğinde otomatik Android APK üreten iş akışı (CI/CD).
- `resources/icon.png`: Uygulama ikonu (isteğe bağlı olarak kendi 1024x1024 PNG logonuzla değiştirebilirsiniz).

## GitHub Üzerinden APK Nasıl Alınır?

1. **Yeni bir GitHub Deposu (Repository) Oluşturun:** GitHub hesabınızda yeni bir depo açın.
2. **Dosyaları Yükleyin:** Bu ZIP arşivinin içindeki tüm dosyaları (`www/`, `.github/`, `resources/`, `package.json`, `capacitor.config.json`, `.gitignore`) deponun ana dizinine yükleyin. *(Not: `.github` klasörünün gizli klasör olarak atlanmadığından emin olun.)*
3. **Derlemeyi Başlatın:** Dosyaları `main` (veya `master`) dalına yüklediğiniz anda **Actions** sekmesinde `Android APK Derle (Vet Saha Tanı)` iş akışı otomatik olarak çalışmaya başlayacaktır.
4. **APK Dosyasını İndirin:** İşlem tamamlandığında (yaklaşık 2-3 dakika sürer) çalışan iş akışının içine girin ve en alttaki **Artifacts** bölümünden `VetSahaTani-debug-apk` dosyasını indirin. ZIP içinden çıkan `app-debug.apk` dosyasını Android telefonunuza kurabilirsiniz.
