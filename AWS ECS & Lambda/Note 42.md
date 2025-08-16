
## AWS API Gateway

- AWS üzerinde fully-managed, serverless bir şekilde API'ler oluşturmak için kullanılan bir servistir.
- REST API ve Websocket API desteği bulunur.
- Client'lar (mobil, web, desktop uygulamaları gibi) ile arka uç uygulamaları (Lambda, EC2, DynamoDB) gibi servisler arasında bağlantı görevi görür.
- Scalable bir yapıya sahiptir, Cloudwatch ile loglama ve metrik takibi yapılabilir.

Client -> Request -> AWS API Gateway -> AWS Service -> API Gateway Response -> Client

AWS servisleri ile Client arasında proxy görevi görür, client uygulamaların doğrudan Lambda, EC2, DynamoDB gibi servislere erişimi bulunmaz.


- Serverless API oluşturmak gibi işlemler için kullanılabilir.



## AWS Batch

- Toplu iş yüklerini Cloud üzerinde ölçeklenebilir, ucuz bir şekilde yapmak istiyorsak kullanırız.
- EC2 instance'ları veya Fargate ile birlikte çalışabilir.
- Job: Toplu iş yüklerindeki her birim bir işe verilen isimdir.
- Job queue: Sıraya koyulmuş olan birim işlere denir.
- İş yüküne göre otomatik olarak ölçeklenir.
- Paralel veya ardı ardına gelen iş yükleri için ideal.
- **Kullanım amacı:** Büyük veri işleme, bilimsel simülasyon, video işleme gibi _uzun süreli ve yoğun işlem gücü_ gerektiren işler.


## AWS Batch vs Lambda

- Lambda tamamen serverless olarak çalışır, Batch EC2 instance ve Fargate ile çalışır bunlar da server instance'ları oluşturur bu sebeple serverless değildir.
- Lambda fonksiyonları için 15 dakika gibi kısa bir süre tanımlıyken Batch için bu süre daha fazladır.
- Lambda için geçici disk alanı miktarı düşüktür, Batch için EBS veya EC2 Instance Store gibi daha yüksek boyutlu depolama alanları kullanılabilir.
- Lambda sınırlı çalışma ortamına sahiptir, Batch docker container'ı içerisinde paketlendiği takdirde her çalışma ortamını destekler.