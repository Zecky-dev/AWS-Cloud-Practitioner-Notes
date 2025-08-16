### AWS RDS (AWS Relational Database Service)

- SQL dili kullanılır.
- AWS tarafında yönetilen database'ler oluşturabilmek için kullanılır:
	- Postegres
	- MySQL
	- MariaDB
	- Oracle
	- Microsoft SQL Server
	- IBM DB2
	- Aurora (AWS Proprietary database)

### Why should use RDS instead of our own database implementation

- OS güncellemeleri otomatik yapılır
- Devamlı devam eden yedekleme, geri getirme işlemleri (Point in time restore)
- Dashboard'ları görüntüleyebilme
- Okuma performansını arttırmak için replikaları okuma
- Felaket durumu için birden fazla erişilebilirlik bölgesine kurulum
- Ölçeklendirme kapasitesi
- **NOT:** SSH ile erişim yoktur.

### RDS Solution Architecture

Elastic Load Balancer (ELB) gelen trafiği EC2 instance'larına dağıtır, EC2 instance'ları RDS'e bağlıdır, bu database üzerinden okuma ve yazma işlemlerini yaparlar.

ELB -> Çoklu Instance <- Amazon RDS


### Amazon Aurora

- AWS tarafından geliştirilen özel mülk yazılımdır, açık kaynak değildir.
- EC2 instance'ları doğrudan Amazon Aurora'ya bağlanabilirler.
- PostgreSQL ve MySQL desteklenir.
- AWS Cloud optimize bir çözüm olduğu için RDS üzerinde kurulmuş olan MySQL ve Postgres'e göre 3 kat daha hızlıdır.
- Aurora'nın kapasitesi otomatik olarak büyür. (10GB to 128 GB)
- RDS'e göre daha pahalıdır.
- Free Tier içerisinde bulunmaz.


- RDS ve Amazon Aurora, AWS tarafında ilişkisel veritabanı çözümleridir.
- Amazon Aurora Cloud'a daha uyumldur, cloud'la daha iyi çalışır.


### Amazon Aurora Serverless

- Otomatize edilmiş veritabanı oluşturma ve kullanıma bağlı otomatik ölçeklenen yapısı bulunur.
- PostgreSQL ve MySQL desteklenir.
- Kapasite planlaması gerekmez, alan kullanıldıkça büyür.
- Düzensiz, beklenmeyen iş yükleri için ideal.
- Saniye başı ödeme yapılır.
- EC2 instance seçilmesine gerek yoktur, patch ve bakım gibi işleri AWS yapar.
- Amazon Aurora Serverless, Amazon Aurora gibi doğrudan veritabanına bağlanmaz, AWS'in yönettiği bir proxy katmanına bağlanır. Bu katman sayesinde otomatik ölçekleme, bağlantı havuzunu yönetme gibi işlemler yapılabilir.
- Ortak depolamayı kullanır.
- No management, overhead -> Amazon Aurora Serverless


Aurora Akış = Client -> Amazon Aurora Writer/Reader Node
Aurora Serverless Akış = Client -> Proxy Fleet -> Aurora Nodes



### RDS Snapshot

- Oluşturduğumuz veritabanlarının kopyasını almak için (yedekleme, kurtarma) RDS Snapshot'larını kullanırız.
- Aldığımız snapshot biz silene kadar silinmez, otomatik alınan snapshot'lar silinir, biz bunu manuel olarak silmediğimiz sürece S3 üzerinde depolanır ve kaldığı süre boyunca ücretlendirilir.
- Aldığımız snapshot'u kullanarak farklı RDS Instance'ları oluşturabiliriz.

### RDS Deployements

##### Read Replicas

- DB'in okuma yükünü ölçeklendirmek için yapılır.
- Ana RDS veritabanının kopyaları alınır ve kopyalar üzerinden okuma işlemi yapılır, böylece ana RDS üzerindeki okuma yükü azalmış olur.
- 15 taneye kadar replika oluşturulabilir.
- Veritabanımızı kullanan uygulamalar, yazma işlemini read replica üzerinden yapamazlar sadece okuma işlemleri replicalar üzerinden yapılabilir.

##### Multi AZ

- AZ üzerindeki crash durumlarına göre farklı AZ üzerinde RDS'in kopyası oluşturulur.
- Ana RDS'de problem olması durumunda kullanılacak database olur.
- RDS failover durumunu trigger eder, böylece kopyalanmış RDS kullanılır; bu ana kadar replika veritabanı kullanılmaz.
- Farklı bir AZ içerisinde sadece 1 adet failover RDS oluşturulabilir.
 
##### Multi Region

- Aynı region yerine farklı region'larda kopyalar oluşturularak meydana gelen RDS deployment türüdür.
- Bir regionda sıkıntı olması durumunda yedekleme için kullanılan veritabanlarıdır.
- Uygulamalar kendine en yakın Region'daki RDS deployment'ı üzerinden okuma işlemleri yapacakları için gecikme azalır.
- Farklı bölgelerde oluşturulan RDS'ler için ekstra ücret oluşturulur, okuma ve yazma işlemleri için.






