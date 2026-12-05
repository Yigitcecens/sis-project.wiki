# İkinci hafta — 9 Aralık 2026

Şefik Yiğit Çeçen — 230304052

## Yapılanlar

- C++ uygulaması için Ubuntu tabanlı çok aşamalı Docker imajı hazırlandı.
- PostgreSQL, uygulama konteyneri, özel ağ ve kalıcı volume Bash betikleriyle yönetiliyor. Docker Compose kullanılmıyor.
- start.sh tekrar çalıştırıldığında aynı kaynakları kullanıyor; pg_isready ile DB hazırlığını bekliyor.
- stop.sh konteynerleri ve ağı kaldırıyor, veriyi saklıyor. status.sh mevcut durumu gösteriyor.
- --db-check komutu libpqxx ile konteyner ağından bağlantıyı kontrol ediyor.

## Kontroller

Tekrarlanan start/stop, aynı konteynerlerin korunması, durmuş konteynerlerin açılması, özel ağ, yanlış parola ve stop/start sonrasında veri kalıcılığı gerçek Docker üzerinde doğrulandı. C++ derlemesi ve ShellCheck başarılı.

[Başarılı Docker CI](https://github.com/Yigitcecens/sis-project/actions/runs/47571367891)

## GitHub çalışması

Docker/Bash değişiklikleri PR #10, #14, #15 ve #16 üzerinden develop dalına alındı. Öz incelemeler yapıldı; PR #17 ile ana dala taşındı.

## Docker Hub

[Uygulama imajı](https://hub.docker.com/r/yigitcecens/sis-project-app) — v0.2 etiketi.

[Yayın ve anonim erişim kontrolü](https://github.com/Yigitcecens/sis-project/actions/runs/47572106195)

## Sonraki aşama

18 Aralık için öğrenci CRUD komutları, transaction senaryoları, doğrulama, logging, uygulama testleri ve final belgeleri tamamlanacak.
