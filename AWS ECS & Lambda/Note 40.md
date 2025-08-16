
## Serverless Nedir?

- Serverless, geliştiricilerin server'ları yönetmek zorunda olmadığı bir paradigmadır.
- Sadece kod ve yapılacak iş üzerinde yoğunlaşılmasını sağlar, arkaplandaki server işlemleri ile ilgilenmelerine gerek kalmaz.
- Serveless == FaaS (Function as a Service)
- Serverless AWS tarafında Lambda ile birlikte oluşturuldu; fakat şuanda AWS tarafından yönetilen servisler için bunu kullanmak mümkündür: 'veritabanları, mesajlaşma, depolama, vs..'
- Serverless server olmadığı anlamına GELMEZ. Server bulunur fakat kullanıcılar onları yönetmek, görmek vs zorunda değildir.

- **Amazon S3:** Dosyalar yüklemek için kullandık fakat bunu yaparken bir alan tahsis etmedik, bir server configure etmedik. Sadece yükledik arkaplanda olanlar bizi ilgilendirmedi.
- **DynamoDB:** Tablolar oluşturduk, ancak hangi server'da bu tabloyu oluşturduk ne kadar alan aldık vs. bunları umursamadık sadece tablo oluşturduk ve kayıt girdik.
- **Fargate:** Docker container'larını çalıştırmak için kullandık, EC2 instance'ları oluşturup içerisinde yazılım çalıştırmadık, sadece container oluşturduk ve bunları kullandık.

