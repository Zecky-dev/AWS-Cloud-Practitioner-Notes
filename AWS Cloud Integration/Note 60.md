
## AWS Kinesis

- Gerçek zamanlı büyük veri akışı (Real time big data streaming) uygulamalarında kullanılır.
- Herhangi bir kaynaktan gerçek zamanlı akışı olan bir veriyi toplama, işleme ve analiz etme işlemlerini yapmak için kullanılır. (Collect, Process, Analyze)

- **Amazon Kinesis Data Streams:**
	- Yüzlerce hatta binlerce kaynak üzerinden düşük gecikmeli olarak veri akışlarını toplamak için kullanılan servistir.
	- Örn: Bir siteye o anda kaç kişi giriyor, nerelere tıklıyor. Anlık olarak bunların verisini toplayabilir.

- **Amazon Data Firehouse:**
	- Kinesis Data Stream üzerinden topladığı verileri S3, Redshift, OpenSearch.. gibi servislere aktarır.


- Kinesis Data Streams: Veri Toplama
- Data Firehouse: Toplanan veriyi ilgili kaynaklara boşaltma


## AWS SNS

- Fully managed, pub/sub (publish/subscribe) mesajlaşma servisidir.
- Bir mesajı birden fazla alıcıya aynı anda göndermek istediğimiz durumlarda kullanırız.
- "Event publisher"'lar SNS topic üzerine mesaj gönderirler, topic üzerinden mesajlar "Event Subscriber" tarafından alınır.
- **SNS Subscriber Tipleri:** 
	- SQS, Lambda, Amazon Data Firehose, Email, SMS & Mobile Notifications , HTTP,HTTPS Services



## Amazon MQ

- Amazon MQ, tamamen yönetilen (fully managed) bir Message Broker Service'tir.
- Uygulamalar arasında mesajlaşmayı sağlayan (Apache ActiveMQ, RabbitMQ gibi) yazılımları çalıştırmayı sağlar.
- SQS ve SNS serverless mesaj servislerinden farklı olarak, MQ klasik mesajlaşma protokollerini (JMS, AMQP, MQTT, STOMP, OpenWire) destekleyerek uygulama kodunu tekrar değiştirmeye gerek kalmadan uygulamayı AWS üzerine taşımayı kolaylaştırır.

#### Neden Kullanılır?

- Mevcutta şirket sunucuları (on-premise) üzerinde çalışan ActiveMQ veya RabbitMQ gibi çözümler kullanılıyor olabilir, bunu uygulama kodunu değiştirmeden kolay bir şekilde migrate (göç) edebilmek için kullanılır.
- Birden fazla AZ üzerinde deploy edilebilir, bu sayede yüksek erişilebilirlik sağlanır.
- SQS ve SNS yalnızca AWS üzerindeki API'ler ile çalışırken, MQ standart protokollerin desteklenebilmesini sağlar.


