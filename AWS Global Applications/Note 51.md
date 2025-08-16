## Why make Global Applications?

- Birden fazla coğrafik bölgede deploy edilen uygulamalara "Global Application" denir.
- AWS özelinde baktığımızda; birden fazla bölge (region) veya edge location (köşe bölgeleri) üzerinde yayınlanan uygulamalar "Global Application" olarak adlandırılır.

### Advantages

- **Decrased Latency:**
	- Bir paketin bir sunucudan diğer sunucuya ulaşması için geçen zamana gecikme (latency) denir.
	- Bir paketin iki bölge (region), birbirine uzak olması durumunda ulaşması için geçen zaman uzun olacaktır. Uygulamamıza istek atan kullanıcının olduğu bölgede bir sunucumuzun olması uygulamaya erişilebilirliğini, erişme hızını arttıracaktır.

- **Disaster Recovery:**
	- Eğer belirli sebeplerden ötürü bir AWS bölgesi çökerse diğer bölgeyle yolumuza devam edebiliriz.
	- Uygulamanın erişilebilirliğini arttırmak için Disaster Recovery planı önem taşır.

- **Attack Protection:**
	- Hacker'ların online saldırılarını dağıtık bir altyapı altında oluşturmak saldırıyı zorlaştırır.

---

## Global AWS Infrastructure

- **Regions (Bölgeler):**
	- Uygulamaları deploy etmek ve altyapıların olduğu bölgelerdir.
	- Bu bölgeler birden fazla AZ'u içerir.

- **Availability Zone:**
	- Birden fazla data center (veri merkezinin) yer aldığı alanlardır.
	- Her AZ birbirine yüksek bant genişliği bağlantısı ile birbirine bağlıdır.

- **Edge Locations:**
	- Genelde content delivery (CDN) için kullanılan bölgelerdir.


---

## Global Applications in AWS

- **Global DNS: Route 53**
	- En az gecikme ile kullanıcıları en yakın deployement noktasına yönlendirmek hedeflenir.
	- Disaster Recovery stratejileri için iyidir.


- **Global Content Delivery Network (CDN): CloudFront**
	- Uygulamanın bir bölgesini AWS Edge lokasyonlarıyla değiştirmek için kullanılır.
	- Sık gelen requestleri cache'lemek için kullanılır.

- **S3 Transfer Acceleration:**
	- S3 üzerindeki global yükleme ve indirmeleri hızlandırmak için kullanılır.

- **AWS Global Acceleration:**
	- Global uygulama erişilebilirliği ve performansını arttırmak için kullanılır.