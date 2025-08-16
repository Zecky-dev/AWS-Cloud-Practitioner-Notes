
### DynamoDB

- NoSQL veritabanıdır, ilişkisel veritabanı değildir.
- 3 erişilebilirlik noktasında kopyasıyla yüksek erişilebirliğe sahip bir veritabanı türüdür.
- "Serverless" bir veritabanı türüdür, yani oluşturulurken bir instance oluşturulmaz. AWS arkaplanda bunları yürütür.
- Saniyede milyonlarca istek, trilyonlarca satır
- **Single digit milisecond latency - low latency retrieval**
- 

- IAM ile entegre, yetkilendirme ve yönetimi için kullanılır.
- Düşük ücret ve otomatik ölçeklenebilme özelliği
- Standart & IA Access Table Class
- Tablo yapısında partition key (zorunlu), sort key (opsiyonel), bulunur, farklı sütunlar eklenebilir.
- Şemasız bir veritabanıdır, yani her satırda aynı sütunlar olmak zorunda değildir.
- Örneğin UserID (PK), NameSurname, Age sütunları bulunan bir kayıt ekledik, sonraki kaydın içerisinde sadece UserID ve NameSurname bulunabilir, Age sütunu olmak zorunda değildir.

- Serverless database = Sunucuyu sen yönetmiyorsun, ölçekleme bakım gibi işlemleri senin yerine AWS yapıyor; fakat bu arkaplanda sunucusu olmayan bir database olması anlamına gelmiyor.
- Sadece veri tabanı sorgularını yazarsın, altyapını CPU'nı, RAM'ini ve depolama gibi kaynakları sen yönetmezsin.
- Kullandığın kadar öde mantığı bulunur.


### DynamoDB Accelerator - DAX

- Sadece DynamoDB için özelleştirilmiş in-memory database çözümüdür, ElastiCache ile karıştırılmamalıdır. DAX sadece DynamoDB ile kullanılır, DynamoDB için özel geliştirilmiştir.
- 10 kata kadar performans artışı sağlanır, tek haneli milisaniye yerine mikrosaniye düzeyinde erişim sağlanabilir.
- Diğer veritabanı türleri ElastiCache çözümünü kullanırken DynamoDB DAX'ı kullanır.


### DynamoDB Global Tables

- Birçok bölgede (region) üzerinde DynamoDB tablosunu düşük gecikmeli erişim sağlamanın yoludur.
- Global Table; aynı DynamoDB tablosunu birden çok AWS bölgesinde otomatik senkronize olarak tutan tablolardır.
- Uygulamanın dünya genelinde dağıtık, düşük gecikmeler ile erişilebilmesini sağlar.
- Farklı bölgelerdeki kullanıcılar kendisine en yakın tabloyu kullanır ve gecikme azalır. Okuma ve yazma her bölgede yapılabilir.

