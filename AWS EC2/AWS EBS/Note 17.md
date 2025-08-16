
# EC2 Instance Store

- EBS'ten daha hızlı çalışan bir depolama gerekliyse Instance Store kullanılır.
- Server'a fiziksel bağlı diskler olarak düşünebiliriz.

- Better I/O performance (Daha iyi giriş çıkış performansı)
- EC2 Instance Store lose their storage if they're stopped (EC2 instance stop edildiği zaman EC2 Instance storage'daki veriler silinir.)
- Buffer / Cache / Scracth data / Temprorary content gibi geçici veriler için kullanılabilir, kalıcı veri istiyorsak EBS kullanmalıyız.
- Eğer fiziksel donanım fail olursa veri kaybı yaşanabilir.
- IOPS oranı EBS'ye göre daha yüksektir, daha performanslıdır.

