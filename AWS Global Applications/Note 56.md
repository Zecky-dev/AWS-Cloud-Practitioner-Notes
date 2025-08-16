
### AWS Global Applications Architecture

##### Single Region, Single Availability Zone

- Tek bir bölgede tek bir AZ içerisinde işlem yapıyorsak, bu bölgeye uzak olan kullanıcılar okuma ve yazma işlemlerinde yüksek gecikme yaşar ve erişilebilirliği düşük bir uygulama olur.
- Zorluk: Basit

##### Single Region, Multi Availability Zone

- Bir region içerisinde birden fazla AZ üzerinde uygulamamızı yayınlıyorsak kullanıcıların erişilebilirliği artar (daha fazla bölgede uygulamamız var) ancak erişmeleri için gecikme miktarı aynıdır. Çünkü tek region üzerinde uygulamamız var.


##### Multi Region, Multi Availability Zone - Active, Passive

Active = Read + Write
Passive = Read

- Birden fazla bölgede birden fazla availability zone içerisinde EC2 instance'larımız olabilir, bu instance'lardan bazıları active, bazıları pasif durumda olabilir.
- Kullanıcıların erişilebilirlik seviyesi okuma seviyesinde artmış olur fakat yazma performansı gecikmesi aynı kalır.
- Uygulama zorluğu daha yüksektir.


##### Multi Region, Multi Availability Zone - Active, Active

- Birden fazla bölgede birden fazla AZ içerisinde instance'larımız bulunabilir, bu instance'ların ikisi aktif durumdaysa erişilebilirlik yüksek, gecikme en az olur fakat uygulama zorluğu diğerlerine göre daha zordur.

