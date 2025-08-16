
## AWS Other Computer - Summary

- **Docker:**
	- Sanallaştırma yöntemi, işlemlerin sanallaştırılması işlemi.
	- Portable, lightweight, resource efficient way for virtualization
	- Uygulamanın çalışacağı ortama göre bir Docker Image yaratılmalı.
	- Docker file -> Docker Image -> Build -> Docker Container -> Run -> Application
	- Host OS -> Docker Deamon (Engine) -> Applications
		- Uygulamaların hepsi Host olduğu OS'in kaynaklarını kullanıyor.
		- Kaynak paylaşımı gibi işlemleri, docker engine üstleniyor.


- **Virtual Machine:**
	- Sanallaştırma yöntemi, donanımın sanallaştırılması.
	- HW -> HyperVisor -> Multiple OS -> OS's runs applications
	- Pahalı bir yöntem ancak full kontrol elimizde, server üzerinde varolan donanımın sanal bilgisayarlar oluşturularak paylaştırılması üzerine yapılıyordu.


---

- **ECS(Elastic Container Service):**
	- AWS üzerinde container'ları EC2 instance'ları başlatarak çalıştırabilmemizi sağlıyor.


- **ECR(Elastic Container Repository):**
	- AWS üzerinde private bir container deposu.

- **AWS Batch:**
	- Toplu iş yüklerini yapmak, planlanan işleri yapmak için kullanılıyor.
	- Job queue'ları içerisinde Job'lar bulunduruyor, Job'lar belirli öncelik sırasına göre gerçekleştiriliyor.
	- EC2 instance'ları veya Fargate üzerinde işlemler yapılıyor.

- **AWS Lightsail:**
	- AWS servislerinin cloud bilgisine sahip olmayan kullanıcılar için hızlı bir şekilde bir şeyler ortaya koyabilmeleri için ortaya çıkarılmış bir servis.
	- Basitleştirilmiş AWS


---


### AWS Lambda - Summary

- Function as a Service (FaaS)
- Billing (Faturalandırma):
	- Atılan request (istek) başına ödeme
	- Çalışılan duration (süre) başına ödeme -> By time run x RAM provisioned
- Supports many programming languages
- Çalışma süresi 15 dakika.
- Kullanım Örnekleri:
	- S3 üzerine upload edilen bir resim hakkındaki metadataların çıkarılması
	- CRON Job'lar işletmek


- **API Gateway:**
	- Serverless API'ler oluşturmak istiyorsak.
	- AWS servislerini Client üzerinden kullanılabilir hale getirmek istiyorsak.
	- Serverless bir servistir.


