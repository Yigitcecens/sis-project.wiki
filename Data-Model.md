# Veri modeli

Student modeli ID, ad, soyad, bölüm ve e-posta alanlarından oluşur. PostgreSQL students tablosunda created_at ve updated_at zamanları da tutulur.

- ID pozitif INTEGER ve primary key.
- Ad/soyad/bölüm boş olamaz; uygulama 100 UTF-8 bayt sınırını uygular.
- E-posta en fazla 254 bayt; doğrulama pratik ASCII adres biçimi içindir.
- lower(email) üzerinde unique index büyük/küçük harften bağımsız benzersizlik sağlar.

CLI girdileri önce doğrulanır; DB constraintleri diğer istemciler ve eşzamanlı işlemler için de bütünlüğü korur. Listeleme ID sırasındadır.

Kaynaklar: include/sis/model.hpp, src/validation.cpp, src/database.cpp.

[Kaynak kod](https://github.com/Yigitcecens/sis-project/tree/develop/src) | [Proje](https://github.com/Yigitcecens/sis-project)
