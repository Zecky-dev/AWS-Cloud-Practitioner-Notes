
## AWS Cloud Integration

- Birden fazla uygulamayı deploy etmeye bağladığımızda bu uygulamaların birbirleriyle iletişim kurmaları gerekebilir
- İletişim iki farklı çeşitte gerçekleşir.


1. **Synchronous Communication (Application to Application)**
	- Uygulamalar birbirleriyle doğrudan iletişim halindedir.
	- Senkronize şekilde iletişim kurarlar.
	- Satın alma servisi ve Kargolama servisi uygulamalarının birbirleriyle konuşması örnek olarak gösterilebilir.


2. **Asynchronous Communication (Application to queue to Application)**
	- Uygulamalar doğrudan iletişim halinde değildir, bir uygulama diğer uygulamanın oluşturduğu kuyruk üzerinden diğer uygulamayla iletişime geçer.
	- Örneğin satın alma servisi ve kargolama servisi arasındaki iletişimin sipariş kuyruğu mantığına göre işlemesi örnek verilebilir, satın alma servisi her satın alma sonrası bir sipariş oluşturur ve siparişler kuyruğa eklenir. Kargo servisi de bu kuyruk üzerindeki işlemleri okuyarak işlem yapar.

---

Senkron iletişim yöntemi aynı anda birçok işlem yapılması gereken uygulamalar için uygun değildir. Bunun önüne geçmek için uygulamaları birbirinden ayırmamız gerekir.
Bu sorunu farklı yöntemler ile çözebiliriz:

1. SQS kullanarak: Kuyruk modeli
2. SNS kullanarak: alt üst modeli
3. Kinesis kullanarak: gerçek zamanlı veri yayınlama modeli

