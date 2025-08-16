
## AWS CodeDeploy

- Uygulamalarımızı **otomatik** olarak deploy etmek istiyorsak.
- BeanStalk veya CloudFormation'a bağlı değildir, bağımsız bir servistir.
- Tek bir arayüz üzerinden hem kendi serverlarımızdaki uygulamanın sürümünü arttırabiliriz hem de AWS içerisindeki uygulamamızın sürümünü arttırabiliriz.

- EC2 Instance'ları ve On-premise serverlar ile birlikte çalışırlar.
- Örneğin birden fazla EC2 instance'ı içerisindeki uygulamamızın sürümünü aynı anda değiştirmek için CodeDeploy kullanırız.
- Şirket içi sunuculardaki uygulamamızı (On-premises server) güncellemek için de kullanabiliriz.
- **Hybrid Service**'tir. Hem on-premise sunucularda hem de EC2 instance'ları ile birlikte çalışabilir.

- **Fully Managed (Tamamen Yönetilen)** bir servistir.
- **Multi-environment (Çoklu Ortam):** EC2, Lambda, On-premises desteği
- **Integration:** CodePipeline, Github, S3 ve Jenkins ile çalışabilir.
- **Monitoring & Rollback:** CloudWatch ve Alarm tabanlı otomatik geri alma yapılabilir.


## AWS CodeCommit

- AWS'in Git tabanlı, özel (private) bir kod depolama (code repository) çözümüdür.
- Github ve Gitlab gibi çalışır fakat AWS altyapısını kullanır.
- Fully Managed (Tamamen yönetilen) bir servistir.
- Git tabanlı bir sistem olduğu için takım arkadaşlarıyla çalışmayı kolaylaştırır, kodu versiyonlayabilmemizi sağlar. Ve versiyonlar arasında geri geçişi sağlar.
- AWS servisleriyle entegre çalışır, IAM gibi servislerle kimlerin erişimi olacağını belirleyebiliriz.
- Ölçeklenebilir, yüksek erişilebilir bir yapıdadır.

- AWS CodeCommit üzerinde Repo oluşturulur.
- Git ile bu repository'e bağlanılır.
- Kod push/pull/clone gibi işlemleri yapılır.
- AWS servisleri (CodeBuild, CodeDeploy gibi) bu kodu otomatik olarak alıp işler.

## AWS CodeBuild

- Code building service. (Kod inşaa etme servisi)
- Serverless (Sunucusuz)
- Fully Managed Service (Tamamen yönetilen bir servistir)
- Compiles source code, run tests and produces packages that are ready to deployed (Kaynak kodu derler, testler çalıştırır ve deploy edilmek üzere kodu hazırlar, örn. CodeDeploy deploy için kullanılabilir)
- Pay as you go (Build için harcanan zaman kadar ödeme yapılır)
- Yüksek erişilebilir ve ölçeklenebilir bir servistir.

CodeCommiz <---Retrieves Code-- CodeBuild -> Ready-to-deploy artifact

## AWS CodePipeline

- Uygulamanın production'a kadar giden aşamadaki geçtiği süreçleri organize eden servistir.
- Code => Build => Test => Provision => Deploy, süreçlerini organize eder.
- CI/CD işlemlerini yapmak için kullanılır, geliştirici kodu pushladığı zaman bu kod alınır, testlere sokulur ve deploy edilir. Bu süreçleri yönetmek için kullanılır.
- Orchestration tool
- Faydaları:
	- CodeCommit, CodeDeploy, CodeBuild, ElasticBeanstalk, CloudFormation gibi AWS servisleri ve üçüncü parti servislerle (Github,..) ve pluginlerle entegre olarak çalışır.

CodeCommit => CodeBuild => CodeDeploy => ElasticBeanStalk yolunu ele aldığımızda bunların hepsini organize eden şey AWS CodePipeline'dır.

- Orchestration of pipeline


## AWS CodeArtifact

- Yazılım geliştirme sürecinde kullanılan paketleri, bağımlılıkları (dependencies, libraries) güvenli bir şekilde depolama, yönetme ve paylaşmayı sağlayan fully managed bir artifact repository servisidir.
- npm, Maven, PyPI gibi paket depolarını AWS içerisinde barındırmayı sağlar.
- npm, Maven, PyPI gibi paket yöneticileri dış dünyaya açık paket yöneticileridir, bu paket yöneticilerinin içerisinde zararlı paketler olabilir. Güvenli paketleri kullanmak, bütün geliştiricilerin bir paketin benzer sürümünü kullanmasını sağlamak istiyorsak bu durumda kendi paket depomuzu oluştururuz, geliştiriciler buradan paketlerini çekip çalışırlar.
- Güvenlik politikaları gereği npm.js, maven gibi dış paket yöneticilerine erişimi olmayan developer'ların kullanabileceği bir paket deposu oluşturmak.
- CI/CD içerisinde buradaki paketler kullanılarak build, deploy işlemleri yapılır.
- AWS IAM ve KMS ile entegre olarak çalışır, paketlerin kimlerin erişiminde olduğu belirler ve paketlerin şifrelenmesini sağlarlar.

