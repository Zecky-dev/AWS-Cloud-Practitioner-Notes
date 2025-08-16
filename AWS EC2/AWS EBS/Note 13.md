
## EC2 SSH

SSH -> Mac, Linux, Windows >=10
Putty -> Windows<10, Windows >=10
EC2 Instance Connect (Web browser) -> Mac, Linux, Windows<10, Windows>=10

EC2 instance'ları içerisine access key ve private access key değerlerini aws configure etmek için girmemeliyiz, bu instance'a bağlanan herhangi birisi bu bilgileri kolayca elde edebilir.
EC2 instance'lara roller atayarak istediğimiz işlemleri yapabilmeyi sağlayabiliriz, oluşturduğumuz rolü EC2 instance'ına bağlarız ve kullanabiliriz.

## EC2 Instance Purchasing Options

#### On Demand
- Pay for what you use (Ne kullanıyorsan onun için öde):
	- Linux ve Windws - Her saniye için faturalandırılırsın
	- Diğer bütün işletim sistemleri - Her saat başı faturalandırılırsın
- En fazla masrafa sahip olan türdür ancak ön ödemesi yoktur.
- Kısa süreli işler, ani trafik akışı için kullanılmalıdır.
- Test, geliştirme veya PoC (Proof of Concept) ortamları

#### Reserved Instances

- 1 yıl veya 3 yıl süreli taahüt
- %72'ye varan indirimli fiyat
- Sürekli çalışan uygulamalar için ideal
- Uzun süreli sabit iş yükleri (veritabanı, backend API sunucusu, web sunucusu vs..)
- Production ortamı

Standart Reserved -> En yüksek indirim, esneklik yok
Convertible Reserved -> Daha esnek; instance türü, OS değiştirilebilir.
Zaman Aralığına Göre -> Belirli saatlerde çalışacak şekilde ayarlanabilir.

- Ön ödemesi yok, saatlik ödersin (en düşük indirim) [No upfront]
- Kısmi ön ödeme [Partial Upfrond]
- Tam ön ödeme (en yüksek indirim) [All Upfront]

- Reserved Instance Marketplace alanında fazla alan satın alabilir veya satabilirsin.


### Spot Instances (Boş Kapasiteyi Açık Artırma ile Kiralama)
- AWS'in boşta kalan kapasitesini %90'a varan indirimle kullanabilirsin.
- Ancak AWS kapasiteye ihtiyaç duyarsa 2 dakikalık uyarı ile instance'ı sonlandırabilir.

- Kesintiye toleranslı işler için uygundur. (Video encoding, Big Data, Dağıtık İşlem - Distrubuted workloads)
- Container tabanlı sistemler (ECS + Fargate + Spot)

- Verilerin instance store'da olmaması önerilir (EBS kullanımı önerilir),
- Uygulamanın yeniden başlatılabilir olması gerekir.


### Saving Plans

- Compute kullanımına %66'ya varan indirim sağlar.
- EC2 dışında AWS lambda, fargate gibi servislerle de çalışır.
- Belirli bir cokmpute harcamasına taahüt verirsin (Örn: Ayda 100$ compute usage)
- Belirli bir aile ve AWS bölgesi için kullanılabilir (M5 tipinde us-east-1 bölgesinde olsun gibi..)

### Dedicated Hosts

- Tüm fiziksel sunucuyu sana özel olarak ayırır.
- Lisan uyumluluğu ve regülasyon gereksinimleri için uygundur. (Windows Server, SQL Server gibi)

- Lisans yönetimi gereken durumlar
- Güvenlik / Uyumluluk sebebiyle fiziksel izolasyon isteyen firmalar
- En pahalı opsiyondur
- On-Demand veya Reserved olarak kullanılabilir


### Dedicated Instances

- Aynı fiziksel sunucuda başka müşteriler olmaz.
- Donanım düzeyinde yalıtılmıştır, ama fiziksel host'u kontrol edemezsin.


### Capacity Reservations

- Belirli bir instance türü için kapasiteyi rezerve edersin.
- On-demand fiyatlandırma uygulanır ama garanti kapasite sağlar.
- No time commitment (create/cancel everytime)
- EC2 instance'ını çalıştırmasan bile alan ayırdığın için ücret ödemeye devam edersin.



Geliştirme, test -> On-Demand, Spot
Sabit çalışan prod ortam -> Reserved Instance veya Saving Plans
Big Data, AI training -> Spot
Kritik iş yükü + kapasite garantisi -> Capacity reservation
Lisan uyumlu özel sunucu gerekliyse -> Dedicated Host


### Hotel Anolojisi Üzerinden Karşılaştırma

##### On-Demand
İstediğimiz zaman hotelde kalabiliyoruz, ve tam fiyatı ödüyoruz.

##### Reserved
Eğer uzun bir süre hotelde kalacaksak ve bunu planladıysak bu durumda bunu kullanırız.

##### Saving Plans
Belirli bir süre kalmak için her bir saat için belirli bir ücret öderiz fakat kaldığımız süre boyunca hotelin istediğimiz odasında kalabiliriz, oda değiştirebiliriz.

##### Spot Instances
Odalardan biri boş olduğu için bizi içeri alırlar ama daha çok ödeyen birisi olursa odadan atılabiliriz.

##### Dedicated Hosts
Otelin tamamına sahip oluruz ve istediğimiz her odada kalabiliriz.

##### Capacity Reservations
Otelin bir odasını kiralarız orda kalsak da kalmasak da parayı öderiz ancak oda bize ait olur.























