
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

- CloudWatch farklı kaynaklardan loglar toplar.
- Loglar ortaya çıktığı kaynakta neler olup bittiğini anlatmak amacıyla oluşturulan dosyalardır, bu dosyalara bakarak nelerin gerçekleştiğini anlayabiliriz. Bir problem meydana gelmesi durumunda problemin nedenini log dosyalarından inceleyerek kolaylıkla erişebiliriz.
- **Log Kaynakları:**
	- Elastic Beanstalk: Uygulamalardan alınan loglar
	- ECS: Container'lar üzerinden alınan loglar
	- AWS Lambda: Lambda fonksiyonlarından alınan loglar
	- CloudTrail based on filter
	- CloudWatch log agents: EC2 instance'ları veya on-premise server'lar üzerine kurulan agentlar yardımı ile alınan loglar
	- Route 53: DNS query logları


- Loglar için gerçek zamanlı izlemeyi sağlar.
- CloudWatch loglarının tutulma süresi ayarlanabilir.

---

### CloudWatch Logs for EC2

- Varsayılan olarak EC2 instancelarından loglar toplanmaz, EC2 instance'larına CloudWatch Log Agent'ları kurulması gerekir.
- Kurulan bu agent'lar ile birlikte loglar toplanabilir.
- Bu agent hem EC2 instance'a hem de on-premise sunuculara kurulabilir.
- Gerekli IAM Permission veya Rolleri verilmiş olması gerekir.







