## IAM - Password Policy

Kullanıcı grupları için yüksek güvenlikli (güçlü) şifreler oluşturmak hesap güvenliği için önemlidir.

İsteklerimize özel password policy'ler oluşturabiliriz.
- Minimum uzunluk
- Gerekli karakter tipleri
	- Büyük harf
	- Küçük harf
	- Sayı
	- No-alfanümerik karakterler
- Aynı şifreyi tekrar kullanmayı engelleme
- Belirli aralıklarla şifre değiştirme

## IAM - MFA (Multi Factor Authentication)

MFA = Password + Device you own

- MFA Device options
	- Virtual MFA Device = Google Authenticator, Authy - Tek bir cihazda birden fazla token bulundurma desteği
	- Universal 2nd Factor Security Key
		- Fiziksel bir güvenlik anahtarıdır, takma veya dokunma ile çalışır.
		- Birden fazla root ve IAM kullanıcılarını tek bir güvenlik anahtarı görevi görür.
	- Hardware Key Fob MFA Device
	- Hardware Key Fob MFA Device for AWS GovCloud

