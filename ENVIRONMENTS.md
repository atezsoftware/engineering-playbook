# INFRASTRUCTURE Teknik Alt Yapı

Ana altyapımız AWS üzerinde, bir de Turkcell Cloud üzerindeki altyapıda çalışan servislerimiz var (MSSQL, FTP, S/FTP gibi). Bu iki yapı bir birine site-to-site VPN ile bağlı.

## ENVIRONMENTS / Ortamlar

İki Ana Ortamımız var, Prod ve Non-Prod.

**Non-Prod** ortamı hem development hem de test/demo için kullanıyoruz. Yani örneğin Non-Prod için de bir tane postgres servisi olmasına rağmen burada db oluştururken test ve dev prefixleriyle 2 ayrı ortam gibi kullanmaya çalışıyoruz. `dev-agsw` ve `test-agsw` gibi.
Aynı yöntemi minio, redis, rabbitmq, vault gibi servislerde de kullanıyoruz.

**Prod** ortamı başka bir amaçla kullanılmıyor.

Uygulamalarımız kubernetes üzerinde deploy edilir, rolling update ile.