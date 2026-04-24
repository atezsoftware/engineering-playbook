# Gözlemlenebilirlik / Observability

Gözlemlenebilir sistemler inşa etmek, geliştirme ekiplerinin uygulamanın ne kadar iyi çalıştığını anlayabilmesini sağlar. Gözlemlenebilirlik yaklaşımımız şu amaçlara hizmet eder:

- Uygulama sağlığına bütünsel bir bakış sağlamak
- Müşteri etkisini ve iş performansını ölçmek
- Sistemin operasyonel performansını izlemek
- Sorunları hızlıca tespit edip teşhis etmek

ATEZ'de gözlemlenebilirlik yaklaşımımızın merkezinde Elastic Stack vardır. Loglar Kibana'da toplanır; uygulamalarımız `elastic-apm-agent` ile metriklerini Elastic APM'e gönderir. Bu verileri Elastic APM araçları üzerinden inceleriz. Uyarı mekanizması için doğrudan Elastic APM kullanmıyoruz; bunun yerine ElastAlert kullanıyoruz. İhtiyaç halinde alert akışları bunun üzerine entegre edilebilir.

## Log Management

Logları JSON formatında üretiriz. Prod ortamlarda `INFO` ve üzeri seviyedeki logları, Non-Prod ortamlarda ise `DEBUG` seviyesine kadar olan logları toplarız. Container'ların `stdout` ve `stderr` çıktıları Fluentd üzerinden Elastic Stack'e taşınır.

Bazı durumlarda log seviyesini kod değişikliği yapmadan değiştirmek isteyebiliriz. Bu nedenle log seviyesi konfigürasyonla yönetilebilir olmalıdır. `logger.info`, `logger.debug` gibi uygun seviyelerde loglamak önemlidir. Özellikle AI coding agent'larla çalışırken loglar problem çözümünde ciddi zaman kazandırır. Local ortamda `DEBUG` seviyesi, sorun tespiti için çoğu zaman çok faydalıdır. Cloud ortamlarında varsayılan `LOG_LEVEL` genelde `info` olmalıdır; ihtiyaç halinde geçici olarak düşürülerek daha ayrıntılı çıktı alınabilir.

## Metrics

Kubernetes seviyesindeki metrikleri Prometheus ile, uygulama seviyesindeki metrikleri ise Elastic APM agent ile toplarız.
