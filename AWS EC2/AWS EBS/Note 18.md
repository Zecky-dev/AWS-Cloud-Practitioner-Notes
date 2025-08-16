
# EC2 EFS (Elastic File System)

- Ağ tabanlı bir dosya sistemidir -> NFS (Network File System)
- Sadece Linux EC2 Instance'ları ile birlikte çalışabilir.
- Yüksek erişilebilirlik sağlar, EBS'e göre daha pahalıdır, disk limiti yoktur. Ne kadar kullan o kadar öde mantığı vardır.
- Aynı EFS'e birden fazla EC2 Instance'ı bağlanabilir, EBS'te ise her bir EBS yalnızca bir EC2 Instance'ına bağlanabiliyordu.


# EBS vs EFS

- EBS volume can only be attached one EC2 instance, EFS can be attached to multiple EC2 Instances at the same time.
- Aynı EBS farklı bir Instance'ta kullanılmak isteniyorsa öncelikle EBS'in snapshot'u alınır, sonrasında alınan snapshot ile farklı instance'lar oluşturulabilir.
- EFS Mount Target kullanılarak farklı Availability Zone içerisinde yer alan çok sayıda instance EFS'e doğrudan bağlanabilir.


# EFS IA (EFS Infrequent Access)

- EFS içerisinde kullanılan bir depolama sınıfıdır.
- EFS standart planına göre 92% daha düşük ücret kullanır.
- EFS IA'ı bir Lifecycle Policy ile etkinleştirilir, bu lifecycle'a bazı kurallar yazılır (örn: 60 gün boyunca kullanılmayan dosyalar EFS - IA'a taşınsın), bu arkaplanda otomatik olarak yapılır. Instance'ların dosyalara erişmesi kısmında bir değişiklik olmaz.


