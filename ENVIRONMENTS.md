# Infrastructure / Teknik Altyapı

Ana altyapımız AWS üzerinde çalışır. Buna ek olarak Turkcell Cloud üzerinde çalışan bazı servislerimiz de vardır (`MSSQL`, `FTP`, `SFTP` vb.). Bu iki yapı site-to-site VPN ile birbirine bağlıdır.

## Environments / Ortamlar

İki ana ortamımız vardır: `Prod` ve `Non-Prod`.

**Non-Prod** ortamını development, test ve demo amaçlarıyla kullanırız. Örneğin tek bir PostgreSQL servisi olsa bile veritabanlarını `dev-...` ve `test-...` prefix'leriyle ayırarak iki farklı kullanım alanı gibi yönetiriz. Aynı yaklaşımı MinIO, Redis, RabbitMQ ve Vault gibi servislerde de uygularız.

**Prod** ortamı yalnızca canlı trafik için kullanılır; başka bir amaçla paylaşılmaz.

Uygulamalarımız Kubernetes üzerinde deploy edilir ve rolling update stratejisiyle güncellenir.
