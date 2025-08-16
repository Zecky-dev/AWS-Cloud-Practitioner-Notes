
## CloudFormation

- ⭐️ IaC (Infrastructure as Code); altyapıyı kod olarak tanımlayıp otomatik olarak oluşturulmasını sağlayan AWS hizmetidir.
- ⭐️ EC2, S3, VPC, IAM.. gibi AWS servislerini JSON veya YAML formatında tanımlanan bir template dosyasına göre otomatik oluşturur.
- Otomasyon yapısını kullanabilmemizi sağlar, aynı template dosyasını tekrar tekrar kullanabiliriz, kod satırlarından ibaret olduğu için Git üzerinden takip edebiliriz.

- ⭐️ **Template:** JSON veya YAML dosyası
- ⭐️ **Stack:** Template'den oluşturulan AWS kaynak seti
- **Change Set:** Stack'e uygulanacak değişiklikleri önceden gösterir
- **Drift Detection:** Cloudformation dışında manuel değişiklik yapılmış mı diye kontrol eder.

## Benefits of Cloudformation

- **Infstructure as Code**
	- Manuel işlem yapmaya gerek kalmadan sadece kod blokları ile hızlı bir şekilde AWS servislerini ayağa kaldırabiliriz.
	- Yapılan değişiklikler kod üzerinden görüntülenebilir.

- **Cost**
	- Her stack'in ne kadar mal olacağı önceden taglenir böylece ne kadar harcama yapacağını önceden görebilirsin.
	- Belirli saatler arasında template'lerin silinmesini ve belirli saatlerde tekrar oluşturmasını sağlayabiliriz.

- **Productivity**
	- Oluşturduğumuz template'ler için otomatize edilmiş diagramlar oluşturabiliriz.
	- Declarative programming (Neyi yapması gerektiğini adım adım anlatırız ve yapar, manuel olarak yapmamıza gerek kalmaz.)

- İnternet üzerindeki varolan template'leri de kullanabiliriz, bütün template'i baştan oluşturmamıza gerek yok.
- AWS üzerindeki neredeyse bütün servisleri destekler, desteklemediği servisler için "custom resources" kullanılabilir.

---

## Cloudformation + Infrastructure Composer

- Bu ikisi birlikte kullanılarak diyagramlar halinde hangi kaynakları kullanıyoruz ve bunlar arasındaki ilişki nasıl bunu görebiliriz.

- Cloudformation ile hangi bölgede, hangi aws hesabında olursak olalım template'i kullanarak daha önce kod ile oluşturmuş olduğumuz mimariyi tekrar tekrar kullanabiliriz.


