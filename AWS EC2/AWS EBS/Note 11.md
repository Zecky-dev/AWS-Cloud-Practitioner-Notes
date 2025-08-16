
## EC2 (Elastic Compute Cloud)

- AWS'in sunduğu popüler servislerden birisidir.
- IaaS servisidir.


### EC2 ile yapılabilecekler
- Renting virtual machines -  Sanal makineler kiralamak (EC2)
- Storing data on virtual machines - Sanal disklerde veri depolamak (EBS)
- Distruting load across machines - Yükü makinelere dağıtmak (ELB)
- Scaling services using auto-scaling group - Servisleri oto büyüme grupları ile ölçekleme (ASG)


**EC2 Sizing & Configuration**
Sanal makine oluştururken konfigüre edebileceğimiz ayarlar.

- OS (Operating System) - İşletim Sistemi
- How much computer power & cores (CPU) - İşlem gücü ve kullanılacak enerji
- How much RAM - Ne kadar bellek
- How much storage space - Ne kadar depolama alanı kullanılacak?
	- Network-attached (EBS & EFS)
	- Hardware (EC2 Instance Store)
- Network card: Speed of the card, public ip address (Kartın hızı, halk açık IP adresi)
- Firewall Rules: Security group
- Bootstrap script (configure at first launch): EC2 User Data


**Bootstrapping:**
- EC2 User Data script'i ile birlikte makine ilk açıldığı zaman çalışacak script kodlarını belirlemek mümkündür.
- Örnek makine (Instance) launch olduğunda sadece 1 defa çalışacak komutlardır.
- EC2 User Data script'leri aşağıdakileri yapmamıza izin verebilir:
	- Güncelleme yükleme
	- Yazılım yükleme
	- Internetten dosya indirme
	- Düşünebileceğimiz her şey...
- EC2 User Data script'i root user ile çalışır. (It has sudo rights)


## EC2 Instance Types

### General Purpose (Genel Amaçlı)
- Genel kullanım amaçlıdır, dengeli RAM, CPU ve ağ performansı sunar.
- Web sunucuları, küçük/orta çaplı veritabanları, geliştirme/test ortamları

- Örnek: t4g, t3, t3a -> Düşük maliyetli, CPU kredi sistemine dayanır.
- m7g, m6i, m6a, m5, m5a -> Daha güçlü ve sabit kaynak isteyen uygulamalar için x86 ve ARM versiyonları mevcut.


### Compute Optimized (C)
- Yüksek işlem gücü isteyen uygulamalar için tasarlanmıştır, CPU önceliklidir.
- Yüksek performanslı web sunucuları, bilimsel modellemeler, oyun sunucuları

- Toplu iş yükü (batch processing workloads)
- Media transcoding (Medya kodlama)
- High performance web servers (Yüksek performanslı web sunucuları)
- High performance computing (Yüksek performans işleme)
- Scientific modelling & machine learning (Bilimsel modelleme, makine öğrenmesi)
- Dedicated gaming servers (Oyun sunucuları)


- Örnek: c7g, c6g, c6i, c6a, c5 -> Yüksek frekanslı çalışan işlemci düşük bellek/cpu oranı. c7g arm tabanlıdır

### Memory Optimized (R,X,Z)

- Bellek yoğunluklu uygulamalar için kullanılır.
- Bellek içi veritabanları (Redis, Memcached), Büyük veri analizi, SAP HANA

- High performance, relational/non-relational databases
- Distrubuted web scale cache stores
- In-memory databases optimized for BI 
- Applications performing real-time processing of big unstructured data


Örnek: 
- r7g, r6g, r6a, r5 -> Yüksek bellek kapasitesi
- x2idn, x2iedn -> Daha fazla RAM isteyen özel iş yükleri için
- u-6tb1.metal, u-12tb1.metal -> Terabaytlarca RAM sunar, SAP sertifikalıdır.


### Storage Optimized (I,D)
- Yüksek depolama gerektiren uygulamalar için kullanılır.
- Yerel (Instance Store), NvMe SSD ile yüksek IOPS, throughput sunar.
- NoSQL veritabanları, veri ambaları, log işleme

- High frequency online transaction processing systems (OLTP)
- Relational & NoSQL databases
- Cache for in-memory databases (Redis)
- Data warehousing applications
- Distributed file systems

Örnek:
- i4i, i3, i3en
- d3, d2


### Accelerated Computing (Donanımsal Hızlandırmalı)

