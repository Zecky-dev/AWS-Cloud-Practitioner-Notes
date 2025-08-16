
### AWS Elasticache

- AWS'in In-memory database çözümüdür.
- Redis ve memcached desteği vardır.
- In-memory database, RDS database'e göre daha yüksek okuma hızına sahiptir, çünkü okuma işlemi diskten değil RAM üzerinden yapılır.
- RDS yerine tercih edilebilecek bir çözüm gibi düşünülmemelidir, RDS'e yardımcı olacak şekilde düşünülmelidir. Sık erişilen sorgular, sık yapılan API çağrıları yerine memory'den okuma ile daha hızlı sonuç elde etmek için kullanılır.
- In-memory veritabankarı RAM tabanlıdırlar, daha pahalıdırlar. Ancak RDS'de milisaniyede erişilebilen verilere In-memory database'lerde mikrosaniyeler içerisinde erişilebilir.


