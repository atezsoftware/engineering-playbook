# Gözlemlenebilirlik / Observability

Gözlemlenebilir sistemler inşa etmek geliştirme ekiplerinin uygulamanın ne kadar iyi performans gösterdiğini ölçebilmelerini sağlar. Gözlemlenebilirlik şu amaçlara hizmet eder:

- Uygulama sağlığına bütünsel bir bakış sağlamak.
- Müşteri için iş performansını ölçmeye yardımcı olmak.
- Sistemin operasyonel performansını ölçmek.
- Soruna hızlıca ulaşmak için hataları tespit ve teşhis etmek.

ATEZ'de Gözlemlenebilirlik Elastic Stack etrafında derlenmiştir. Loglar Kibanada toplanır, uygulamalarımız elastic-apm-agent ile metrikleri Elastic APM'e gönderir. Elastic APM tool'ları ile de bunları inceleriz. Alert'ler için Elastic APM kullanmıyoruz, ElastAlert isimli bir community plugin aktif, dilerseniz bununla alert'leri entegre edebilirsiniz.

## Log Management

Logları json structure'da basıyoruz, prod ortamlarda INFO ve üzeri seviyedeki logları, non-prod'da ise DEBUG seviyesindeki logları topluyoruz. Fluentd ile container'lardaki stdout ve stderr'e gönderilen her şey Elastic'de toplanır. Bazı durumlarda log seviyesini değiştirmek isteyebiliriz bu nedenle Log seviyesi code değişikliği yapmadan yönetilebiliyor olmalı. Bunun çalışması için logger.info, logger.debug gibi uygun seviyede loglamaya çalışalım, özellikle AI Coding Agent'lar için de LOG'lar problem çözümü için çok faydalı, bu nedenle local'de logger.debug problem tespitinde çok işinize yarayacaktır. cloud ortamlarında LOG_LEVEL genelde info olmalıdır, bir problem tespit etmeye çalıştığınız zaman bunu daha düşük bir seviyeye indirerek örneğin DEBUG çıktılarının da görünmesini sağlayabilirsiniz.

## Metrics

kubernetes seviyesinde metric'leri prometheus ile topluyoruz, application seviyesinde is Elastic APM agent ile.