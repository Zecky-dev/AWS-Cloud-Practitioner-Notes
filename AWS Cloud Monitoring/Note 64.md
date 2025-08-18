
## AWS CloudTrail

- CloudTrail AWS içerisinde yapılan BÜTÜN aktiviteleri loglayan servistir.
- Varsayılan olarak açıktır.
- AWS hesabının güvenliği ve ne olup bittiğini incelemek için kullanılan servistir.
- Yapılan eylemlerin geçmişini, AWS hesabıyla birlikte yapılan API çağrılarını görebiliriz.
- CloudTrail Insights kullanılarak CloudTrail Event'lerini otomatize bir şekilde analiz edebiliriz, beklenmedik aktiviteler analiz edilir.

- **CloudTrail'in Takip Ettikleri:**
	- Console Aktiviteleri
	- SDK
	- CLI = CLI üzerinden işletilen kodlar
	- AWS Services = AWS servisleri üzerinden yapılan işlemler
	- ...


- CloudTrail üzerindeki loglar:
	- CloudWatch
	- S3

kaynaklarına aktarılarak uzun vadeli olarak log kaydı yapılması sağlanır.

- Trail (izleme) işlemi varsayılan olarak bütün bölgelerde açıktır, istenirse tek bir bölge için de açılabilir.
- Bir şeyler gerçekleştiği zaman kimin yaptığını ne zaman yaptığını ne işlem yaptığını görmek için kullandığımız servis = CloudTrail

