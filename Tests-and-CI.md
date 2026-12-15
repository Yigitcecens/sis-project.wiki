# Testler ve CI

[Başarılı final kaynak kontrolü](https://github.com/Yigitcecens/sis-project/actions/runs/49580225165)

- C++17/libpqxx 6.4 derlemesi ve ShellCheck başarılı.
- CTest çalıştırıcısındaki 40 birim kontrolü geçti.
- Native gerçek PostgreSQL entegrasyonunda 18 senaryo geçti.
- Docker wrapper entegrasyonunda 17 senaryo geçti; bağlantı-kesinti kontrolü native CI'da çalıştığı için burada beklenen tek atlama var.
- Gerçek Docker yaşam döngüsü CRUD, tekrarlanan start/stop/reset, kalıcılık ve reset sonrasında veri silinmesini doğruladı.
- 11 ayrı simülasyon kontrolü hata yollarını, sahiplik, kilit ve literal .env davranışını kontrol etti. Simülasyon gerçek Docker testinin yerine kullanılmadı.

Entegrasyon testleri benzersizlik, Unicode, SQL benzeri metnin parametre olarak güvenli saklanması, rollback, kişisel değerlerin loga yazılmaması ve eşzamanlı kısmi update'i kapsar.

Komutlar: ./scripts/test.sh; ./scripts/test.sh --integration; ./scripts/verify-docker.sh.

Testler sentetik kayıtlar ve ayrı test kaynakları kullanır. Son yayın/etiket kanıtı docs/VERIFICATION.md içinde tutulur.
