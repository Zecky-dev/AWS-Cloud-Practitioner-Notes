
# Amazon FSx

- Eğer NFS'e göre daha performanslı ve farklı işletim sistemlerinde çalışan bir dosya paylaşım sistemi kullanmak istiyorsak tercih ederiz.
- FSx özel ihtiyaçlara göre optimize edilmiş dosya paylaşım sistemi aracıdır.
- Uygulamamız Linux tabanlıysa ve karmaşık dosya sistemi gereksinimlerine ihtiyacımız yoksa EFS tercih edilebilir.


### FSx for Windows File Server

- EC2 Instance windows tabanlıysa, EFS işe yaramaz FSx for Windows kullanılmalıdır.
- FSx for Windows file server:
	- NTFS desteği sağlar.
	- SMB (Server Message Block) protokolüyle dosya paylaşımı yapar.
	- Active Directory entegrasyonu sunar.


### FSx for Lustre

- Büyük veri, makine öğrenimi genom analizi gibi çok yüksek I/O isteyen işlemler için EFS yetersiz kalabilir.
- Örn: ML projemiz var, gigabytlarca veri işlememiz gerekiyor -> FSx for Lustre kullanılır.


### FSx for NetApp ONTAP

- EFS basit bir dosya sistemidir, gelişmiş özellikleri yoktur.
- Snapshot'lar, klonlama, sıkıştırma, veri replikasyonu, veri katmanlama gibi özellikler için kullanılır.
- Örn: Kurumsal veri merkezi yapısını AWS'e taşıyorsak kullanabiliriz.

