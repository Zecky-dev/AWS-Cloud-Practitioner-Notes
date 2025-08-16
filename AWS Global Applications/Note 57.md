
## AWS Leveraging AWS Global Infrastructure Summary

- **Global DNS: Route 53**
	- Alan adları satın alabiliriz.
	- Trafiği instance'lar arasında dağıtabiliriz.
	- Kullanıcıları minimum gecikme ile en yakın deployement noktasına yönlendirmek için idealdir.
	- IP adresi ve URL bağlantısının yapıldığı alandır.
	- Health check'ler ile yönlendirilen adresin sağlam olup olmadığı kontrol edilerek sağlıklı olan noktalara yönlendirme yapılabilir.
	- Routing to closest AWS deployement to reduce latency
	- Route 53 Failover Routing: Bir bölgenin patlaması durumunda diğer bölgelere yönlendirme işlemi

- **Global Content Delivery Network: CloudFront (CDN)**
	- Erişilen içeriklerin AWS Edge location'ları üzerinden cache'lenmiş bir biçimde erişilmesi sağlanır.
	- Her defasında ana kaynağa gitmeye gerek kalmadan en yakın uç nokta üzerinden belleğe alınmış veri getirilir, böylece gecikme azaltılır.
	- S3 servisi ile birlikte kullanılabilir.
	- DDoS koruması için AWS Shield ve WAF ile entegre çalışır.
	- Genelde statik içerikleri serve etmek için mantıkıdır. (Resim, video..)

- **S3 Transfer Acceleration**
	- S3 üzerindeki upload ve download hızlarını arttırmak için kullanılan yöntemdir, aynı şekilde en yakın edge location üzerinden indirme ve yükleme işlemleri yapılarak daha hızlı işlem yapılması sağlanır.

- **AWS Global Infrastructure**
	- AWS Global altyapısını kullanarak istekleri yönlendirme işlemidir, istekler açık internet ağı üzerinden atlayarak gitmek yerine AWS'in özel ağ altyapısı üzerinden daha güvenli ve daha az gecikme ile gider.


- **AWS Outposts**
	- AWS servislerini on-premise serverlar üzerinde kullanmak için yapılan uygulamadır.
	- Şirket sunucularına AWS servisleri yerleştirilir ve lokal olarak işlem yapma desteklenmiş olur.
	- Veri güvenliğinin önemli olduğu durumlarda, lokal işlem gücünün gerektiği durumlarda kullanılır.
	- Rack ismi verilen raflarda server sunucusu içerisine AWS hizmetlerini barındıran sunucu kurma işlemi yapılır ve kullanılır.
	- Hybrid cloud architecture'u uygulamak için tercih edilir.

- **AWS WaveLength**
	- Telekomünikasyon şirketlerinin 5G altyapısını kullanarak, bu altyapılara yakın noktalara kurulan AWS servisleri ile kullanıcıların direkt olarak AWS servisine hızlı bir şekilde bağlanması ve işlem yapması hedeflenir.
	- Real time uygulamalar, akıllı şehir uygulamaları, oyunlar gibi çok çok düşük gecikme gerektiren işlemler için kullanılabilir.

- **AWS Local Zones**
	- AWS Region'ları içerisinde AZ'ler içerir, bu Region'ların dışarısında fakat Region'lara yakın noktalarda konumlandırılan noktalar ile Region genişletilir ve uygulamamızı çok kullanan kullanıcının olduğu noktalara bu Local Zone'ları kurduğumuzda, configure ettiğimizde daha düşük gecikme ile uygulamalarımıza erişebilir olurlar.
	- Bütün AWS servisleri bulunmaz. (Subset of AWS Services)
	- Extensions of AWS Regions that bring compute, storage, and select services closer to large populations.


### Reasons Why We Should Create Global Applications

1- Decreased latency
2- Disaster Recovery
3- Attack Protection


