
## AWS CDK (Cloud Development Kit)

- Infrastructure as Code (IaC) hizmetidir.
- Programlama dilleri kullanarak AWS altyapısını yönetmek için kullanılır.
- CloudFormation'da olduğu gibi JSON veya YAML dosyaları yazmak yerine programlama dilleri kullanarak bunları gerçekleştiririz.


- Kod tanımlaması yapılır. (S3, EC2 gibi servislerle ilgili işlemler yapılır)
- CDK synth ile yazılan kod CloudFormation'un anladığı JSON ve YAML formatına dönüştürülür. (AWS CDK yapar)
- Bu şablon kullanılarak CloudFormation üzerinde işlemler yapılır, servisler başlatılır ve kullanılır.
- Typescript, Python, Java, C#, Go dilleri desteklenir.


Code -> CDK -> CloudFormation Template -> CloudFormation -> AWS Service Things happen

## AWS Beanstalk

- Developer'ların altyapıyı hiçbir şekilde düşünmeden kodunu run edebilmesi için kullanılan servistir.
- Manuel olarak EC2 instance oluşturmak, Auto scaling group tanımlamak, ELB tanımlamak, RDS oluşturmak, Elasticache oluşturmak gibi işlemleri manuel olarak geliştiricinin yapmasının önüne geçmek için kullanılır.
- **Platform as a Service (PaaS)** hizmetidir, çünkü sadece kod developer'ı ilgilendiriyor başka hiçbir şey değil.
- Beanstalk ücretsiz bir servistir, fakat işini yaparken kullandığı bileşenlerin ücreti vardır.
- AWS Beanstalk içerisinde uygulamaların sağlık durumunu kontrol eden Health Agent'lar bulunur, bu Agent'lar metrikleri CloudWatch içerisine gönderirler.
- Uygulama sağlığını kontrol eder, sağlık bildirimleri yayınlar.
- Java, .NET, PHP, Node.js, Python, Ruby, Go, and Docker on familiar servers such as Apache, Nginx, Passenger, and IIS destekler.
- Web applications (HTTP Web applications), worker environment (queue services)
- Elastic BeanStalk servisi arkaplanda CloudFormation servisini kullanarak gerekli AWS servislerini aktif hale getirir.
- Otomatik deploy yapar ancak altyapıyı template ile oluşturmaz. CloudFormation bunu yapar.

- Yönetilen (Managed) servistir:
	- Instance confugiration / OS is handled by Beanstalk
	- Deployment strategy is configurable but performed by Beanstalk
	- Capacity provisioning
	- Load balancing, auto scaling
	- Application health-monitoring & responsiveness

- Architecture models (Kullanılabilecek mimari modeller):
	- Single instance deployment
	- LB + ASG: Great for production or pre-production web applications
	- ASG only: great for non-web apps in production (workers,..)