
## S3 Transfer Acceleration

- S3 üzerine dosya yükleme veya S3 üzerinden dosya indirme işlemleri için Edge location'lar kullanılarak işlemin hızlandırılması sağlanır.

- **Örn:** File in USA -> Edge location in USA -> S3 Bucket in Australia

## AWS Global Accelerator

- Bir sunucuya bağlanmak istediğimiz zaman açık internet (public internet) üzerinde paketler route edilerek (farklı noktalara yönlendirilerek) gelir. AWS Global Accelerator kullandığımızda ise kullanıcı en yakın AWS sunucusuna bağlanır, AWS ağı üzerinden giden paketler daha hızlı ve güvenilir olarak ulaşır.
- Uygulamanın erişilebilirlik ve performansını arttırır.
- Yönlendirme işlemini %60'a kadar daha performanslı yapar.

## AWS Global Accelerator vs CloudFront

- Her ikisi de AWS global ağını ve onun edge location'larını kullanırlar.
- Her iki serviste DDoS koruması için AWS Shield'ı kullanır.

- **CloudFront:**
	- Cache edilebilir içerikleri cache ederek performans kazanmamızı sağlar. (Resim ve videolar gibi..)
	- İçerik edge location üzerinde serve edilir.

- **Global Accelerator:**
	- Cache yok, paketleri edge location üzerinden bir veya birden fazla AWS Region üzerinde çalışan uygulamalara yönlendirme ile yapılır.
	- AWS Global ağı kullanılarak daha hızlı erişim sağlanır, normalde internet üzerinde paketler farklı noktalara route edilir, bu sürede paket kaybı yaşanabilir veya paket geç ulaşabilir. AWS Global Network'ü üzerinden gönderilen paketler daha güvenli ve hızlı bir şekilde karşıya ulaşır.
	- Statik IP adresi gerektiren HTTP istekleri için idealdir.