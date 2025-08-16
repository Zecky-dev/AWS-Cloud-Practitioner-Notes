
**AWS Access Keys**

- AWS access key'ler başkalarıyla paylaşamamız gereken erişim anahtarlarıdır.
- AWS Management Console (Web arayüzü) yerine AWS CLI veya AWS SDK'larına kullanıcımız ile erişmek ve işlem yapmak için AWS Access Key'lerini kullanırız.

Access Key ve Secret Access Key ile erişim yaparız.

aws --version = AWS CLI'ı doğru şekilde kurulmuş mu bunu kontrol edebiliriz.

aws configure = Kullanıcımız için aldığımız access key ve private access key'leri bağlayarak AWS'i CLI ile bağlantı kurmasını sağlayabiliriz.


## IAM Roles

AWS servisleri için oluşturulan geçici gerçek olmayan kullanıcılardır. AWS servislerine erişim izni vermek için kullanılır.
Gerçek kullanıcı olmadığı için bir access key veya private access key'leri yoktur.
AWS servislerinin birbirlerine erişebilmeleri için gereklidir, örneğin EC2'ye S3 erişimi için geçici bir rol verilir, bu rolü kullanarak EC2 S3 üzerinde işlem yapabilir, geçicidir ve access key'e ihtiyaç duymaz.
EC2, IAM Rolünü Assume etmelidir, böylece S3 üzerinde işlem yapabilir.


## IAM Security Tools

### **IAM Credentials Report**

**IAM Credential Report**, AWS hesabındaki **tüm IAM kullanıcılarının** kimlik bilgisi durumunu (şifre, access key, MFA vb.) listeleyen **CSV formatında bir rapordur**.

Bu rapor sayesinde:

- Hangi kullanıcıların **şifresi var?**
    
- Şifre en son ne zaman değişmiş?
    
- MFA aktif mi?
    
- Access key var mı? En son ne zaman kullanılmış?
    
- Access key eskimiş mi?
    
- Kullanıcı aktif mi?
    

gibi soruların **tamamını tek dosyada** görebilirsin.

### **IAM Access Advisor**

Kullanıcıya tanımlanmış servis izinlerini ve en son erişilen servisi görüntülememizi sağlar.
Burada kullanıcının az kullandığı veya hiç kullanmadığı servisleri kullanıcı yetkisinden kaldırarak minimum yetkiye sahip olmasını sağlayabiliriz.

