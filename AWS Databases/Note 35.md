
### Amazon EMR (Amazon Elastic Map Reduce)

- Büyük veri işleme (big data processing) için bulut tabanlı bir platformdur.
- Açık kaynak büyük veri işleme araçlarını çalıştırmak için kullanılır. (Apache Hadoop, Apache Spark, Apache Hive, HBase, Presto, Flink)
- Büyük veri setlerini analiz etmek için iş yüklerini dağıtık olarak çalıştırır, böylece daha hızlı analiz yapılabilir.
- Ölçeklendirilebilirdir, veriyi S3, HDFS, DynamoDB veya diğer depolama sistemlerinden okuyup işleyebiliriz.
- Kullanım: veri işleme, makine öğrenimi, web indeksleme, büyük veri

### Amazon Athena

- S3 objeleri üzerinde serverless (sunucusuz) sorgu hizmeti sağlamak için kullanılır.
- SQL dilini kullanarak sorgular yapar.
- CSV, JSON, ORC, Avro, Parquet veri tiplerini destekler.
- Taranan her TB veri için 5$ ücreti bulunur.
- Sıkıştırılmış veya sütun tabanlı verilerde daha az ücret oluşur (daha az veri tarandığı için)
- Kullanım: İş analitiği, analiz, raporlama, loglar üzerinde sorgulama gibi işlemlerde kullanılır.

### Amazon Quicksight

- Serverless (sunucusuz), makine öğrenmesi destekli iş zekası servisidir, interaktif paneller oluşturmak için kullanılır.
- **Dashboard** oluşturmak için kullanılır.
- Grafik, chart gibi görselleştirmeler ile ilgili bir şeyler görüyorsan bu kullanılıyor.
- RDS, Aurora, Athena, Redshift, S3 gibi araçlarla entegre olarak çalışabilir.

### Amazon DocumentDB

- AWS'in NoSQL belge tabanlı veritabanı hizmetidir.
- MongoDB uyumluluğu vardır, mevcut mongodb uygulamalarını AWS'e taşınabilmesini sağlar.
- Ölçeklenebilen, yüksek kullanılabilrilik sunan, yedekleme, failover gibi yöntemlerle yüksek kullanılabilirlik sunar.
- Altyapı yönetimi, yedekleme, ölçekleme, yazılım güncellemeleri vs. AWS tarafından otomatik olarak yapılır.
- Veriler BSON formatında saklanır, JSON benzeri bir yapıdır.
- 3 AZ üzerinde replication işlemiyle yüksek erişilebilirlik sağlar.

### Amazon Neptune

- Graph tabanlı veritabanı hizmetidir.
- 3 AZ üzerinde replikasyon 15 okuma replikasyonu yapılabilir.
- Sosyal medya uygulamaları, öneri uygulamaları, bilgi sistemi uygulamaları (wikipedia) gibi uygulamalarda kullanılabilir.

### Amazon Timestream

- Tamamen yönetilen, hızlı, ölçeklendirilebilir, serverless **zaman serisi** veritabanıdır.
- Kapasitesini otomatik olarak azaltıp arttırabilir.
- İlişkisel veri tabanlarına göre 1000 kat daha hızlı, 1/10 oranında daha ucuz.
- Gerçek zamanlıya yakın olarak zaman serisi analitik fonksiyonları içerir. 
- Örn: Zamana bağlı olarak değişen bir verinin tutulduğu tablolar.

### Amazon Managed Blockchain

- Kendi blockchain ağımızı kurmak, düğümleri yönetmek gibi işlemleri güvenlik ve bakım işlerini AWS'in üstlenmesiyle yapabilmemiz için kullandığımız servistir.
- Katılımcı sayısı veya işlem yükü arttığı zaman sistem kendini otomatik olarak ölçekler.
- IAM (Identity Access Management) gibi araçlarla bu ağlara kimlerin erişebileceğini kontrol edebiliriz.
- Diğer AWS servisleri ile entegre olarak çalışır.
- Hyperledger Fabric, Ethereum gibi framework'leri destekler.

### AWS Glue

- ETL (Extract, Transform, Load) servisidir.
- Veriyi analiz etmek için hazırlama, dönüştürme işlemleri için yararlıdır.
- Serverless (sunucusuz) bir servistir.
- Örneğin: Amazon S3 ve Amazon RDS üzerinden bilgileri extract eder (çıkarır), bu veriyi dönüştürür (transform & analysis) ve analiz eder. Sonrasında Redshift'e yükler (load)

- Serverless = Sunucu yönetimi vs. amazon tarafında yapılır, bunun için ayrıca efor harcanmaz.
- ETL
	- Extract = Veriyi kaynaktan alır. (S3, RDS, DynamoDB,..)
	- Transform = Veriyi temizler, dönüştürür.
	- Load: Hedef veri deposuna yükler.

- Data Catalog -> Verinin metadata bilgisini merkezi olarak saklar.
- Örneğin: Bir veri gölü içerisindeki ham veriyi analiz edebilir hale getirme, farklı veri kaynaklarından gelen veriyi birleştirme,..

---

### AWS DMS (Database Migration Service)

- Kaynak bir veritabanının, EC2 instance'ının DMS yazılımını çalıştırmasıyla hedef veritabanına aktarılması için kullanılır.
- Kaynak veritabanı, migration (göç) sırasında hala kullanılabilir halde olur.
- Destekler:
	- Homojen Göçler (Homogenous Migrations:
		- **Örn:**  Oracle to Oracle
	- Heterojen Göçler (Heterogenous Migrations):
		- **Örn:** SQL Server to Aurora

