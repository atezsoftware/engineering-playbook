# Continuous Integration and Continuous Delivery

CI/CD süreçlerimiz, geliştirme ve DevOps ekiplerinin birlikte yürüttüğü otomasyon odaklı bir akış olarak tasarlanır.

## Continuous Integration

CI altyapısı DevOps ekibi tarafından hazırlanır. Yeni projelerde resource tanımları, yönlendirmeler ve ortam hazırlıkları da bu sürecin bir parçasıdır. Geçmişte Jenkins kullanıyorduk; güncel projelerde GitHub Actions, bazı yeni projelerde ise AWS CodeBuild kullanıyoruz.

Monorepo yapısında GitHub Actions tanımları repo içinde tutulur. Deployment branch'lerine bağlı trigger'lar sayesinde `git push` ile pipeline tetiklenir. Gerekirse GitHub üzerinden action manuel olarak da çalıştırılabilir. Dockerfile'lar da repo içinde tutulur ve ekip tarafından yönetilir.

Projelerin kendi repolarına ek olarak DevOps repomuz da CI/CD akışının parçasıdır. Environment variable'lar ve Kubernetes konfigürasyonları bu repoda merkezi olarak yönetilir. `dev`, `test` ve `prod` dizinlerinde ortama özel konfigürasyonlar tutulur.

Build otomasyonu en az şunları içermelidir:

- Build adımı
- Unit testler
- Style check (`linter` ve `formatter`)

## Amaç

CI otomasyonu, yazılım yaşam döngüsünün ayrılmaz bir parçasıdır. Temel amacı entegrasyon hatalarını azaltmak ve ekip genelinde geliştirme hızını artırmaktır.

Sağlam bir build pipeline'ı şunları sağlar:

- Ekip hızını artırır.
- Entegrasyon problemlerini azaltır.
- Yayın tarihlerindeki son dakika kaosunu önler.
- Yerel değişikliklerin sistem genelindeki etkisi için hızlı geri bildirim sağlar.
- Build ve deployment aşamalarını birbirinden ayırır.
- Build başarıları ve hataları etrafında metrik üretir.
- Ekip genelinde görünürlüğü artırarak iletişimi güçlendirir.
- İnsan hatasını azaltır.

## Continuous Delivery

Kalite kontrolünden geçen geliştirmeleri hızlı ve kontrollü şekilde canlıya alabilmek isteriz. Yeni bir feature yayına alınırken business tarafıyla koordinasyon gerekir. Bugfix, observability veya performans gibi geliştirmeler ise müşteriyi mümkün olduğunca etkilemeden ve kontrollü biçimde yayına alınabilmelidir.

### Secrets / Vault

DevOps projesinde Vault'tan export edilecek secret'ları tanımlarız. Deploy edilen uygulama, başlamadan önce bu secret'ları yükler.

Örnek bir başlangıç komutu:

```bash
bash -c 'source /vault/secrets/config && npm start'
```

Yetkiniz varsa container içinde şu şekilde kontrol edebilirsiniz:

```bash
cat /vault/secrets/config
```
