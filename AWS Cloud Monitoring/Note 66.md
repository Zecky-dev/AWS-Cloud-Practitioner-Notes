
## AWS CodeGuru

- Yazılım geliştirme sürecini daha verimli ve güvenli hale getirmek için kullanılan **AI destekli** bir servistir.

### Özellikleri

1. **CodeGuru Reviewer**
	- Kaynak kodunu inceler, otomatik kod incelemesi (automatic code review) yapar.
	- Github, CodeCommit üzerine atılan kodları inceler. (static code analysis)
	- Kod üzerindeki kötü pratikleri, güvenlik açıklarını ve performans sorunlarını belirler.
	- Makine öğrenmesi algoritmasını binlerce Amazon reposu üzerinden yapar.
	- Örn:
		- Kullanılmayan fakat açık bırakılan DB bağlantısı
		- Hatalı hata yönetimi
		- Güvensiz kütüphane kullanımı

2. **CodeGuru Profiler**
	- Uygulamanın **çalışırkenki** performansını analiz eder.
	- CPU, bellek kullanımı gibi metrikleri izleyerek darboğaz durumlarını tespit eder.
	- X fonksiyonu çok bellek tüketiyor, cpu tüketiyor. Optimize et gibi uyarılar verir.
	- Optimize yapılması sayesinde masrafları azaltmayı hedefler
	- AWS ve on-premise uygulamalarını destekler.

**Keywords:** Machine learning powered service, code quality improvement, integrates with ci/cd (github, bitbucket, aws codecommit integration)