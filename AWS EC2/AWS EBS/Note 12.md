
## AWS Security Groups

- EC2 örneklerini (instance) koruyan sanallaştırılmış bir güvenlik duvarı (firewall)'dır.
- Stateful çalışır -> Girişe izin verdiği bir trafiğin çıkışına da izin verir.
- Whitelist mantığı ile çalışır -> Sadece izin verilen kurallar (only allowed rules) uygulanır.
- Aynı security group birden fazla instance tarafından kullanılabilir.
- Her instance birden fazla security group'a sahip olabilir.
- Sadece "Allow" tipi kurallar yazılabilir, "Deny" tipi kurallar yazılamaz.

- Portlara erişimi düzenlerler
- IPV4, IPV6 ip adresi aralıklarını belirlerler

- Security Group'lar 2 tür trafiği kontrol edebilir:
	- **Inbound Traffic (Gelen Trafik):**
		- EC2'ye gelen istekler (SSH, HTTP, HTTPS vs..)
		- Örnek: "Port 22(SSH) sadece ....... IP adresinden erişilebilir gibi."
	- **Outbound Traffic (Çıkan Trafik)**
		- EC2'den dış dünyaya gönderilen istekler (Update server, API çağrısı)
		- Örnek: "Port 443(HTTPS) ile tüm internete erişim açık"



**Security Group Bileşenleri**

1. Type: Protokol türü, SSHP HTTP, Custom TCP vs..
2. Protocol: TCP, UDP, ICMP gibi..
3. Port Range: İzin verilen port (Örn: 80, 443, 22 veya aralık 8000-9000 gibi)
4. Source / Destination: Hangi IP ya da security group'tan trafik alınacağı veya gönderileceği

**Örnek:**

- Type: SSH
- Protocol: TCP
- Port: 22
- Source: 203.0.113.1/32

- Bu sadece 203.0.113.1 IP adresinden SSH bağlantılarına izin verir.
- Sadece SSH bağlantısı için ayrı bir Security Group açılabilir.

**Örnek:**

80 ve 443 portlarını tüm internete aç.
22 portunu sadece kendi IP adresine aç.

Type: HTTP, Protocol: TCP, Port: 80, Source: 0.0.0.0/0
Type: SSH, Protocol: TCP, Port: 22, Source: X.X.X.X/32


- Eğer uygulamamıza erişilemiyorsa "Timeout" gibi, bu security group hatasıdır.
- Dışarıdan gelen trafik varsayılan olarak "Bloklu" haldedir.
- Dışarıya çıkan trafik varsayılan olarak "Açık" haldedir.


- SSH'ı sadece kendi IP adresimize açmalıyız.
- Prod, Dev/Test ortamlarında farklı security group'lar kullanılmalı.

Security Group'lar EC2 Instance'ları çevresine çevrilmiş ve sadece belirlediğimiz kurallara karşı açılan bir korumalı kapı gibidir.


## Bilinmesi Gereken Portlar

22 = SSH -> Secure Shell
21 = FTP -> File Transfer Protocol
22 = SFTP -> Secure File Transfer Protocol
80 = HTTP -> Access unsecured websites
443 = HTTPS -> To access secured websites
3389 = RDP (Remote desktop control) -> Windows SSH connection









