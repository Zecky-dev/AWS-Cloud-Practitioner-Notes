
### AWS S3 (Simple Storage Service) Security

1. **User Based**
	- IAM Policies - IAM kullanıcısına IAM policy'ler atayarak S3 API çağrılarından hangilerine izini olduğunu belirleyebiliriz.

2. **Resource Based**
	- **Bucket Policies**
		- S3 konsolu üzerinden ayarlanan bucket wide rules (bucket geneli kurallar) üzerinden erişimi belirleyebiliriz.
	- **Object Access Control List**
	- **Bucket Access Control List**

- IAM kullanıcısı S3'e alttaki iki durumda erişebilir.
	- IAM Policy üzerinde gerekli izinlere sahipse VEYA
	- Resource Policy buna izin veriyorsa ve açık bir DENY yoksa.


- **Encryption**
	- Amazon S3 objeleri encryption keys (şifreleme anahtarları) ile şifrelenir.


### AWS S3 Bucket Policies

- JSON tabanlı kurallardır içerisinde;
	- Resource: Hangi kaynaklar için bu kural uygulanacak.
	- Effect: Allow / Deny; izin ver veya reddet.
	- Actions: S3 API tarafından sağlanan API çağrıları
	- Principal: Bu kuralın hangi kullanıcıya uygulanacağı * ifadesi bütün kullanıcıları ifade eder.

- S3 Bucket policy aşağıdaki durumlarda kullanılabilir;
	- Bucket'e public access (herkese açık erişim izni) vermek istiyorsak
	- Upload işlemi sırasında dosyaların şifrelenmesine zorlamak istiyorsak
	- Başka bir hesaba erişim vermek istiyorsak


**Örnekler:**

1. **Sadece Belirli Bir Kullanıcıya İzin Vermek**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSpecificUserAccess",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::111122223333:user/example-user"
      },
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::my-secure-bucket/*"
    }
  ]
}

```

my-secure-bucket isimli bucket'de okuma ve upload işlemleri için example-user'a izin tanımlanmış.

2. **S3 Bucket'a Tüm Public Erişimleri Engelle**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyAllPublicAccess",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::my-secure-bucket",
        "arn:aws:s3:::my-secure-bucket/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```


Effect = Deny -> Reddet
Principal = * -> Herkese
Action = * -> Bütün aksiyonlar
Resource = Bütün bucket

Bütün bucket bütün user'lar için s3 aksiyonlarına kapalıdır.


3. **Sadece Public Read'e İzin Ver**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-static-site/*"
    }
  ]
}
```




- IAM policy kullanarak kullanıcılara veya rollere S3 erişim izinleri tanımlayabiliriz.
- IAM Role ile EC2, Lambda gibi servislerin S3 erişimini kontrol edebiliriz.


