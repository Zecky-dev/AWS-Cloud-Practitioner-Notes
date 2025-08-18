
## AWS CloudWatch Events - AWS EventBridge

- Eski adıyla CloudWatch Events, yeni adı AWS EventBridge.
- Olay tabanlı veya planlanmış işlemleri yapmak için kullanılan servistir.
- Örneğin: S3'e bir dosya yüklendiğinde X lambda fonksiyonunu tetikle, EC2 instance başlatıldığında SNS ile notification gönder. Gibi aksiyonları yapmamızı sağlayan servistir.
- Serverless bir servistir.


- Schedule (Zamanlı işlemler): Cron Jobs (planlanmış script çalıştırma)
- Event Pattern: Event rules to react to a service doing something
	- **Örn:** AWS hesabına Root kullanıcı ile giriş yapıldığı zaman SNS ile email gönder.


- Event'i dinleyen source ve bu event'e karşılık işlemleri gerçekleştirecek destination servisleri bulunur.

- **Sources:** EC2 instance, CodeBuild, S3 Event, Trusted Advisor, CloudTrail, Schedule or Cron job
- **Destinations:** Lambda, AWS Batch, ECS Task, SQS, SNS, Kinesis Data Streams, Step Functions, CodePipeline, CodeBuild, SSM, EC2 Actions


- Event bridge üzerinden event tetiklenmesi için farklı yollar vardır:
	1. AWS servislerinin tetiklemesi ile (default event bus)
	2. AWS SaaS Partner uygulamalarının tetiklemesi ile -> Zendesk, DataDog (partner event bus)
	3. Custom app tetiklemesi ile (Custom event bus)