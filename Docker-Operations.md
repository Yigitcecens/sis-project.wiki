# Docker ve Bash kullanımı

start.sh özel internal bridge ağı ve named volume oluşturur, resmî postgres:latest konteynerini başlatır ve TCP üzerinden pg_isready bekler. Uygulama imajını derler, aynı ağda çalıştırır ve migrate/--db-check yapar. DB portu bilgisayara açılmaz.

Aynı imajla ikinci start mevcut konteynerleri korur. İmaj değişirse yalnızca uygulama konteyneri yenilenir. Durdurulmuş konteynerler açılır.

- stop.sh: konteynerler ve ağı kaldırır; volume kalır.
- reset.sh --yes: volume dâhil proje kaynaklarını ve verileri siler.
- status.sh: kaynak durumları ve DB hazırlığını gösterir.
- push.sh v1.0: yerel uygulama imajını Docker Hub'a sürüm ve latest etiketleriyle yollar.

Etiket/sahiplik kontrolü ilgisiz kaynaklara müdahaleyi engeller. Checkout kilidi eşzamanlı yaşam döngüsü işlemini reddeder. EXIT trap hata durumunda yalnızca o başlatmada oluşturulan kaynakları temizler; veri volume'ü korunur.

.env literal KEY=value olarak okunur. Mevcut DB volume'ündeki parola, .env değiştirilince otomatik değişmez. postgres:latest ana sürüm değiştirebildiği için veri yükseltmesinde uygun taşıma/yedek gerekir.

Kaynak: scripts/ ve INSTALL.md.
