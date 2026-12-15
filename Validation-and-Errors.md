# Doğrulama, hata ve logging

CLI bilinmeyen komutları/seçenekleri, eksik değerleri ve tekrar eden seçenekleri reddeder. add bütün alanları; update ID ve en az bir değişiklik ister. Girdi kontrolü DB bağlantısından önce yapılır.

ID pozitif tam sayı olmalıdır. Metin alanlarında boşluklardan oluşan değerler, kontrol karakterleri ve sınırdan uzun girdiler reddedilir. E-posta pratik ASCII adres politikasıyla kontrol edilir.

Çıkış kodları: 0 başarı; 1 beklenmeyen/ortam hatası; 2 girdi; 3 bulunamayan kayıt; 4 benzersizlik; 5 DB bağlantısı; 6 SQL/şema hatası.

C++ logları stderr'e UTC zaman, seviye ve olay adıyla yazılır. Öğrenci adı/e-postası, parola ve raw SQL hata ayrıntısı loglanmaz. Kayıt çıktısı stdout'tadır; gerektiğinde stderr dosyaya yönlendirilir. docker exec çıktısı parent konteynerin docker logs akışında saklanmaz.

Kaynak: src/cli.cpp, src/validation.cpp, src/main.cpp ve MANUAL.md.
