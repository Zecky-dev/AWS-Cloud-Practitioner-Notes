
## AWS Lambda

- Server kiralamadan veya yönetmeden kod çalıştırmak için kullanılan bir servistir.
- Serverless computing servisidir.
- Bazı eventler ile tetiklenen fonksiyonlar oluşturmamızı sağlar.
- Kodu yükler, tetikleyici belirlersin; gerisini AWS halleder.
- Ölçeklendirme otomatik olarak yapılır.
- Event-driven, auto scaling, integrate with AWS service like S3, serverless


1. EC2 instance oluşturduğumuzda:
	- Sürekli çalışmak zorundadır.
	- Limitli RAM ve CPU kapasitesi bulunur.
	- Kapasite yükseltmek istediğimizde manuel veya ASG ile birlikte yapabiliriz.


2. Lambda kullandığımızda:
	- Sanal fonksiyonlar oluştururuz - server yönetmemize gerek kalmaz.
	- Kısa çalışma süresi bulunur, EC2 instance'ı gibi sürekli çalışmak zorunda değildir.
	- İhtiyaç olduğunda çalıştırılır.
	- Ölçeklendirme otomatik olarak yapılır.


## Benefits of AWS Lambda

- Easy Pricing:
	- Her istek ve işleme başına para ödenir.
	- Free tier 1 million AWS Lambda requests, 400,000 GB of compute time
- Integrated with the whole AWS suite of services
- **Event-Driven:** AWS ihtiyaç duyduğunda fonksiyonlar dahil edilir.
- Birçok programlama dili ile entegre çalışır.
- AWS CloudWatch ile kolay izlenebilir
- Her fonksiyon için daha fazla kaynak almak kolaydır.
- RAM'i yükseltmek ayrıca CPU ve Ağ performansını da arttırır.

- NodeJS, Python, Java, C# (.NET core, powershell), Custom Runtime (Rust or GoLang)
- Lambda container image
	- Container Image must implement the Lambda Runtime API
	- ECS / Fargate is preffered for running arbitrary Docker Images


### AWS Use Case Examples

- **Serverless Thumnail Creation:**
	- Kullanıcı fotoğrafı S3'e upload eder.
	- Bir Lambda fonksiyonu çalışır ve fotoğrafı ölçekler.
	- Ölçeklenmiş fotoğrafı tekrar S3'e yükler, fotoğraf ile ilgili meta-data bilgilerini de DynamoDB'de saklar.

- **Serverless CRON Job:**
	- CRON Job belirli aralıklarla tekrarlanan işlere denir.
	- CloudWatch Events ile birlikte belirli saat aralıklarında AWS Lambda fonksiyonumuzu tetikleriz, istediğimiz kodu çalıştırırız.


### AWS Pricing

- İlk 1 milyon istek ücretsiz, ilk 400.000 GB/s işlem gücü ücretsiz.
- Her çağrı için para ödenir. (calls)
- Her süre için para ödenir. (durations)



