
## Vertical Scalability

- Varolan bir sistemi büyütmek için o sisteme ait olan donanımı geliştirmek anlamına gelir.
- Örneğin bir veritabanımız var, daha fazla alana ihtiyaç duyuyorsak elimizdeki disk kapasitesini arttırırız veya işlem yapan bir uygulamamız varsa bu makinedeki RAM miktarını arttırarak veya CPU'yu daha çok çekirdekli bir CPU ile değiştirerek bunu sağlayabiliriz.
- Dağıtık olmayan sistemler için uygundur.
- Donanımla sınırlı olduğu için belirli bir sınırı vardır, sınırsız genişleme söz konusu değildir.


## Horizontal Scalability (Elasticity)

- Varolan sistemi büyütmek için instance sayısını arttırarak yapılan büyüme işlemidir.
- Dağıtık işlemler için uygundur, yük farklı instancelara dağıtılır.
- Büyüme teorik olarak sınırsızdır, ekleyebileceğimiz kadar instance ekleyebiliriz.
- Yönetimi ve bakımı vertical scalability'e göre daha zordur.
- Modern web uygulamaları gibi örnekler verebiliriz.


---

## High Availability

- Yüksek erişilebilirlik, AWS özelinde uygulamanın aynı anda birden fazla AZ içerisinde bulunmasıyla ifade edilir.
- Amaç uygulamanın doğal afetler veya diğer nedenlerden ötürü kesintisiz olarak çalışmasıdır.
- Örneğin uygulamamız 2 AZ'de çalışıyorsa ve 1 AZ'de problem meydana gelirse, diğer AZ üzerinden işlemler yürütülebilmeye devam edilir.

---

## Hight Availability & Scalability for EC2

- EC2 özelinde:
	- Dikey ölçekleme (Vertical Scaling):
		- Instance boyutunu değiştirmekle mümkündür.
		- Örn: t2.nano - 0.5 G RAM, 1vCPU'den u-12tb1.metal - 12 TB RAM, 448 vCPUs'a geçilmesi bir vertical scalability örneğidir.
	- Yatay Ölçekleme (Horizontal Scaling):
		- Instance sayısını arttırmakla mümkündür.
			- Auto Scaling Group
			- Load Balancer
	- Hight Availability:
			- Instance'ları aynı uygulama için çoklu AZ üzerinde çalıştırarak yapılır.
				- Auto scaling group multi AZ
				- Load balancer multi AZ


---

## Scalability vs Elasticity and Agility

#### Scalability
- Bir sistemin daha büyük bir yükü kaldırabilmesi için vertical (dikey) veya horizontal (yatay) olarak büyüyebilmesi anlamına gelir. 

#### Elasticity
- Sistem ölçeklenebilir (scalable) olduğu zaman, yüke göre sistemin otomatik ölçeklendirilebilmesi anlamına gelir.

#### Agility
- Kaynakları sağlamak haftalar, aylar almayacak sadece bir tık uzağında bu işlemleri hızlı bir şekilde halledebileceksin anlamına gelir.


