
## AWS CloudFront

- CDN (Content Delivery Network)
- Kullanıcı deneyimini arttırmak için Edge Location'lar üzerinde cache (önbellekte) tutulur, sonraki istekler daha hızlı cevaplandırılır.
- Edge Locations (Points of presence)
- AWS Shield, AWS Web Application Firewall servisleriyle birlikte çalışarak DDoS koruması sağlar.

#### CloudFront Origins

- CloudFront'un bilgileri asıl aldığı kaynaklara denir.
- Origin örnekleri:
	- S3 Bucket = Statik web sitesi veya dosya depolama
	- EC2 Instance / Load Balancer = Dinamik içerik veya web sunucuları (VPC Origin)
	- Custom origin (herhangi bir http sunucusu) = Kendi veri merkezimiz veya başka bulut

#### CloudFront Çalışma Mantığı


Client -> CloudFront Edge Location -> Origin (S3, HTTP)

Öncelikle client istediği içerik için istek atar, istek edge location'a ulaşır. Edge location bu isteği daha önce atan birisi var mıydı kontrolü yapar var ise hızlı bir şekilde client'a döner. Eğer yoksa origin'e gidip veriyi alır, Edge Location içerisinde cacheler. Daha sonraki requestlerde tekrar origin'e gitmeden Edge Location üzerinden veri alınır.


Dünyaynın farklı noktalarındaki kullanıcılar aynı S3 servisi üzerinden istedikleri veriyi almak isterler. Her kullanıcının bulunduğu bölgede bir edge location bulunur. Edge location sayısı oldukça fazladır. Kullanıcı istediği içeriği eğer edge location içerisinde cache'li ise direkt hızlı bir şekilde erişebilir, cache içerisinde yoksa edge location'ın S3 (origin) üzerinden veriyi alması beklenir ve sonraki request'ler için edge location'daki cache'ler kullanılır. Böylece içeriğe her kullanıcı hızlı bir şekilde erişebilir.


### CloudFront vs S3 Cross Region Replication

- **CloudFront:**
	- CloudFront bir CDN hizmetidir, herkese açık verilerimiz bulunuyorsa bunu uygulamak daha mantıklıdır.
	- Dosyalar belirli bir süreliğine cache edilir, her zaman edge location'da tutulmaz.
	- Statik içerik için kullanışlıdır fakat önceki maddede bahsedildiği üzere herkese açık bir veri olmalıdır.

- **S3 CRR:**
	- Replication (çoğaltma) işlemini yapılacağı her bölge için bir kurulum yapılmalıdır.
	- Bütün dünya genelinde hızlı erişim sağlamayabilir, her region'da bir kopya oluşturmak maliyetlidir.
	- Dosyalar neredeyse gerçek zamanlı güncellenir.
	- Dinamik içerikler ve belirli bölgelerde (region) düşük gecikme istiyorsak kullanışlı olabilir.



