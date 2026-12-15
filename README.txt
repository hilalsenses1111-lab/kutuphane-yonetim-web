KÜTÜPHANE YÖNETİM SİSTEMİ - WEB SÜRÜMÜ

Başlatma:
- Klasörü VS Code ile açın.
- VS Code'da Live Server eklentisiyle index.html dosyasını açın.
- Alternatif: terminalde python -m http.server 8000 çalıştırıp http://localhost:8000 adresini açın.

Notlar:
- Başlangıç kayıtları eski projenizin data.json dosyasından alınmıştır.
- Bu sürüm kayıtları tarayıcının localStorage alanında saklar. Başka cihazlarla senkronize olmaz; gerçek çok kullanıcılı kullanım için sunucu/veritabanı gerekir.
- GitHub Pages statik yayınında uygulama çalışır. Veriler her ziyaretçinin kendi tarayıcısında tutulur.
- PWA ve service worker HTTPS veya localhost üzerinde çalışır.
