
## AWS Route 53

- Fully Managed (tamamen yönetilen) bir DNS servisidir.
- DNS internetin telefon rehberi gibidir, telefon numaralarını hatırlamayız ancak kişi isimleri ile telefon numaralarına ulaşırız. Internet dünyasında ise IP adreslerini hatırlamayız fakat Domain Name (alan adını) hatırlarız.

#### Görevleri

1. **Alan adı kaydı**
	- Alan adı satın alabiliriz.
	- mywebsite.com -> gibi bir alan adı Route 53 üzerinden kaydedilir ve yönetilir.

2. **DNS Yönetimi**
	- Alan adımızı AWS'deki veya dışarıdaki bir sunucuya yönlendirebilirsiniz.
	- Örn: www.mywebsite.com -> 192.0.2.1

##### Route 53 Record Tipleri

- **A Record:**
	- Alan adını bir IPV4 adresine yönlendirir.

- **AAAA Record:**
	- Alan adını bir IPV6 adresine yönlendirir.

- **CNAME:**
	- Bir alan adını başka bir alan adına yönlendirir.

- **MX Record:**
	- E-posta sunucuları tanımlar.

- **Alias Record:**
	- AWS servislerine yönlendirme. (S3, CloudFront gibi..)


3. **Health Checks & FailOver**

	- Uygulamanın çalışıp çalışmadığı kontrol edilir.
	- Bir endpoint çalışmıyorsa başka sağlılklı bir endpointe yönlendirme yapılır.

4. **Routing Policies (Trafik Yönlendirme Kuralları)**

	1. **Simple Routing:** 
		- Tek bir IP'ye yönlendirme, health check yoktur.
		- URL'i göndeririz, bize IP adresini döner.

	2. **Weighted Routing:** 
		- Trafiği farklı sunucular (EC2 instanceları) arasında yüzdesel olarak dağıtma.
		- Load balancing var, health check var.

	3. **Latency-Based Routing:** 
	   - En düşük gecikme süresine sahip sunucuya yönlendirme
	   - Kullanıcıya en yakın olan server'a yönlendirme yapılır.
	   - Health check var.


	4. **Failover Routing:** 
	   - Sağlıklı olan sunucuya yönlendirme (Health check)
	   - Ana EC2 instance bulunur, yedek bir EC2 instance bulunur, health check yapıldıktan sonra ana EC2 instance'ı problemli ise yedek olana (failover) yönlendirme yapılır.
	   - Disaster recovery için yapılır.


> **Route 53 = Alan adı kaydı + DNS yönetimi + Trafik yönlendirme + Health check/failover.**

IP adresini bilmediğimiz ancak URL'ini bildiğimiz bir sunucuya erişmek için aşağıdaki adımlar izlenir:

1. Web tarayıcısından bildiğimiz URL'i yazarız ve DNS sunucusuna DNS request atarız.
2. DNS sunucusu bizim için URL'i IP adresine dönüştürür ve bize geri verir.
3. Bu IP adresini kullanarak sunucuya bir HTTP request'i atarız.
4. Sunucu ise bize bir HTTP response'u döner.


Route 53 üzerinde DNS Record oluşturarak EC2 instance IP'lerine yönlendirme yapabiliriz.
Örneğin A instance'ı oluşturduk ve public ip adresi 192.182.12.24 gibi bir adres olduğunu varsayalım, create dns record yapıp domain adresi için 192.182.12.24 bu adresi ekler isek, domain'e gidildiği zaman DNS çözümlemesi ardından 192.182.12.24 sunucusuna yönlenecektir.


