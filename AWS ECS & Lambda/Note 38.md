
## AWS ECS (Elastic Container Service)

- AWS üzerinde Docker container'ları oluşturmak için kullanılır.
- ECS ile docker container'ı oluşturmak istiyorsak EC2 instance konfigürasyonlarını yapmamız gerekir.
- AWS container'ların başlatılması ve durdurulmasından sorumludur.
- ALB (Application Load Balancer) ile entegre çalışır.

- Elimizde container'ları çalıştıran EC2 instance'ları olduğunu varsayalım, ECS servisi ile yeni oluşturulmuş docker container'ının hangi ec2 instance'i altında çalışacağı karar verilir.
- ECS servisini kullanabilmek için öncesinde bir EC2 instance'ı oluşturmamız gerekir.


## AWS Fargate

- AWS üzerinde docker container'ı oluşturmak için kullanılan diğer yoldur.
- ECS'in aksine altyapıyı bizim oluşturmamız beklenmez
- Serverless olarak sunar.
- EC2 instance'larını yönetmemize gerek yoktur, bu sebeple kullanımı daha kolaydır.


## AWS ECR (Elastic Container Registry)

- AWS üzerinde gizli docker repository'i.
- Docker Image'larımızı burada tutup ECS veya Fargate ile birlikte container'lar oluşturup kullanabiliriz.
- Fargate ve ECS servisleri ECR'daki Image'ları kullanarak container'lar oluşturabilirler.