
## AWS Cloud Integration - Summary

- **SQS (Simple Queue Service)**
	- Uygulamaların birbirleriyle haberleşmeleri sırasında uygulamaları birbirinden bağımsız hale getirmek amacıyla kullanılır.
	- Mesaj gönderen uygulama ve alan uygulama bulunur, alan uygulamaya ulaşmadan önce mesajlar bir kuyruk içerisinde tutulur. Alacak uygulama mesajları pool ederek kendisine çekebilir.
	- Standart ve FIFO şeklinde çözümleri bulunur, standart ile gönderilen mesajların alınırken hangi sırayla alındığı garanti edilemez, FIFO (First in First Out) çözümde ise mesajlar gönderilme sırasına göre alınır.
	- Producer (mesajı oluşturan), Consumer (mesajı alan, tüketen); **decoupling** (ayrıştırma) sayesinde birbirlerinden bağımsız çalışır.
	- Mesajlar en az bir kere teslim edilir, standart versiyonda mesaj duplicate olabilir.
	- **Örnek:** Bir alışveriş uygulamasının satın alma ve kargo oluşturma servisleri arasında queue oluşturulabilir, kullanıcının her siparişi sonrasında queue üzerine oluşturulan sipariş ile ilgili detaylar gönderilebilir. Böylece aynı anda birçok sipariş verilebilir, veri akışı sağlanır. Uygulamalar birbirlerine bağlı olmaktan kurtulur gönderen veya alan uygulama çökse bile queue ayakta kalır, böylece kaldığı yerden devam edebilir.

- **Keywords:** Messaging, Queue, Decoupling


- **SNS (Simple Queue Service)**
	- SQS servisi iki uygulama arasında çalışır, SNS ise pub/sub mantığına göre çalışır. Mesajı gönderenler "publisher", alanlar ise "subscriber". Bir **olay tetiklendiğinde** "subscriber" olanlar bundan haberdar olur.
	- Subscriber'lar: Email, Lambda, SQS, HTTP, Mobile Applications gibi uygulamalar olabilir.
	- Birden fazla publisher, birden fazla subscriber olabilir; birebir ilişki yoktur.
	- Gerçek zamanlı bildirimler için uygundur.

- Keywords: pub/sub, fan-out, push, subscribers, scalable, event-driven


- **Kinesis Amazon DataStream**
	- Gerçek zamanlı veri akışı olan uygulamalar için uygundur.
	- Veriyi alma, işleme ve analiz etme işlemleri için uygundur.
	- Data Firehose ile birlikte çalışarak diğer AWS servislerine veri akışı sağlanabilir.
	- Kaynaklardan veri toplanır, DataStream üzerinde işleme ve analiz gerçekleştirilir, data firehose sayesinde aktarım yapılır.

- **Amazom MQ**
	- SQS ve SNS haricinde kullanılabilecek bir servistir, bu servislerden farklı olarak standart kuyruk protokolleri (OpenWire, MQTT, AMQP) gibi protokolleri AWS çatısı altında çalıştırmak için kullanılır.
	- Hali hazırda mesajlaşma kuyruk altyapısı olan şirketler, mevcut altyapılarını AWS çatısı altına taşımak isterlerse kod düzenlemesi yapmadan hızlı bir şekilde geçiş yapabilmeleri için vardır.
	- RabbitMQ ve Apache ActiveMQ destekleri vardır.
	- SQS ve SNS cloud-native çözümlerdir, Amazon MQ mevcutl sistemlere uyumluluk için geliştirilmiştir.

	- Keywords: managed message broker, ActiveMQ, RabbitMQ, open protocols (JMS, AMQP, MQTT), migration, compatibility





