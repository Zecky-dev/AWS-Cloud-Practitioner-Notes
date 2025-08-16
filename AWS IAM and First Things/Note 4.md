
**AWS Cloud Kullanım Alanları**

- AWS kullanarak genişletilebilir uygulamalar geliştirebiliriz.
- Çeşitli endüstrilerde uygulanabilir.
- Kullanım alanları aşağıdaki gibi olabilir;
	- Kurumsal IT
	- Depolama ve yedekleme
	- Büyük veri analitiği
	- Websitesi host etme, mobil ve sosyal uygulamalar için backend oluşturma
	- Oyun serverlarını run etme

## **AWS Global Altyapısı (AWS Global Infrastructure)**

- AWS Bölgeleri (AWS Regions)
- AWS Müsaitlik Alanları (AWS Availibility Zones)
- AWS Data Centers (AWS Veri Merkezleri)
- AWS Edge Locations / Point of Presence (AWS Köşe Bölgeleri, Bulunma noktaları)

### AWS Region

AWS dünya çapındaki veri merkezlerini coğrafi olarak gruplayarak organize eder, buna **AWS Region** denir.

Region AWS'in belirli bir coğrafi bölgesidir. Örneğin: Europe(Frankfurt), US East (Virginia), Asia Pasific (Tokyo)

⭐️ 3 veya daha fazla Availability Zone'dan oluşur.

**Örnek Regionlar:**

- US East (N. Virginia) = us-east-1
- EU (Frankfurt) = eu-central-1
- Asia Pasific (Tokyo) = ap-northeast-1
- Middle East (UAE) = me-centeral-1
- Europe (Ireland) = eu-west-1

Her bir region'un kodu vardır, bu kodlarla hangi bölgede olduğumuzu anlayabiliriz.

Çoğu AWS servisi region-scoped (bölge odaklıdır).

https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-regions.html

**AWS Bölgesi Nasıl Seçilmeli (How to chosse AWS Region)**

- **Compliance (Uyumluluk)**
	- Bazı hükümetler verilerin dışarıya çıkmasını istemez veya güvenlikle ilgili kısıtlamaları vardır, bölge seçilirken bu göz önüne alınmalıdır.

- **Proximity (Gecikme)** 
	- Eğer bir uygulama başlatıyorsak başlattığımız bölgede çoğunluk kullanıcının olduğunu bilerek başlatmalıyız, çok uzak coğrafi konumlardaki kullanıcılar gecikme sorunları yaşayacaktır.

- **Avilable Services (Kullanılabilir Servisler)**
	- Her servis her bölgede hizmet vermez, kullanacağımız servisin uygulamayı başlattığımız bölgede kullanılabilir olması gerekir.

- **Pricing (Fiyatlandırma)**
	- Servislerin fiyatı bölgesel olarak değişiklik gösterebilir, fiyat tablosuna bakarak ona göre seçim yapabiliriz.


---

### AWS Availability Zones

⭐️ Her region içerisinde genelde minimum 3, maksimum 6 tane Availability Zone bulunur.

Her bir Availability Zone içerisinde bir veya birden fazla veri merkezi bulunur.
Her bir Availability Zone birbirlerinden ayrıktır, bu sayede afetlere karşı izole olmuş durumdadırlar.
Her bir Availability Zone birbirlerine yüksek bant genişliği ve ultra düşük gecikmeli ağlar ile birbirlerine bağlıdırlar.

![[Pasted image 20250729095906.png]]


ap-southeast-2a
ap-shoutheast-2b
ap-southeast-2c

gibi isimlendirmeleri yapılır, bu availability zone'lar birbirlerine bağlıdırlar.

---

### AWS Points of Presence (Edge Locations)

- AWS Edge Location kullanıcılara en yakın noktadan veri sunmak için kullandığı küçük veri merkezi noktalardırı.
- Örneğin bir kullanıcı İstanbuldan Frankfurt tabanı olan bir AWS servisinden veri alması gerekiyorsa her defasında Frankfurt'a gidip veri talebi bulunması yerine Istanbuldaki edge location'lardaki belleğe alınmış veriyi kullanarak bir önceki erişiminden daha hızlı bir şekilde veriye erişebilir durumda olur.

- Amazon CloudFront (CDN)
- AWS Global Accelerator
- Route 53
- Lambda@edge

- Gibi amazon servisleri edge location'ları kullanır. Türkiyede Region bulunmaz fakat Edge location Istanbulda bulunuyor.


- 400+ edge location, 10+ regional cache, 90+ cities across 40+ countries


---

**AWS Global Services**

- Identity and Access Management (IAM)
- Route 53 (DNS Service)
- CloudFront (Content Delivery Network)
- WAF (Web Application Firewall)

**AWS Region-scoped Services**

- Amazon EC2 (IaaS)
- Elastic Beanstalk (PaaS)
- Lambda (FaaS - Function as a service)
- Rekognition (SaaS)


-> Bölgelere göre servis listesi:
	https://aws.amazon.com/tr/about-aws/global-infrastructure/regional-product-services/









AWS Region'lar ise kendi içlerinde kullanılabilirlik alanlarına (AWS Availibility Zones) ayrılır.

