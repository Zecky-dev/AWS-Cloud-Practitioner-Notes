
## IAM Best Practices

1. AWS hesap kurulumu dışında kök kullanıcıyı (root account) kullanmamaya gayret et. Günlük işlerde IAM user'ları kullan.
2. Her bir fiziksel kullanıcı için 1 AWS kullanıcısı oluştur.
3. Kullanıcıları gruplara ata ve grupların yetkilerini düzenle, yetki ver.
4. Güçlü şifre politikaları oluştur, MFA'yı zorunlu kıl.
5. AWS servislerine yetki vermek için Rolleri kullan.
6. Access Keyleri programlama amacıyla kullan (CLI/SDK)
7. IAM Credential Report ve IAM Access Advisor ile kullanıcı detayları ve servis kullanımlarını görüntüle, raporla.
8. AWS kullanıcını ve access key'ini hiçbir şekilde paylaşma.


## AWS Shared Responsibility Model

AWS; altyapı, konfigrasyon ve zarar analizi gibi altyapı konularından sorumludur.

Customer; Kullanıcı oluşturma, kullanıcı grupları oluşturma, gerekli izinleri tanımlama ve takip etme, kullanıcılar için MFA oluşturma, oluşturulan keylerin sürekli güncellenmesi, doğru izinlerin verilmesi için IAM araçlarının kullanılmazı, erişim desenlerini analiz etme ve yetkileri değerlendirme gibi birçok konuda sorumludur.


---


**SCP (Service Control Policies)**
	Bir şirket birden fazla AWS hesabına sahip olabilir, bu hesaplardan birisine örneğin "A" hesabına EC2 Start Instance yetkisi verildi.
	Ancak organization içerisindeki SCP sadece S3 erişimine izin veriyor.
	 Böyle bir durumda EC2 Start Instance yetkisi anlamsız kalır, hem policy hem de SCP izin vermelidir.

**IAM Permission Boundary**
Bir kullanıcının sahip olabileceği maksimum yetkiyi tanımlar.
Bir kullanıcıya EC2 Instance Start policy'i atanıyor, ancak permission boundry olarak "Allow only S3 actions" atanıyor ise EC2 instance başlatma yetkisi geçersiz olur.

İki adet permission policy atadığımızı düşünelim kullanıcıya

1. 
   ```json
		 {
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LimitToSpecificS3Actions",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::example-bucket/*"
    }
  ]
}
	 ```

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "WantsToAccessEverything",
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*"
    }
  ]
}
```

Alttaki policy s3 altındaki bütün aksiyonlara izin vermesine rağmen üstteki policy sadece getobject ve putobject'e izin verir, bu durumda bizim permission boundary'imiz üstteki actionlar olur.

İKİSİNİN KESİŞİMİ YANİ.


Identity based policy = Kişi, grup veya role atanan policy'ler
Resource based policy = AWS kaynağına atanan policy'ler

