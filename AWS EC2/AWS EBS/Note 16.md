
# EC2 AMI

AMI = Amazon Machine Image
AMI'ler EC2 Instance'larının customize edilmiş halleridir.
EC2 instance oluşturulur -> Customize edilir -> Instance'dan AMI oluşturulur -> Farklı instance'lar create etmek için kullanılır.
Oluşturulan AMI'den create edilen Instance'lar daha hızlı boot olur.
Oluşturulan AMI yeni instance create edilirken istenilen bölgede instance create edilebilir, oluşturulan AMI bir AZ'a bağlı değildir.


# EC2 Image Builder

- VM ve AMI oluşturmak, bu işlemi otomatize etmek için kullanılan araçtır.
- Creation, Maintain and Tests EC2 AMIs (EC2 AMI oluşturulması, bakımı ve test edilmesi) için kullanılır.
- Zamanlanmış olarak çalıştırılabilir. (haftalık, paketler update edileceği zaman, vs..)

EC2 Image Builder free bir servistir, fakat bu servis kullanılırken oluşturulan AMI ve EC2 Insance'ları için ücret ödenmeye devam edilir.

EC2 Image Builder -> Customize software on instance -> New AMI -> Test EC2 instance (is ami working correctly?) -> AMI distributed



