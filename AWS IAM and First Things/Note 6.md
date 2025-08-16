
## AWS IAM (Identity and Access Management)

IAM servisi global bir servistir, region'a bağlı değildir.

AWS içerisinde kullanıcı oluşturmak, servislere yetkilendirme yapmak ve kullanıcılar ile grup oluşturmak için kullanılır.

Her kullanıcı bir gruba ait olmak zorunda değildir, fakat best practice olarak kullanıcılar gruplara atanmalıdır.

Her grupta üyeler bulunur, grup içerisinde gruplar bulunmaz.

Kullanıcılar aynı anda birden fazla gruba dahil olabilir.

Hangi kaynağa kimin erişimi var, hangi işlemleri yapabilir gibi yetki atamaları bu servis üzerinden yapılır.

Oluşturulabilecek User sayısı 5000 ile limitlendirilmiştir.

Örnek:
Bir şirkette frontend geliştirici sadece **Amazon S3** erişimine ihtiyaç duyar. Ona sadece S3 erişimi içeren bir IAM policy atanır. Öte yandan sistem yöneticisinin EC2, RDS, S3 gibi birçok servise erişimi olabilir.

**Kavramlar**

1. **User:**
	- Gerçek kişiyi temsil eder.

2. Group
	- Kullanıcıları gruplandırır

3. Role
	- Uygulamalara verilen yetkilerdir.

4. Policy
	- JSON formatında yazılan yetki kurallarıdır.


- Policy'ler sayesinde kullanıcıların yetkilerini belirleriz.
- Least previlige principle: Kullanıcının ihtiyacından fazla izin verme.



