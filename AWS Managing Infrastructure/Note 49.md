## AWS Systems Manager (SSM)

- Fully Managed resource management service (Tamamen yönetilen kaynak yönetimi servisidir.)
- AWS kaynaklarını tek bir noktadan yönetmeyi, otomatikleştirmeyi ve izlemeyi sağlayan AWS servisidir.
- EC2, S3, RDS gibi kaynakların yönetiminde operasyonel katkı sağlar.
- EC2 instanceları üzerinde SSH kullanmadan komut çalıştırma, patch yönetimi, envanter toplama gibi işlemler yapılabilir.

**Kullanım Örnekleri:**

- Sunuculara doğrudan bağlanmadan komut çalıştırmak istiyorsak.
- İşletim sistemi güncellemelerini topluca yapmak istiyorsak.
- Hangi Instance'da hangi yazılım kurulu gibi bilgileri almak istiyorsak.
- Gözlemleme işlemlerini yapmak istiyorsak (CloudWatch kullanarak gibi)

bu durumlarda kullanabiliriz.

- **Session Manager:** EC2 instance'larına SSH kullanmadan AWS management console üzerinden bağlanmamızı sağlar. SSH portu oluşturmamıza gerek kalmaz.
- **Run Command:** Birden fazla instance üzerinde aynı anda komut çalıştırmak.
- **Patch Manager:** İşletim sistemi güncellemelerini otomatik yapmak.
- **Inventory:** Kaynaklardan yazılım/donanım bilgisini almak.

- **ÖZET:** Bakım, güncelleme, izleme, komut çalıştırma, kaynak toplama, otomasyon işlemleri gibi işlemleri tek bir noktadan yapıyorsak AWS SSM kullanırız.
- SSM'in çalışabilmesi için SSM'in çalışacağı her makine içerisinde SSM Agent kurulu olması gerekir. EC2 instance'ları, on-premise server'lar gibi makinelerde SSM agent yok ise komut çalıştırma ve üstteki diğer işlemleri yapamayız.


---

### AWS SSM - Session Manager

- EC2 instance ve on-premise server'lara SSH portu kullanmadan güvenli erişimi sağlar.
- SSH port (22) açılmasına gerek kalmaz.
- User -> IAM Permissions -> Session Manager -> Executes commands on EC2 instances
- Linux, macOS, Windows destekler.
- Session log verisini S3 veya CloudWatch Logs'a gönderebiliriz.
- EC2 instance'larına geldiğimizde connect'e bastığımızda karşımıza Session Manager ile bağlanma seçeneği çıkıyor, eğer SSM'e uygun izinleri verdiğimiz bir role sahipsek bu durumda key pair olmadan da EC2 instance'ına bağlanabiliriz.


## AWS SSM - Parameter Store

- Konfigürasyon ve gizli anahtarlar için güvenli depolama alanı
- API Keys, passwords, configurations..
- Serverless olarak çalışır, kolay SDK'sı vardır.
- Erişim ayarlamalarını IAM ile yapabiliriz.
- Versiyon takibi ve şifreleme yapılabilir. (Opsiyonel)


- Automatic Rotation, Rotation every .. days = SSM Secrets Manager

- Non-secret: Parameter store





