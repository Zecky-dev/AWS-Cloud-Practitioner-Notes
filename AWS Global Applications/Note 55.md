## AWS Outposts

- AWS çözümlerini on-premise sunucularda kullanmak için geliştirilmiş bir çözümdür.
- EC2, EBS, RDS.. gibi servisleri AWS üzerinde çalıştırmak yerine kendi sunucumuzda çalıştırırırz.
- Veri egemenliği veya yasal düzenlemeler sebebiyle verilerin yerel kalması gereken durumlarda, bulut ve yerel veri merkezi arasında hibrit bir mimari kurulmak istenen durumlarda kullanılabilir.
- EC2, EBS, S3, EKS, ECS, RDS, EMR gibi servisler on-premise sunucularda kurularak çalıştırılabilir.

##### Avantajları

- On-premise system içerisinde olduğu için daha düşük gecikme
- Yerel veri işleme
- Verinin korunması
- On-premise sunucudan cloud'a geçişi hızlandırır.
- Tamamen yönetilen bir servistir.


### AWS WaveLength

- 5G destekleyen Telekomünikasyon firmalarının 5G veri merkezlerinin yakınında AWS mini veri merkezleri bulunur.
- Uygulamamızı başlatırken bu veri merkezlerinin olduğu noktada başlatırız, böylece kullanıcı bulut üzerinden bir işlem yapacağı zaman uzak bir noktadaki sunucuya gitmeden hızlı bir şekilde işlem gerçekleştirebilir.
- 5G ağları vasıtasıyla çok düşük gecikmeler elde edilir.
- Gerçek zamanlı oyunlar, akıllı şehirler, AR/VR teknolojileri, interaktif canlı video yayınları gibi işlerde kullanılır.
- Bu mini veri merkezlerinde sorun olması durumunda ana veri merkezine yönlendirme yapılır.


### AWS Local Zones

- AWS işleme, depolama, veritabanı ve diğer seçili AWS servislerini daha düşük gecikmeli olarak sunmak için yakın noktaya konumlandırma işlemidir.
- AWS Region'unu genişletmek için kullanılan ek bölgelerdir.
- EC2, RDS, ECS, EBS, ElastiCache, Direct Connect.. gibi birçok AWS servisini destekler.
- Region içerisinde birden çok Availability Zone bulunur. Local Zone'lar AZ'ler gibi Region içerisinde değildir. Region dışarısındadır ancak Region'u genişleten bir yapıdadır.

##### Basit Analoji

- Region = Şehir
- AZ = Şehirdeki farklı semtler / veri merkezi grupları
- Local Zone = Ana şehrin dışında, kullanıcıya yakın küçük bir “uydu veri merkezi”

Örneğin Istanbul Region olsun, Fatih, Beşiktaş, Sarıyer AZ'ler olsun. Istanbul 3 AZ'yi kapsar. İstanbul dışarısında Istanbul'a yakın ancak istanbul içerisinde olmayan bir alan oluşturulur (local zone) ve Istanbul bölgesi genişletilir.