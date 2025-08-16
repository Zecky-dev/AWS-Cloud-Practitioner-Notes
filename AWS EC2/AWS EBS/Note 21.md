
# Summary - EC2 Instance Storage

### EBS Volumes

- Aynı anda sadece tek bir EC2 instance'ına bağlanabilen ağ sürücüleri.
- Belirli bir Availability Zone içerisinde kullanılabilir.
- EBS Snapshot'lar kullanılarak yedekleme ve farklı AZ'ler arasında EBS kullanımı sağlanabilir.


### AMI

EC2 Instance'ların modifiye edilmiş halidir, kullanıma hazır halde EC2 instance oluşturmak için kullanılabilir.


### EC2 Image Builder

Otomatik olarak AMI build, test ve distribute aşamalarını gerçekleştirmek için kullanılır.

### EC2 Instance Store

- EBS'ler gibi kalıcı depolama sağlamaz, EC2 Instance stop edildiğinde, terminate edildiğinde data kaybolur.
- Geçici depolama vs gibi işlemler için kullanılabilir.
- Yüksek performanslı donanımsal disklerdir, EBS'ler gibi ağ sürücüsü değildir.

### EFS

- Region tabanlıdır, AZ tabanlı değildir.
- Ağ dosya sistemidir, birden fazla region içerisindeki farklı instance'lar arasında dosya paylaşımı yapmak için kullanılır.
- Bir NFS yapısıdır.

### EFS - IA

- EFS içerisinde sık erişilmeyen dosyaların ayrıldığı alandır.
- EFS Standart'a göre daha az ödeme yapılır, erişim gerektiği zaman düşük bir ücretle erişim sağlanır.
- Lifecycle policy'ler belirlenerek hangi koşullarda dosyaların EFS IA altına taşınacağı belirlenir.

### FSx for Windows

- Windows için özelleştirilmiş NFS yapısıdır, EFS sadece Linux tabanlı Instance'lar için çalışır.
- Active directory, SMB (Simple Message Block) protokolü ile dosya paylaşımını destekler.

### FSx for Lustre

- High performance computing linux file system
- Yüksek performanslı işlemler için kullanılır, ML işlemleri gibi yüksek I/O oranına sahip işler için kullanılabilir.



#### **Additional Info**

- AWS KMS (AWS Key Management Service) ile birlikte EBS Volume'ları şifrelenebilir.
- EBS, EFS, FSx varsayılan olarak şifreli gelir, Instance Store varsayılan olarak şifrelemesiz gelir, kullanıcının kendisinin uygulaması gerekir, şifreleme desteklemez.
- FSx servisleri S3 ile entegre çalışır.
- 

