
## Cloud Computing Tipleri
---

### **Infrastructure as a Service (IaaS)**

- Türkçesi hizmet olarak altyapıdır.
- Altyapı için gerekli olan fiziksel donanımları satın almak yerine ihtiyaç duyulan; sunucu, depolama, ağ ve diğer altyapı kaynaklarını servis sağlayıcısından kiralar.

- **Application, Data, Runtime, Middleware, O/S bizim tarafımızdan yönetilir.**
- **Virtualization, Servers, Storage ve Networking hizmet sağlayıcısı (AWS) tarafından yönetilir.**

#### **AWS IaaS Sunma Yolları**

- **Amazon EC2 (Elastic Computing Cloud):**
	- Sanal sunucular sağlar, istenilen işletim sistemi ile sunucu oluşturulabilir.
	
- **Amazon EBS (Elastic Block Store)**
	- EC2 sunucuları için depolama sağlar.

- **Amazon VPC (Virtual Private Cloud)**
	- Kendi özel ağ yapımızı oluşturmamızı sağlar.

- **Amazon S3 (Simple Storage Service)**
	- Obje tabanlı bir veri depolaması sunar, verilerin yedeklenmesini sağlar.

- **ELB (Elastic Load Balancing)**
	- Trafiği sunuculara dağıtarak yük dengelemesi yapar.


- Donanım satın almazsın.
- Fiziksel sunucu yönetimiyle uğraşmazsın.
- Kullandığın kadar ödersin.

#### **AWS Dışındaki Örnekler**

- GCP
- Azure
- Rackspace
- Digital Ocean
- Linode

---

### **Platform as a service (PaaS)**

- Türkçesi hizmet olarak platform'dur.
- Uygulama geliştirmek isteyenler için gerekli olan altyapıyı, işletim sistemini, veritabanını ve uygulama çalıştırma ortamını bir arada sunan hizmet türüdür.
- Donanım, işletim sistemi, kurulumlar, yama güncellemeleri gibi işlemlerin bulut üzerinde yapılmasını sağlar.

- **Application, Data bizim tarafımızdan yönetilir.**
- **Runtime, Middleware, O/S, Virtualization, Servers, Storage ve Networking hizmet sağlayıcısı (AWS) tarafından yönetilir.**


- Uygulama geliştiricilerine gerekli altyapıyı ve kurulumları düşünmeden uygulama geliştirmelerine yardımcı olur.
- Otomatik ölçeklendirme sağlar.
- CI/CD desteği sağlar.
- Versiyon kontrolü, hata izleme gibi araçlara entegre olabilir.
- Web tabanlı bir arayüzle yönetilir.


#### **AWS PaaS Sunma Yolları**

- **AWS Elastic Beanstalk**
	- Uygulamanı yüklersin (NodeJS, python, java..) ve sunucu, ağ, veritabanı gibi işlemler otomatik halledilir.

- **AWS Lambda**
	- Kodunu yüklersin, altyapıyı düşünmeden otomatik çalıştırılır.

- **AWS App Runner**
	- Docker container'larını çalıştırmak için tam yönetilen bir platform sunar.

- **Amazon Lightsail**
	- Wordpress, LAMP stack gibi hazır paketlerle gelir; basitleştirilmiş PaaS ortamı gibi çalışır.

### AWS Dışındaki Örnekler

- Heroku
- Google App Engine
- Windows Azure

---

### **Software as a service (PaaS)**

- İnternet üzerinden erişilen ve kullanıma hazır olan uygulamalardır.
- Kullanıcılar bu yazılımları kurmadan, güncellemeden veya altyapı yönetimiyle uğraşmadan doğrudan tarayıcı veya istemci üzerinden uygulamayı kullanırlar.


#### **AWS SaaS Sunma Yolları**

- Amazon Workmail
- Amazon Quicksight
- Amazon Chime
- AWS Marketplace
- Rokognition for Machine Learning

- Gmail, Slack, Dropbox, Notion, Figma, Zoom gibi uygulamalar örnek olarak verilebilir.
- Son kullanıcının kendi yazılımını geliştirmeden kullandığı yazılımlar SaaS yazılımıdır.

---


## AWS Cloud Fiyatlandırmaları
---

1. Compute
	- İşlem süresi kadar ödersin.

2. Storage
	- Depoladığın veri kadar ödersin.

3. Data transfer OUT of the Cloud
	- Dışarıya çıkan veri miktarı kadar ödersin, içeriye giren veri ücretsizdir.

