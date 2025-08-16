
# Amazon EBS (Amazon Elastic Block Store)

- EC2 instance'larına network aracılığı ile bağlantı kurabilen depolama alanıdır.
- Bunu bir USB stick'i olarak düşünebiliriz, CCP düzeyinde her bir EBS Volume'ü (EBS Depolama Alanı) sadece bir instance'a bağlı olabilir.
- EBS'ler bulundukları Availability Zone (Kullanılabilir alan) içerisinde geçerlidir, farklı bir Availability Zone içerisinde kullanılamazlar.
- EC2 instance'ları da aynı şekilde Availability Zone içerisinde tanımlanırlar.
- EBS depolama çözümü, kalıcı veri depolamak için kullanılan bir çözümdür, EC2 instance'ı kapatılsa bile ulaşılabilir olmaya devam ederler.
- Bir EBS Volume'u bir EC2 instance'ından çıkarılıp diğerine takılabilir, USB olarak düşüneceğimizi söylemiştik.
- Eğer bir EBS'i bir AZ'den diğer AZ'ye taşımak istiyorsak öncelikle snapshot'u alırız daha sonrasında aktarma işlemini yaparız.
- Belirli kapasiteleri vardır (GB boyutu olarak, IOPS  (Input output operations per second)  ), bu kapasiteler belirli faturalandırmalar ile birlikte arttırılabilir, daha performanslı hale getirilebilir.
- Free tier içerisinde 30 GB bir EBS volume bize atanır.
- Aynı EC2 instance'ına birden fazla EBS aynı anda bağlanabilir, bir EBS sadece bir EC2 instance'ına bağlanabilir.
- EBS Volume'ü bir EC2 instance'ına bağlı olmak zorunda değildir, boşta da kalabilir.


- Root EBS Volume varsayılan olarak "Delete on Termination" işlemine sahiptir, yani bir EC2 instance'ı terminate edilirse Root EBS Volume silinir, bu davranışı EBS volume'lerini görüntülediğimiz ekran üzerinden değiştirebiliriz.



# EBS Snapshot
- EBS depolamasının yedeğinin alınması için kullanılan mekanizmadır.
- EBS depolamasının yedeği, başka bir Availability Zone içerisinde çalışan EC2 instance'ına EBS volume içerisindeki depolama alanını aktarmak için kullanılır.
- Snapshot alınmadan önce EBS volume'u attach olduğu EC2 instance'ı üzerinden detach edilmelidir. (Sağlıklı yöntem)
- Alınan backup, başka bir bölgede oluşturulan EBS volume'e transfer edilir ve o bölgedeki EC2 instance'ı tarafından kullanılmaya devam edilebilir.


# EBS Snapshot Features

## Snapshot Archive

- Bir snapshot'u archive tier'e alabiliriz, bu 75% daha ucuzdur.
- Bu archive içerisinden snapshot'u geri almak, 24 ila 72 saat arasında bir süre gerektirir.

## Recycle Bin for EBS Snapshots

- Yanlışlıkla silinen EBS snapshot'ları güven altında tutmak için belirli kurallar set edilebilir.
- 1 günden 1 yıla kadar silinmemesi garanti altına alınabilir.
- Recycle Bin için retention rule oluşturulur, bu oluşturulan recycle bin'in silinmiş snapshotları ne kadar süreyle tutması gerektiğini belirleyen kurallardır.



