
## AWS Cloud Monitoring - Summary

- **CloudWatch:**
	- Metrics: AWS servislerinin metrikleri ve faturalandırma metriklerini görüntüleyebiliriz.
	- Alarms: Belirli durumlara göre otomatik bildirim gönderimi, EC2 action'u gerçekleştirme, metriğe dayalı SNS oluşturma
	- Logs: EC2 instance, Lambda functions, servers üzerinden log toplama
	- Events (EventBridge): AWS servislerindeki gerçekleşen aksiyonlara karşılık bir şeyler yapma, belirli rutinlerde işlemler yapma

- **CloudTrail:**
	- AWS hesabı üzerinden yapılan bütün işlemlerin takibi için kullanılan servis.
	- Yapılan API çağrıları vs. buradan görüntülenebilir.
	- Buradaki logları daha kalıcı kullanabilmek için CloudWatch Logs veya S3 üzerine loglar aktarılır.
	- 90 gün varsayılan olarak loglar tutulur.

- **CloudTrail Insights:**
	- CloudTrail aksiyonlarına otomatize edilmiş analizler yapmayı sağlar.

- **X-Ray:**
	- Uygulamamız özellikle mikro servis mimarisindeyse uygulamalar birbirlerinden ayrışmış (decouple) durumdadır. Uygulamanın bir noktasında meydana gelen bir sorunu tespit etmek için bütün servisleri teker teker incelememize gerek kalmadan, sorunun nerede olduğunu tespit etmek için kullanılabilir.
	- Yapılan isteklerin izlediği yol haritası çıkarılabilir.
	- Request tracing, service mapping

- **AWS Health Dashboard**
	- **Service Health:** AWS servislerinin genel sağlığını görüntüleriz, herkese açıktır.
	- **Account Health (Personal Health Dashboard):** Hesabımızda kullanmış olduğumuz AWS servisleri üzerindeki meydana gelen olayları görüntülememizi sağlar.

- **Amazon CodeGuru**
	- İki adet işlevi vardır, yazdığımız kodun statik analizinin yapılması ve pre-prod veya prod ortamda bulunan uygulamadaki performans sorunlarının görüntülenmesinin sağlanması sağlanır.
	- Code Review işleminde makine öğrenmesi algoritmaları kullanılarak kod üzerindeki bugların tespit edilmesi, kötü pratiklerin tespit edilmesi ve kod sağlığının iyileştirilmesi sağlanır.
	- Profiler ile birlikte pre-prod veya prod ortamda bulunan uygulamanın performansının izlenmesi sağlanır, optimize edilmesi gereken noktalar tespit edilir ve masraf optimizasyonu yapılması sağlanır.
	- Java ve Python dillerini destekler.


- **CloudWatch = Operasyonel monitoring (metrik, alarm, log, event)**
- **CloudTrail = Güvenlik & uyumluluk için kim, ne yaptı kaydı**
- **X-Ray = Uygulama içi tracing**
- **Health Dashboard = AWS servis sağlığı**
- **CodeGuru = Kod kalitesi + performans optimizasyonu**
