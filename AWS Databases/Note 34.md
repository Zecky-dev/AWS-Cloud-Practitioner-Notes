##### OLTP (Online Transaction Processing)

- Günlük işlemlerin hızlı şekilde yürütüldüğü sistemlerdir.
- Genellikle banka işlemleri, sipariş verme, envanter güncelleme gibi çok sayıda küçük ve hızlı işlem gerektiren uygulamalarda kullanılır.
- RDS veritabanları bu işlemler için uygun olan veritabanlarıdır.

- Insert, update, delete gibi çok sayıda küçük işlem.
- Örneğin: Bir e-ticaret sisteminde kullanıcı siparişinin kaydedilmesi, stok miktarının güncellenmesi

##### OLAP (Online Analytical Processing)

- Büyük veri setleri üzerinde analiz, raporlama ve karar destek sistemleri için kullanılan sistemlerdir.
- İş zekası, veri madenciliği, raporlama, trend analizleri
- Hızlı sorgu performansı gerektiren işlemlerde

---
### AWS RedShift

- PostgreSQL tabanlı, OLTP işlemleri için kullanılmayan veritabanı türüdür.
- OLAP (Analytics and warehousing) işlemleri için kullanılır.
- 10x better performance than other data warehouses
- Veriler her saat yüklenir, her saniye değil.
- Satır tabanlı yapı yerine sütun tabalı depolama kullanılır.
- Massively Parallel Query Execution (MPP): Çok boyutlu karmaşık sorguları paralel olarak düğümler arasına bölerek yürütülmesi anlamına gelir, sorgu tek bir işlemci yerine farklı işlemcilere bölünür ve hepsi aynı anda çalışır, sonrasında sonuçlar birleştirilir.
- Kullandığın kadar öde mantığı bulunur
- Query işlemleri yapmak için SQL arayüzü bulunur.
- AWS Quicksight ve Tableu gibi iş zekası araçları ile entegre edilebilir.
- AWS tarafından sunulan tam yönetilen yüksek performanslı, petabayt ölçeğinde çalışan bir veri ambarı hizmetidir.
- Altyapı yönetimi (Infrastructure management) kullanıcı tarafından yapılır, daha fazla teknik bilgi gerektirir, ölçeklendirme manuel veya yarı otomatik olarak yapılır.

### AWS RedShift Serverless

- AWS Redshift veri ambarı yapısındaki altyapıyı otomatik olarak ölçeklendiren, tamamen yönetilen bir serverless versiyonudur.
- Kullandığın kadar öde mantığı bulunur.


### Amazon Redshift Spectrum

- Query and retrieve data from files in Amazon S3 without habing load the data into Amazon Redshift tables
