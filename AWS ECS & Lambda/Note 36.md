
## Docker Nedir?

- Uygulamalarımızı deploy etmek için kullandığımız bir yazılım geliştirme platformudur.
- Uygulamalar konteynırlar (container) halinde tutulur ve herhangi bir OS altında çalıştırılabilir.
- Uygulamaların çalışması;
	- Hangi makinede olduğundan bağımsız
	- Uyumsuzluk sorunu olmadan
	- Daha kolay bakımı yapılabilir ve deploy edilebilir
	- Herhangi bir dille birlikte çalışabilir
- Konteynırlar, saniyeler içerisinde ayağa kaldırılabilir veya kapatılabilir.

Container = Uygulama + Uygulamanın çalışması için gerekli tüm ortam
- Container'lar ile birlikte uygulamamızı taşıyabiliriz.
- Container'lar her ortamda aynı çalışır, yani benim bilgisayarımda çalışıyordu ama prodda çalışmıyor derdine bir çözüm olarak yapılmış bir şey.


- Docker Image, Docker container'larını oluşturmak için kullanılan birer fotoğraf gibi çalışırlar. iso dosyaları gibi düşünülebilir. İçerisinde uygulama kodu, uygulamayı çalıştırmak için gerekli olan kütüphaneler, bağımlılıklar, işletim sistemi katmanı gibi yapılar bulunur.
- Aynı docker image'dan istediğimiz kadar container oluşturabiliriz.
- Docker run komutu ile docker image'ı çalıştırdığımızda bir docker container oluşur.
- Image değiştirilemez, eğer değiştirilirse yeni bir image oluşturulmuş olunur.

Docker file -> Docker build -> Docker Image -> Docker Run -> Docker Container

---

## Docker vs Virtual Machines

#### Virtual Machines


- Önceden her bir uygulama için bir server satın alınıyor ve kullanılıyordu, zamanla teknolojinin gelişmesi ile birlikte bu server'ların işlem gücü ve kapasitesi arttı. Bir server'da tek bir uygulama çalıştırmak maliyetli ve mantıklı değildi. Bu sebepten ötürü bir server'da birden fazla uygulamayı çalıştırmak amacıyla virtual machine (vm)'ler meydana geldi.
- VM'ler birden fazla uygulamayı tek bir server üzerinde çalıştırmayı amaçlayan bir teknoloji.
- VM en alt tabakada hardware (donanım)'ı barındırır, üstünde hypervisor bulunur.
- HyperVisor nedir?
	- Bir makinenin birden fazla sanal makineyi çalıştırmasına izin veren teknolojidir.
	- Paylaşılan makine donanımının yönetilmesi için kullanılırlar, yani elimizdeki makinenin gücünü farklı sanal makinelere doğru bir şekilde ayırmak için kullanılır.
	- Elimizdeki donanım elemanlarının ayrılması ve sanallaştırılması için kullanılır.
	- VMWare EXSI, Microsoft Hyper-V
- HyperVisor'ün üzerinde işletim sistemleri bulunur, bunlar sanal makinelerimizdir ve bunlar içerisinde uygulamalarımız çalışır.
- Hardware virtualization - Hypervisor
- İzolasyon, istediğimiz zaman, farklı OS'leri çalıştırmak istediğimiz zaman ve legacy uygulamalarda kullanabiliriz.
- Isolation of hardware, machine

###### Virtual Machine Dezavantajları

- Çok fazla disk alanı tüketiyor, her bir uygulama için bir işletim sistemi çalışıyor, bu da disk tüketimini arttırıyor.
- Sunucudan çok fazla RAM ve CPU gücü tüketimine sebep oluyor.
- Başlatmak yavaş, her bir işletim sisteminin başlaması gerekiyor.
- Her bir işletim sistemi için lisans ücreti ödenmesi gerekiyor.


#### Dockers


- Sanal makinelerin aksine docker içerisinde uygulamaları barındırır, tüm işletim sistemini değil.
- Uygulamalar container ismi verilen ve içerisinde uygulama dosyaları, kütüphaneleri ve uygulamanın çalışması için gerekli olan her şeyi paket halinde tutan yapılarda saklanır ve istenilen makinede rahatlıkla host edilebilir.
- Container yapıları aşağıdaki yapılardan oluşur (en alt tabakadan en üste doğru):
	- Server / Hardware
	- Operating System
	- Container Engine
	- Applications

- Mikroservisler oluşturmak için, hızlı bir geliştirme ortamı oluşturmak için ve daha az kaynak tüketimi istiyorsak kullanabiliriz.
- Operating system level virtualization
- Isolation of processes

##### Docker Avantajları

- Container'ler içerisinde uygulama kodu ve kütüphaneleri gibi daha küçük yapıları barındırdıkları için VM'lere göre oldukça düşük boyuttadırlar.
- Container'lar düşük boyutta oldukları için taşıması kolaydır.
- İşletim sistemi ve container engine işbirliği sayesinde en alttaki hardware uygulamalar arasında paylaştırılır.

##### Docker Dezavantajları

- Tek bir işletim sistemi üzerinde uygulamalar yer aldığı için bu işletim sisteminin çökmesi durumunda uygulamaların hepsi çökecektir.
- Her bir container çalışacağı işletim sistemine göre paketlenmelidir. (Linux ise linux'a göre, windows ise windows'a göre..)


VM'ler ve Docker birlikte kullanılabilir, VM üzerinde çalışan Docker Container'ları oluşturularak daha performanslı ve güçlü işler yapılabilir.



