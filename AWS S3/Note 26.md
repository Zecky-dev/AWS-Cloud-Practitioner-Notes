
## Amazon S3 Replication

- S3 bucket içerisindeki nesnelerin başka bir bucket'e otomatik olarak kopyalanmasını sağlayan özelliktir.
- Veri yedekliliği, bölgesel felaket kurtarma gibi durumlarda kullanılır.


#### Amazon S3 Replication Türleri

1. **Cross-Region Replication (CRR)**
	- Bölgeler arası S3 bucket verilerini kopyalama yöntemidir.
	- Örn: us-east-1 bölgesinden eu-west-1 bölgesine veri kopyalanır, çoğaltılır, bölgesel felaket durumunda veri kurtarma sağlanmış olunur.
	- Kopyalama işlemi asenkron olarak gerçekleşir.
	- Düşük gecikmeli erişim, uyumluluk ve hesaplar arası veri kopyalama işlemlerinde kullanılır.

2. **Same-Region Replication (SRR)**
	- Veri aynı bölgede farklı bir bucket'e çoğaltılır.
	- Avantajı ise, yedekleme, analiz ve erişim kontrollerini ayırmaktır.
	- Log toplama, test ve prod hesapları arasında canlı kopyalama işlemleri


- Varsayılan ayarla sadece yeni yüklenen nesneler çoğaltılabilir.
- IAM rolüyle yetkilendirme gerekir.
- Sadece "versioning" özelliği aktif ise çalışır.

- Disaster recovery, uygulama gecikmesi azaltma, yedekleme gibi durumlar için kullanılan yöntemdir.


#### Amazon S3 Storage Classes

1. Amazon S3 Standart - General Purpose
2. Amazon S3 Standart - Infrequent Access
3. Amazon S3 One Zone-Infrequent Access
4. Amazon S3 Glacier Instant Retrieval
5. Amazon S3 Glacier Flexible Retrieval
6. Amazon S3 Glacier Deep Archive
7. Amazon S3 Intelligent Tiering


- S3 Lifecycle Configuration'u (Otomatik taşıma) kullanarak veya manuel biçimde bu sınıflar arasında geçiş yapabiliriz.


### Amazon S3 Durability vs Availability

**Durability (Dayanıklılık)**
- Verilerin kaybolmaması
- Verilerin kalıcı olarak korunma oranıdır, verinin kaybolmama garantisidir.
- %99.99 dayanıklılık sağlar.
- Verileri birden fazla fiziksel lokasyonda (AZ)'de saklayarak bunu gerçekleştirir.
- Checksum ile arkaplanda sürekli veri bütünlüğü kontrolü yapar.
- 10 trilyon objemiz (dosyamız) varsa 1000 yılda sadece 1 tanesinin kaybolabileceği gibi bir oran bulunur

**Durability (Dayanıklılık)**
- Veriye ulaşılabilirlik
- Sistem güncellemeleri, ağ kesintileri gibi durumlara karşı ne kadar ayakta kalabildiğinin göstergesidir.
- %99.99 erişilebilirlik sağlar
- Bir yılda 53 dakika boyunca erişilememe garantisi sunar.


---

## Amazon S3 - General Purpose

- %99.99 erişilebilirlik sunar.
- Sık erişilen verilerde kullanılır
- Düşük gecikme, yüksek akış sağlar.
- Büyük veri işleme, mobile & gaming applications, content distrubition,...

## Amazon S3 - Infrequent Access

- %99.9 erişilebilirlik
- Az erişilen fakat istendiği zaman hızlı erişilmesi gereken dosyalar için kullanılır.
- Kullanım: Felaket kurtarması ve yedekleme işlemleri için kullanılır.

#### Amazon S3 - One Zone Infrequent Access

- Yüksek dayanıklılık (%99.999999) in single AZ; data lost when AZ is destroyed
- %99.5 Erişilebilirlik
- Kullanım: Kurum içi verinin ikincil kurtarma depolaması, tekrar oluşturulabilecek datalar


## Amazon S3 - Glacier Storage Classes

#### Amazon S3 - Glacier Instant Retrieval

- Milisaniyeler içerisinde erişme, çeyrekte bir erişilmesi gereken veriler için ideal
- Minimum depolama süresi 90 gün

#### Amazon S3 - Glacier Flexible Retrieval (formerly Amazon S3 Glacier)

- Expedited (1 to 5 minutes), Standart (3 to 5 hours), Bulk (5 to 12 hours) - free
- Minimum depolama süresi 90 gün

#### Amazon S3 - Glacier Deep Archieve

- Standart (12 hours), Bulk (48 hours)
- Minimum depolama süresi 180 gün



## Amazon S3 - Intelligent Tiering

- Kullanıma göre objeleri S3 Access Tier'leri arasında taşıyan akıllı plandır.
- S3 Intelligent Tier'de erişim ücreti (retrieval cost) bulunmaz.

 1. Frequent access tier: default tier
 2. Infrequent access tier: objects not accessed for 30 days
 3. Archive Instant Access Tier: Objects not accessed for 90 days
 4. Archive Access Tier (optional): Configurable from 90 days to 700+ days
 5. Deep Archive Access Tier (optional): Configurable from 180 days to 700+ days


---

#### Amazon S3 Storage Classes Özet

- Eğer dosyaya sık erişiyorsan = Amazon S3 Standart Class
- Eğer dosyaya ayda 1'den az erişim yapıyorsan = Amazon S3 Infrequent Access
- Eğer dosyaya erişim sıklığın belli değilse = Amazon S3 Intelligent Tier
- Neredeyse hiç erişilmiyor = Amazon Glacier
- Yıllık arşiv (en ucuz) = Amazon Glacier Deep Archieve


- En ucuz olan seçeneklerde erişim sık olmadığı için dosyaya erişim süresi uzundur.
- Intelligent-Tier ile hangi aralıkta hangi plana geçmesi gerektiğini belirleyebilirsin.
	- Örneğin: 30 günden az bir süred erişmişsem bu dosyaya standartta kalsın, 30 gün sonra erişmişsem infrequent access'e taşı, 90 günde bir eriştiysem glacier'e taşı gibi seçenekler yapabilirsin.
