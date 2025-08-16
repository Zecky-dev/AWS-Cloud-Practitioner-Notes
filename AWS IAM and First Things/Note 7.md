
- Inline policy = Policy which attached to user, not to a group
- Birden fazla grup içerisinde yer alan kullanıcılar bulundukları grupların izinlerini miras alırlar.

## Policy Structure

**Version**
- Policy'in versiyonunu belirtir.

**Statement**
- Bir veya birden fazla eylem tanımını içerir.
- Dizi olarak birden fazla eylem tanımı yapılabilir.

**Effect**
- Statement içerisinde yer alan eylemler için izin verilecek mi verilmeyecek mi tanımı yapılır. Allow veya Deny değerlerini alabilir.

**Action**
- İzin verilen veya reddedilen AWS eylemidir.
- Örnek: s3:PutObject -> S3 Obje yükleme izni
- Örnek: ec2:StartInstance -> EC2 instance başlatma

**Resource**
- Hangi kaynaklara erişim tanımlandığını belirtir.
- AWS kaynakları ARN formatında yazılır.
- Örnek: arn:s3:s3:::my-bucket/* -> my-bucket altındaki tüm dosyalar

**Condition**
- Erişimi daha da özelleştirmeye yarar
- Belirli şartlar altında erişime izin verir veya reddeder.
- Örn: Belirli IP adresi, belirli tarih aralığı, belirli tag ile erişim vs.

**Örnek policy**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-app-logs/*"
    }
  ]
}
```

S3 servisinden obje alma ve koyma yetkileri verilmiş s3 my-app-logs bucket'i altındaki tüm dosyalar için.


```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-app-bucket",
        "arn:aws:s3:::my-app-bucket/*"
      ]
    }
  ]
}
```

S3 altındaki tüm yetkiler, app-bucket ve altındaki bütün yapılar için.


```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "*"
    }
  ]
}
```

EC2 altındaki bütün kaynaklar için instance başlatma ve durdurma yetkisi

