
## AWS XRay

- Uygulama içerisinde neler olup bittiğini izlemek (tracing), bir problem veya yavaşlık olduğu zaman hangi noktada olduğunu takip etmek için kullandığımız servistir.
- Mikroservis mimarisine sahip olan uygulamaların servisleri birbirlerinden ayrışmış durumdadırlar, monolitik yapıda olmadığı için tek tek uygulama loglarını incelemek gerekebilir. Bunun yerine AWS XRay kullanarak nerelerde darboğaz (bottleneck) olduğunu, bir request'in hangi yollardan geçtiğini, bu yollardan geçerken ne kadar süre harcadığını vs görebilmemizi sağlar.


- Örn: Kullanıcı butona basıyor -> API Gateway -> Lambda -> DynamoDB -> S3
	- Kullanıcı buradaki senaryoda sayfa çok yavaş çalışıyor dediği zaman elimizde Lambda, DynamoDB ve S3 katmanları yer alıyor. Buradaki yavaşlık olan noktayı tespit edebilmek için AWS X-Ray kullanırız.

### Sağladıkları

- Request Tracing -> Bir request'in başından sonuna kadar izlediği yolları takip eder.
- Service Map -> Request işlenirken hangi servisler üzerinde işlem yapıldığının haritasını çıkarır.
- Performance Analysis -> Nerde yavaşlık var, nerede darboğaz yapıyor onu tespit eder.
- Error Detection -> Hangi adımda hata oluşmuş, bunu tespit eder.

Anahtar kelimeler:   Distributed tracing service, identifying bottlenecks, debug production applications, visualize request flows


**ÖZET:** Uygulama çalışırken hangi noktalardan geçiyor, hangi servislere uğruyor. Performans sorunu varsa bu nerede gerçekleşiyor, hata varsa nerede gerçekleşiyor bunu bulmak için kullanılan servistir. Mikroservis tabanlı uygulamalar birbirlerinden ayrışık oldukları için hatayı bulmak zordur, burda işimizi görür.

