
## Amazon S3 - Encryption

- Amazon S3 verileri bizim adımıza şifreler kendi içerisinde şifreleme çözümü bulunur.
- Server-side encryption varsayılan şifreleme yöntemidir.


#### Server Side Encryption

Kullanıcı dosyayı bucket'a yükler, Amazon S3'e ulaştığı zaman Amazon AWS tarafından dosya şifrelenir.

#### Client Side Encryption

Kullanıcı dosyayı Amazon S3'e göndermeden önce şifreler, sonrasında S3'e gönderir.


## IAM Access Analyzer for S3

- Amazon S3 bucket'larının public veya diğer AWS hesapları tarafından erişilip erişilmediğini analiz ederek AWS Management Console üzerinden görsel olarak görmemizi sağlar

S3 -> Bucket Seç -> Permissions sekmesine gel -> Access Analyzer bölümüne gir

buradan kimlerin bucket'a erişebildiğini görebiliriz.