- GPU veya FPGA gibi özel donanım hızlandırıcıları kullanır.
- Makine öğrenmesi, derin öğrenme,, HPC(Yüksek performanslı hesaplama), video işleme

Örnek:
- p5, p4, p3: NVIDIA GPU'lar ile ML ve AI için optimize
- inf2: AWS Trainium ve Interntia çipleri ile inferrence işlemlerinde düşük maliyet
- g4, g4ad: Grafik işleme (render, oyun), ML için
- f1: FPGA tabanlı instance, donanım hızlandırmalı özel logic gerektiren işler için


### High Performance Computing (HPG)

- Ağ gecikmesi çok düşük olan, donanıma çok yakın çalışan türlerdir.
- Bilimsel hesaplamalar, finansal modelleme, mühendislik simülasyonları


- Örnek:
	- hpc6id, hpc6a: HPC iş yükleri için özel olarak tasalanmış
	- metal: Tam donanım erişimi gerektiren iş yükleri için.


### Burstable Instances (Geçici Performans Artışı)

- CPU kredisi biriktirir, gerektiğinde geçici olarak performans sunar.
- Düşük CPU kullanımı olan aralıklı uygulamalar, küçük web uygulamaları

- Örnek:
	- t3, t3a, t4g -> CPU kredisi bazlı. Ekonomik ve esnektir.

### Mac Instances

- MacOS çalıştırmak için gerekli özel instance türleridir.
- MacOS, iOS geliştirme

- Örnek:
	- mac1
	- mac2



# **Özetle**

1. General Purpose (T-M)
	- Genel amaçlı, CPU, RAM, ağ performansı dengeli
	- t3, m6g

2. Computed Optimized (C)
	- Hesaplama gerektiren işlemler için (CPU ağırlıklı)
	- c7g, c6i


3. Memory Optimized (R-X-U)
	- RAM ağırlıklı işlemler için
	- r6g, x2idn

4. Storage Optimized ( İ - D )
	- Depolama ağırlıklı işlemler için (IO işlemleri fazlaysa)
	- i3, d3

5. Accelerated Comping (P-G-F)
	- GPU/FPGA ağırlıklı
	- p4, g5, f1

6. High Performance Computing (HPC) (H-Metal)
	- Düşük gecikme, sanallaştırma yok, çıplak donanım
	- hpc6id, metal



### **EC2 Keypair**

SSH erişimi için kullanılan anahtar çiftidir. (public access key, private access key)

EC2 instance'ında availability zone vpc içerisinde bulunur.
EC2 instance'a giriş yapılırken RSA public/private key kullanılır.
EC2 Instance store geçici veri depolar (instance kapatılırsa, yeniden başlatılırsa veya terminate edilirse veri gider), EBS kalıcı veri çözümüdür.


VPC -> AWS servislerinde private bağlantı sağlar, genel internete çıkış için Internet Gateway gereklidir.

VPC Peering -> İki VPC'nin birbirleriyle haberleşmesi için kullanılır.
Elastic Load Balancer -> Trafiği birden fazla EC2 instance'ına dağıtmak için kullanılır.
Cloudfront -> CDN için kullanılır, EC2 ile bağlantısı yoktur.

EC2 instance başlatıldığında en az 1 securiy group otomatik olarak atanır.
Belirli saatlerde AWS servislerini açıp kapatmak için AWS EventBridge (Cloudwatch Events) kullanabiliriz.
EC2, IAM Role'leri kullanılarak EC2 instance'larına sadece belirli AWS servislerine erişim yetkisi sağlar.

AWS Cloudwatch ile EC2 instance'larının performansı ölçümleri yapılabilir
AWS CloudTrail ile EC2 instance'larının API aktivitelerini takip eder.
Elastic Load Balancer -> Trafiği birden fazla Availability Zone'lar arasında dengeler ve yüksek erişilebilirlik sağlar.

NAT Gateaway -> Private subnet içerisindeki EC2'ların internete çıkabilmesi için gereklidir
Internet Gateaway -> Public subnet içerisindeki EC2'ların internete çıkabilmesi için gereklidir.
Placement Group -> Düşük gecikme ve yüksek ağ bant genişiği gibi performansı arttıran faktörleri sağlamak için EC2 instance'ları AWS altyapısında fiziksel olarak gruplandırması sağlanır.
EC2 Metadata erişim URL -> 169.254.169.254
























