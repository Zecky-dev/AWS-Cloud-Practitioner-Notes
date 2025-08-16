
## AWS Charges for IPV4 Addresses

- Public IPV4 adresi için saatlik $0.005 dolar miktarda para ödenir.
- Yeni hesaplarda (Free Tier) ilk 12 ay boyunca 750 saat ücretsiz IPV4 adresi kullanılabilir.
EC2 instance'ları için IPV4 (EIP) adresleri oluşturulabilir, her oluşturulan IP adresi total saate dahil edilir (750 saat, 2 instance var ise bu iki instance'ın toplam saati 750 saat etmelidir.)
- Her AWS servisi için free tier ipv4 ayrıcalığı geçerli değildir. (Load balancer, RDS Database)
- IPV4 adreslerinin ücretli olmasının sebebi bu adreslerin tükenmekte olması ve IPV6'ya geçilmeye teşvik edilmek istenmesi.


Amazon VPC servisi altındaki IPAM servisi ile sahip olduğumuz IPV4 adreslerini görebiliriz.


AMI (OS) + Instance Size (CPU + RAM) + Storage + Security Groups + EC2 User Data
Security Groups
EC2 User Data
SSH
EC2 Instance Role
Purchasing Options -> On-demand, Spot, Reserved (Standart + Convertible), Dedicated Host, Dedicated Instance


