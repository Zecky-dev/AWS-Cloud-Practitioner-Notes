
## AWS ELB (Elastic Load Balancing)

- Elimizdeki uygulamanın trafiğini birden fazla EC2 instance'a dağıtarak uygulamamızı ölçeklendirmemizi, performansını arttırabilmemizi ve erişilebilirliğini yüksek tutabilmemizi sağlar.
- Örneğin bir EC2 instance'ında sorun çıkarsa, ELB trafiği diğer instance'lara otomatik olarak dağıtır, böylece kullanıcılar uygulamayı kesintisiz şekilde kullanabilir.
- Eklediğimiz her EC2 instance'ı ELB içerisine eklenir, böylece eklediğimiz instance'lara yük dağıtılmış olunur.
- Uygulama için tek bir erişim noktası (point of access - DNS) sunar.


## Load Balancer Çeşitleri

1. Application Load Balancer (HTTP/HTTPS only) - Layer 7
2. Network Load Balancer (ultra-high performance, allows for TCP) - Layer 4
3. Gateway Load Balancer - Layer 3
4. Classic Load Balancer - Layer 4 & Layer 7

##### Application Load Balancer (ALB)

- Layer 7 (Application Layer) üzerinde çalışır.
- HTTP/HTTPs, gRPC gibi web sitesi API, mobil uygulamalar gibi HTTP/HTTPs protokolünü kullanan yerlerde kullanılır.
- Gelen HTTP isteklerinin, URL, header, query, domain, path gibi bilgilerine bakarak uygun EC2 instance'a yönlendirir.
- ALB oluşturulduğunda AWS bir Static DNS ataması yapar, zeckynotes-alb-1234567890.eu-central-1.elb.amazonaws.com gibi.. bu ALB'nin dış dünyaya açık olan adresidir, DNS yönlendirmesi ile kendi domainimizi ALB DNS'ine yönlendirebiliriz.
- Paket geldi -> ALB -> EC2 instance'larına dağıtıldı.

##### Network Load Balancer (NLB)

- HTTP dışındaki, TCP/UDP/TLS gibi alt seviye protokollerle çalışan uygulamalarda kullanılır.
- Layer 4 üzerinde çalışır.
- Yüksek performanslı işler için (saniyede milyonlarca request gibi düşün.)
- NLB oluşturulduğunda ALB gibi değildir, ALB Static DNS adresi verir, NLB Static IP adresi (Elastic IP sayesinde) verir
- Paket geldi -> NLB -> EC2 instance'larına dağıtıldı.


##### Gateway Load Balancer (GWLB)

- GENEVE protokolünü kullanır.
- Layer 3 üzerinde çalışır.
- Gelen trafik öncelikle 3. parti güvenlik duvarı EC2 instance'larına yönlendirilir, trafik güvenliyse ilgili uygulamaya yönlendirme yapılır.

- Paket geldi -> GWLB -> Trafik analiz edildi -> Zararsız -> GWLB -> Uygulama


---

### Auto Scaling Group

- Otomatik olarak ölçeklenen instance group'ları oluşturmak için kullanılır.
- Örneğin bir uygulamamız var; bu uygulama sabah çok trafik alıyor fakat akşam saatlerinde buradaki trafik azalıyor. Bu durumda çok fazla instance'ı hala çalıştırmanın bir anlamı yoktur, auto scaling group sayesinde otomatik olarak instance eklenebilir ve çıkarabilir durumda oluruz.
- Load balancer ile ortak çalışır, load balancer gelen trafiği instance'lara dağıtıyordu, buradaki instance sayısı artıp azaldıkça load balancer yükü buradaki var olan instance'lara dağıtmaya devam eder.
- Sistemimiz çökmeyecek kadar performanslı ancak aşırı pahalı olmayacak kadar ucuz kalmış olur, tasarruf edilir.

- Minimum capacity, desired capacity, maximum capacity ayarları bulunur, minimum capacity min 1 instance olacak şekilde ayarlanabilir, desired capacity varsayılan olarak kaç instance açık kalsın istiyorsak onu yazarız (örneğin 2 yazarsak en az 2 adet instance açık kalacak şekilde ayarlama yapar, 2 instance'dan 1'i bozulursa 1 instance otomatik oluşturur), maximum capacity ise maksimum olarak oluşturulabilecek instance sayısıdır.


