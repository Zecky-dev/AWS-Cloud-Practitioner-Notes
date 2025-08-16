
- "Infinitely Scaling" storage 
- Birçok web sitesi bel kemiği olarak bu servisi kullanır.


### AWS S3 Kullanım Alanları

- Yedekleme ve depolama (Storage and backup)
- Arşivleme (Archive)
- Disaster Recovery (Felaket durumunda yedekleme)
- Hybrid Cloud Storage (Hibrit bulut depolama)
- Application Hosting (Uygulama barındırma)
- Media Hosting (Medya barındırma)
- Data lakes & big data analytics (Veri gölü ve büyük veri analitiği)
- Software delivery 
- Static website (Statik web siteleri)

### AWS S3 Buckets

- AWS S3 içerisinde dosyalar (objects), bucket (kova - dizin) yapıları içerisinde tutulurlar.
- Bucket'ler global olarak benzersiz isimde olmalıdır.
- Bucket'lar Region (bölge) düzeyinde oluşturulurlar.
- S3 global servistir, fakat bucket'lar region düzeyindedir.
- Naming Conventions
	- Büyük harf, alttan çizgi bulundurmamalı
	- 3-63 karakter uzunluğunda olmalı
	- IP olmamalı
	- Küçük harfle veya bir sayı ile başlamalı
	- Suffix ile bitmemeli (-suffix3 gibi..)


- Objects (objeler-dosyalar) bir key'e sahiptir.
- Key, **TAM KONUMDUR**
	- s3://my-bucket/**my_file.txt**
	- s3://my-bucket/**my_folder1/another_folder/my_file.txt**

- **my_folder1/another_folder/my_file.txt** incelediğimizde my_folder1/another_folder kısmı prefix, my_file.txt kısmı ise object name kısmıdır


### AWS S3 Objects

- Gövde içeriğidir (content of the body)
	- Maksimum boyutu 5TB olabilir.
	- 5GB üstü dosya yükleniyorsa multi-part upload kullanılmalıdır.
- Metadata (Anahtar değer çifti listesidir, sistem veya kullanıcı tarafından oluşturulan dosyaya ait olan verilerdir.)
- Tags (Unicode key/value pairs - system or user metadata)
- Version ID (versiyonlama aktifleştirilmişse, id'ye sahiptirler.)



