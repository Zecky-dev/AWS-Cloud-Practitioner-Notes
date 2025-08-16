
## AWS Cloud Monitoring

- AWS üzerindeki gözlemleme (monitoring) servisleri, AWS üzerinde çalışan kaynaklar (EC2, RDS, Lambda, DynamoDB..) üzerinden metrik, log toplayabilen, alarm oluşturabilen servislerdir.

---

#### AWS CloudWatch Monitoring
- AWS kaynaklarının performansının ve sağlığının izlendiği servistir.
- Metrikler toplar. (CPU, bellek, disk, ağ trafiği gibi..)
- Logları saklar ve analiz eder.
- Alarm kurmaya imkan sağlar. (CloudWatch Alarm - CPU %80 üzerinde kullanılırsa mail gönder gibi..)
- Dashboard'lar oluşturularak metriklerin takip edilmesi sağlanabilir.

**Örnek:** CloudWatch Billing Metric (us-east-1) kullanılarak bir ay içerisinde yapılan AWS harcamaları dashboard üzerinden grafiksel olarak görüntülenebilir.

### AWS CloudWatch Metrikleri

##### EC2
- CPU Utilization, Status Checks, Network (not RAM)
- Varsayılan olarak 5 dakikada bir metrikler güncellenir, 1 dakikada bir güncelleme yapmak istiyorsak ücret öderiz.

##### EBS Volumes
- Disk yazma ve okuma işlemleri

##### S3 Bucket
- BucketSizeBytes, NumberOfObjects, AllRequests

##### Billing
- Total estimated charge (only can be used on us-east-1)

##### Service Limits
- Bir API'ın ne kadar kullanıldığını görüntüleme


----

#### AWS CloudWatch Alarms

- Herhangi bir metriğe göre alarm oluşturmak için kullanılabilir.
- Alarm Actions:
	- Auto Scaling: EC2 instance kullanımlarına göre EC2 instance sayısını arttırma veya azaltma yapabiliriz.
	- EC2 Actions: EC2 instance terminate, start, reboot, recover işlemleri yapılabilir.
	- SNS Actions: Belirli koşullara göre notification'lar gönderilebilir. (EC2 instance CPU kullanımı %x üzerine çıktığı zaman notification gönder gibi..)

- CloudWatch Billing Metric kullanılarak **billing alarm** oluşturulabilir.
- CloudWatch Agent kurulumu yaparak daha özel metriklere erişim sağlanabilir.


#### AWS CloudWatch Logs