#### Auto Scaling Group - Scaling Strategies

- **Manual Scaling**
	- Manuel olarak min, max ve desired capacity ayarladığımız ayardır.

- **Dynamic Scaling**
  
	- **Simple / Step Scaling**
		- CloudWatch alarm tetiklenmesine bağlı olarak instance ekleme ve çıkarması yapabiliriz, örneğin CPU kullanımı %70 üzerine çıkarsa 2 adet yeni instance ekle.
		- CloudWatch alarmına bağlı olarak **belirli bir olay** gerçekleştiği zaman ölçeklendirme yapılır.

			- CPU %70'in üstüne çıkarsa 2 tane instance ekle
			- CPU %30'un altına düşerse 1 tane instance sil.

		  
	- **Target Tracking Scaling**
		- Örneğin ASC CPU'nun %40 ayarlarında kalmasını istiyorum.
		- Belirli bir değer aralığı belirleriz, AWS bunu takip ederek otomatik olarak instance ekler veya çıkarır.
		  
	- **Scheduled Scaling**
		- Belirli saat, gün aralıklarında kapasiteyi arttırıp azaltmak istiyorsak, örneğin kara cuma indirimlerinde çok fazla kişi aynı sisteme yüklenecektir, bu zaman aralığında instance sayısının fazla olmasını isteyebiliriz veya akşam saatlerinde uygulama az kullanılacaktır bu saatlerde instance sayısını azaltmak isteyebiliriz.
		  
	- **Predictive Scaling**
		- Makine öğrenmesi kullanarak gelecek trafiği tahmin ederek buna göre instance sayısı artırma azaltma yapar.


---


- **AWS Sticky Sessions**
	- Load balancer kullanıldığında kullanıcının tüm isteklerini aynı EC2 instance'a yönlendirmek için kullanılan yöntemdir.
	- Kullanıcı giriş yapar ve bir sticky session cookie'si atanır, bu cookie ile istek attığı her seferde aynı instance'a istek gönderilir.
	- Kullanıcının oturumunun bir sunucuda tutulduğu, başka sunucuya yönlendirilmesi durumunda oturumu bozacağı durumlar için kullanılır.

- **Auto Scaling Cool Down Period**

	- Scale-in, scale-out işlemleri instance'ın başlatılması veya durdurulması, CloudWatch metriklerinin güncellenmesi belirli bir süre alır.
	- Eski metriklere göre karar verilmesi durumunda yanlış scale-in, scale-out işlemlerinin yapılmasına yol açar, bunu engellemek için araya bir cooldown süresi koyulur (varsayılan olarak 3 dk)
	- Bu süre çok uzun veya çok kısa olmamalıdır.


- **Termination Policy**
	- Auto scaling yapılırken scale-in (instance sayısı azaltma) işleminde hangi instance'ın önce sonlandırılacağı ile ilgili sıralamayı belirlemek için kullanılan kuraldır.
	- Varsayılan olarak en çok instance'ı bulunan AZ'deki instance'lar tercih edilir, ikinci sırada bu AZ'ler içerisinde en eski launch time'ı olan instance tercih edilir ve instance sonlandırılır
	- -> Instance sonlandırma -> AZ instance sayılarına bakılır, max olan bulunur -> En eski launch time'a sahip olan instance sonlandırılır.


---


- **Lifecycle Hooks**

	**Lifecycle Hooks**, bir EC2 instance'ı Auto Scaling grubu tarafından başlatılırken veya sonlandırılırken **bu işlemi duraklatmanı** ve **özel işlemler yapmanı** sağlayan bir AWS özelliğidir.

### 🔄 **Kullanım Senaryoları:**

1. **Başlatma sırasında (`launching`)**:  
    Instance daha "InService" durumuna geçmeden önce, bazı konfigürasyonlar, yazılım kurulumları, güvenlik yamaları vs. yapılacaksa, burada lifecycle hook ile bu işlemleri tanımlayabilirsin.
    
2. **Sonlandırma sırasında (`terminating`)**:  
    Instance silinmeden önce:
    
    - Logları başka yere aktarmak
        
    - Veritabanına bilgi yazmak
        
    - Cleanup (temizlik) işlemleri yapmak  
        gibi şeyler için kullanılır.


---




-> Health Check configuration is part of Target Groups not Load Balancer itself. 


