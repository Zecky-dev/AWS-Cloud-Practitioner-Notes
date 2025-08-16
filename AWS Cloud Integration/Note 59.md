
## Amazon SQS (Simple Queue Service)

- Mesaj iletme sistemidir, üreticiler ve tüketiciler bulunur.
- Üreticiler mesaj üretir, kuyruğa ekler. Tüketiciler mesajı alır, gerekli işlemi yapar daha sonra mesajı kuyruktan siler.
- AWS'in en eski servislerinden birisidir.
	- Tamamen yönetilen (Fully Managed), Serverless (Sunucusuz) servistir, uygulamaları birbirlerinden ayrıştırmak (decouple) için kullanılır.
	- Mesajların kuyrukta tutulma süresi minimum 4 gün maksimum 14 gündür, bu aralıkta mesajların kuyruktan çıkarılması gerekir.
	- Kuyrukta kaç mesaj olduğunun bir limiti yoktur.
	- Mesajlar tüketiciler (consumers) tarafından okunduktan sonra queue üzerinden silinir.
	- Düşük gecikme (<10ms paylaşma ve alma)
	- Tüketiciler (consumers) mesajlardaki işleri paylaşırlar ve yatay büyüme (horizontal scaling) yaparlar.

- Uygulamalar mesajları kuyruklara yazar, diğer uygulamalar ise bu mesajı okur. Böylece uygulamalar birbirlerinden ayrıştırılmış (decouple) olur.
- Uygulamalar birbirlerinden ayrıştırıldığı için uygulamalar arası bağımlılık azalmış olur.
- 

- Producer: Mesajı kuyruğa gönderen uygulama
- Queue: Mesajların geçici olarak tutulduğu yer
- Consumer: Mesajı kuyruktan alıp işleyen uygulama
- Visibility Timeout: Bir consumer mesajı okuduğunda belirli bir süre başka consumer'lar aynı mesajı göremez. İşlenmezse tekrar kuyruğa döner.

### SQS Kuyruk Türleri

1. **Standart Queue:**
	- Mesaj sırası garanti edilmez.
	- Aynı mesaj birden fazla kez gelebilir.
	- Sınırsız veri akışı

2. **FIFO Queue (First in first out queue)**
	- İlk giren mesaj ilk okunur.
	- Daha düşük veri akışı (saniyede 3000...30000 mesaj)

