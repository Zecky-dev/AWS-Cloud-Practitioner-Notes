
## Amazon S3 Shared Responsibilities

##### AWS Responsibilities 
1. Infrastructure (Global security, durability, sustain concurrent loss of data in two facilities)
2. Configuration and vulnerability analysis
3. Compliance validation

##### Customer Responsibilities
1. S3 Versioning
2. S3 Bucket Policies
3. S3 Replication Setup
4. Logging and Monitoring
5. S3 Storage Classes
6. Data encryption at rest and in transit


## AWS Snowball

- Terabaytlarca veya Petabaytlarca veriyi AWS Cloud'undan taşımak veya AWS Cloud'una hızlı bir şekilde aktarmak için kullanılan cihazlardır.
- Petabaytlarca veriyi aktarmak internet üzerinden yapıldığı zaman oldukça uzun zaman alır, bunu engellemek için bu cihaz kullanılır.
- Sadece veri aktarımı için değil, edge lokasyonlarda verinin cloud'a gönderilemediği işlenmesi gerektiği durumlarda işlem gücü optimizesi olan snowball cihazları kullanılarak işlemler gerçekleştirilebilir.
- OpsHub, Snow ailesi cihazlarını yönetmek için bir masaüstü uygulamasıdır.

- Amazon AWS üzerinden veri aktarımı, cihaz kullanımı ücretlidir.
- AWS S3 üzerine bu cihazlardan veri aktarımı ücretsizdir.





- Cihaz sipariş verilir.
- İçerisine Snowball client yazılımı yüklenir ve içerisine veriyi yüklersin.
- AWS'e geri gönderirsin.
- AWS cihazı okur ve S3 servisine verilerini yükler.
- Veri yüklendikten sonra cihaz temizlenir.

- Storage Optimized ve Compute optimized olarak iki çeşidi bulunur.
- Storage optimized olanda daha fazla depolama alanı bulunur.

## AWS Edge Computing

- Verinin oluştuğu yerde işlenmesi gereken durumlarda veya verinin tamamen buluta gönderilmesinin problemli olduğu durumlarda kullanılan yöntemdir.
- Daha hızlı tepki süresi, daha az gecikme ve daha az ağ trafiği sağlanır.
- Compute Optimized Snowball cihazları içerisinde EC2 instance'ları çalıştırılabilir, bulunduğu yerde veriyi işleyip sonuç üretebilir böylece veri cloud'a gönderilmeden işlenebilmiş olunur.
- Internet bağlantısının zayıf, yetersiz olduğu lokasyonlarda kullanılabilir.


- Lifecycle rules
- ACL
- Tool to analyze and optimize S3 cost and usage
- Amazon S3 upload hızını arttırmak için yapılabilecekler
- Presigned URL S3
- S3 Object lock
- Which service can you use to detect sensitive data stored in S3?
- Max number of s3 bucket per account = 100
- 100 MB üstü dosya yüklemek için multipart upload tercih edilmeli
- AWS Cost Explorer
- AWS Macie
- Cloudfront edge location
- S3 Select
- AWS DataSync

