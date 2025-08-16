
## Kubernetes Nedir?

- Docker konusundan bahsetmiştik, Docker üzerinde container'lar oluşturup uygulamalarımızı dağıtabiliyorduk ancak uygulamamız büyüdüğü zaman tek bir container yeterli gelmeyebilir ve birden fazla container oluşturmak zorunda kalabiliriz. Bunu manuel bir şekilde yapmak zordur, bu ve bunun gibi birçok soruna Kubernetes cevap verir.
- Neden Kullanırız?
	- **Container yönetimi:** Birden fazla container'ı tek başına yönetmemiz zordur.
	- **Otomatik Ölçeklendirme:** Trafik arttığında uygulama da otomatik olarak büyür, yeni container'lar başlatmak gerekebilir.
	- **Yük Dengeleme:** Container'lar arasında yük dağıtımını sağlar.
	- **Otomatik Onarım:** Arızalanan container'ları yeniden başlatır, sağlıklı hale gelene kadar yeniden kopyalar 


## Amazon EKS (Elastic Kubernetes Service)

- Tam yönetilen bir kubernetes servisidir.
- **EKS Avantajları:**
	- AWS üzerinde kubetnetes cluster kurmayı ve yönetmeyi kolaylaştırır.
	- AWS servisleri ile entegrasyonu kolaydır.
	- 