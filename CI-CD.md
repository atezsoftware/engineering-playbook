# Continous Integration and Continous Development

## Continous Integration

CI'ı DevOps ekibi kuruyor bizim için, (yeni projeyle beraber resource tanımları, yönlendirme vs gibi tanımlamalar da gerektiği için), önceleri Jenkins kullanıyorduk, güncel olarak Github Actions kullanıyoruz, prod ve dev için iki ayrı runner'ımız var, yeni projelerde runner yerine AWS CodeDeploy kullanılıyor.

Monorepo içinde duruyor github action'ları, deployment branch'larına bağlı trigger'lar tanımlı olduğu için git push'la beraber tetiklenen bir süreç vardır, ayrıca GitHub üzerinde action'ı kendiniz de tetikleyebilirsiniz. Dockerfile da aynı şekilde repo içinde duruyor, kendimiz hazırlıyoruz.

Projelerin kendi repoları dışında devops repomuz da CI/CD süreçlerinde kullanılır, environment variable'ları ve k8s konfigürasyonu bu projede merkezi olarak yönetilir. devops reposunda dev, test, prod gibi directory'ler içinde ayrı configurasyonlar tutulur.

Build Otomasyonu şunları içermelidir;

- Build Task
- Unit Test
- Style Check (Linters & Formatters)

## Amaç

CI Otomasyonu yazılım yaşam döngüsünün (SDLC) ayrılmaz bir parçasıdır ve amacı, derleme entegrasyon hatalarını azaltmak ve bir geliştirici ekibi genelinde hızı en üst düzeye çıkarmaktır.
Sağlam bir derleme otomasyon pipeline'ı şunları yapar:

- Ekip hızını artırır
- Entegrasyon problemlerini önler
- Yayın tarihlerindeki son dakika kaosundan kaçınır
- Yerel değişikliklerin sistem genelindeki etkisi için hızlı bir geri bildirim döngüsü sağlar
- Derleme ve dağıtım (deployment) aşamalarını birbirinden ayırır
- Derleme hataları / başarıları etrafında metrikleri ölçer ve raporlar
- Ekip genelinde görünürlüğü artırarak daha sıkı bir iletişim sağlar
- İnsan hatalarını azaltır; ki bu muhtemelen derlemeleri otomatikleştirmenin en önemli kısmıdır.

## Continous Delivery

Kalite testini geçen geliştirmeleri, hızlı ve kontrollü bir şekilde canlıya almak istiyoruz, yeni bir feature çıktığımız zaman business tarafıyla organize etmemiz gerekir, diğer durumlarda bugfix,observability, performans gibi farklı nedenlerle yapılan geliştirmeleri müşteriyi etkilemeyecek şekilde hızlıca canlıya çıkabiliriz.

### Secrets, Vault

devops projesinde vault'un export edeceği secret'ları ayarlarız, deploy edilen kod, uygulamadan önce bu secret'ları yükler.

Örnek bir docker start komutu;

``` bash
bash -c 'source /vault/secrets/config && npm start'
```

shell ile sizde şu şekilde bu secret'ları yetki dahilinde kontrol edebilirsiniz.

``` bash
cat /vault/secrets/config
```
