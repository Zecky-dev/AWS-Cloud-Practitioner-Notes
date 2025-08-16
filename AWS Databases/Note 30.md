
## AWS Databases

- Veritabanları veriyi yapılandırılmış şekilde tutmanın en iyi yoludur.
- Database üzerinde tutulan verilerde sorgular yapılarak istenilen veriye ulaşılabilir.
- Veri setleri üzerinde ilişkiler tanımlayabiliriz.


#### Relational Databases

- İlişkisel veri tabanları Excel tablolarına benzer, satır ve sütunlardan meydana gelir.
- Bu sütunlardan bazılarında başka tablolarla bağlantı kurmak için anahtar değerler bulunur.
- SQL dilini kullanarak query (sorgu) oluşturabiliriz.


#### NoSQL Databases

- İlişkisel olmayan veritabanlardır.
- Modern uygulamalarda daha çok tercih edilen yapıdır.
- Şemalardan oluşur, daha esnektir, daha ölçeklenebilirdir (horizontal scaling destekler, relational database'lerde bu olay zordur)
- Key-value, document, graph, in-memory database'ler bulunur.

##### NoSQL data example: JSON

- JSON: Javascript object notation
```javascript
{
	name: "Zekeriya",
	age: 22,
	cars: [
		"BMW",
		"Mercedes"
	],
	address: {
		city: "Istanbul",
		country: "Turkey"
	}
}
```


---


### Databases & Shared Responsibility AWS

##### AWS Sorumlulukları

- AWS farklı veritabanlarını yönetmek için bir arayüz sunar.
- Artıları:
	- Yüksek erişilebilirlik, yatay ölçeklemeyi kolaylaştırma
	- Otomatize edilmiş yedekleme ve geri getirme, operasyonlar ve geliştirmeler
	- İşletim sistemi yamaları AWS tarafından yapılır.
	- Görüntüleme ve alarm yapıları











