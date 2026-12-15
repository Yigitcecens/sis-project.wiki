# Transaction ve rollback

Yazma işlemleri pqxx::work içinde çalışır. İşlem başarılıysa commit çağrılır. Exception nedeniyle kapsamdan çıkıldığında commit edilmemiş transaction geri alınır.

rollback-demo aynı transaction içinde iki kez aynı öğrenci ID'sini ekler. İkinci INSERT çakışınca ilk INSERT de veritabanında kalmaz. İlk INSERT zaten mevcut ID/e-posta ile çakışmışsa komut başarı değil çıkış 4 verir.

Kısmi update önce SELECT FOR UPDATE ile satırı kilitler, güncel değerleri okur ve yalnızca verilen alanları değiştirir. Böylece eşzamanlı name ve department güncellemeleri birbirini kaybetmez.

Entegrasyon testleri başarısız update rollback'ini, iki INSERT'in geri alınmasını ve eşzamanlı kısmi update'i doğrular.

[Başarılı gerçek test](https://github.com/Yigitcecens/sis-project/actions/runs/49580225165) | Kaynak: src/database.cpp ve tests/integration.py.
