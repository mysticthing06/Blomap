# BLOmap — Portable Windows EXE Paketi

## GitHub Actions ile Kurulumsuz `.exe` Oluşturma

1. GitHub'da yeni bir depo (repository) oluşturun.
2. Bu ZIP içindeki tüm dosya ve klasörleri (özellikle `.github/workflows/build-exe.yml` dâhil) deponun ana dizinine yükleyin.
3. Deponun **Actions** sekmesine girin:
   - İlk yüklemede otomatik olarak **Build BLOmap Portable EXE** iş akışı çalışır (isterseniz **Run workflow** ile elle de başlatabilirsiniz).
   - Derleme tamamlandığında sayfanın altındaki **Artifacts** bölümünden **`BLOmap-Portable-EXE`** paketini indirip `BLOmap-Portable-1.0.0.exe` dosyasını kurulum gerektirmeden çalıştırabilirsiniz.

## Paket İçeriği
- `BLOmap_guncel.html` — Uygulamanın son hâli
- `main.js` — Electron masaüstü başlatıcı
- `package.json` — Electron ve `electron-builder` ayarları
- `icon.ico` & `icon.png` — Çok çözünürlüklü uygulama ikonu
- `.github/workflows/build-exe.yml` — Otomatik Windows EXE derleme iş akışı
