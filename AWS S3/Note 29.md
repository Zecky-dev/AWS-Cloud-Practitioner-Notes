
## AWS Hybrid Cloud

- Yerel veri merkezi (on-premises) ve bulut ortamını (cloud s3) birlikte kullanması anlamına gelir.
- Şirketin bazı verileri lokalde kalmalı, bazı verileri ise yedekleme, arşivleme gibi amaçlarla bulutta tutulmak istenilebilir.
- Şirket içerisindeki veri hem lokalde hem de S3'e kopyalanacak biçimde çalışır, yani şirket içerisindeki dosyalar aynı zamanda bulutta da depolanır.


## AWS Storage Gateaway

- Şirket içerisinde kullanılan veriler arkaplanda buluta da kopyalanır.
- Şirketteki çalışanlar veriyi lokalde kullandıklarını düşünürler fakat aynı zamanda buluta da kopyalanmış olur.
- Şirket bilgisayarları (on-premises) ile bulutu birbirine bağlayan yapıya AWS Storage Gateaway denir.
- Hybrid cloud olayını gerçekleştirmek için kullanılan araçtır.
- Amazon EBS, S3, Glacier gibi servisleri arkaplanda kullanır.


Block -> Amazon EBS, EC2 Instance Store
File -> Amazon EFS
Object -> Amazon S3, Glacier


- Amazon Athena, S3'deki veriyi doğrudan SQL sorguları ile analiz etmeye yarar. Veriyi taşımadan S3 üzerinde çalışır.
- PUT operasyonunda tek seferde yüklenebilecek maksimum boyut 5GB, daha büyük dosyalar için Multipart Upload gerekir.
- AWS CloudTrail ile S3 Bucket'e yapılan istekleri görüntüleyebiliriz.
- S3 Bucket isimleri büyük harf içeremez.
- Tek objenin maksimum boyutu 5 TB'a kadar olabilir, PUT isteği ile yüklenebilecek maksimum dosya boyutu 5 GB'tır.

