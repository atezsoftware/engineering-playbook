# Git Branching Strategy

## Özet

Basit ve kontrollü bir Git akışı hedefliyoruz. Ana geliştirme branch'imiz `main`; deployment'a bağlı branch'lerimiz ise `develop`, `test/v1` ve `release/vx`'tir. Tag kullanımı zorunlu değildir; deploy edilen imajlarda commit hash'i çoğu durumda yeterlidir.

## Git Repository Setup

Her deployable için ayrı repo açmaktan ziyade, birbiriyle ilişkili kodları mümkün olduğunca aynı proje reposunda tutmayı tercih ederiz. Bu nedenle repo'yu kurarken ana proje dizinini en üst seviye olarak belirleyip `git init` işlemini burada yaparız.

Basit bir monorepo yapısı için aşağıdaki örnek iyi bir başlangıçtır:

```bash
my-project-monorepo/
├── .github/                 # GitHub CI/CD workflow'ları
├── apps/                    # Uygulamalar (deployable units)
│   ├── web-ui/              # Web uygulaması
│   ├── rest-api/            # Backend
│   ├── admin-ui/            # Admin FrontEnd
│
├── packages/                # Paylaşılan paketler
│   ├── ui/                  # Shared React component library
│   │   ├── src/
│   │   └── package.json
│   ├── utils/               # Shared utilities
│   └── config/              # ESLint, TypeScript config'leri
│       └── package.json
├── docs/                    # Dokümantasyon
├── libs/                    # Paylaşılan kütüphaneler
│   ├── auth/                # Authentication library
│   └── database/            # Database utilities
```

Bu yapı Node.js projeleri için örnektir; sizin projenizde tüm klasörlerin birebir bulunması şart değildir. Yine de en baştan ana proje dizinini ve uygulama sınırlarını doğru kurmak önemlidir. "Şimdilik tek deployable var" diye aşırı basit bir yapı kurmak, proje büyüdüğünde maliyetli olur.

## main

Her yeni çalışmanın başlangıcı ve sonu `main` olmalıdır.

Tüm geliştirmeler için branch'i `main`'den açarız. Çalışma tüm aşamaları geçip tekrar `main`'e merge edildiğinde feature branch'in işi bitmiş sayılır ve branch silinebilir.

## release/vx

`release/vx`, production'a deploy edilmiş kodu temsil eder.

Release takvimine göre `main` branch'ini buraya merge eder ve canlı çıkışı bu branch üzerinden yaparız. `main`'e giren her değişiklik, zamanı geldiğinde release adayıdır. Özellikle veritabanı migration'ları gibi konular nedeniyle bu geçişi kontrollü yapmak isteriz. Çoğu projede `release` branch'ine commit geldiğinde GitHub Actions çalışır ve canlı deploy süreci başlar.

Canlıdaki bir bug'ı düzeltmek istediğimizde (hotfix), branch'i `main`'den değil `release/vx`'ten açmalıyız. Böylece `main`'de henüz canlıya çıkmamış geliştirmeleri taşımadan yalnızca gerekli düzeltmeyi yapıp `release/vx`'e merge ederek deploy çıkabiliriz.

Hotfix branch'i işini bitirdiğinde `main`'e de merge edilmeli, ardından silinmelidir.

## develop

`develop`, development ortamına deploy edilen branch'tir (`dev-xxx.singlewindow.io`).

Feature branch'lerin ilk durağı çoğu zaman burasıdır. Local'de belli bir noktaya gelen geliştirmeleri bu ortama taşıyarak cloud üzerinde çalıştırabilir, entegrasyonları kontrol edebilir ve frontend/backend koordinasyonunu burada sürdürebiliriz.

Geliştirme yeterince olgunlaştığında feature branch, kabul testi için `test/v1` branch'ine taşınır.

## test/v1

`test/v1`, test ortamına deploy edilen branch'tir (`test-xxx.singlewindow.io`).

Bu ortamı demo ve otomasyon testleri için de kullanırız.

Bir feature'ın `main`'e merge edilmeden önce kabul testini burada geçmesi gerekir. Geri bildirim gelirse çalışmalar yine feature branch üzerinde devam eder.

## Branching & Naming

Tüm geliştirmeler için branch'i `main`'den açarız.

İsimlendirme standardımız şöyledir:

```text
feat/JIRA-123_origin-relation-matrix
fix/JIRA-456_ileri-tarih-kontrolu
hotfix/JIRA-789_critical-issue
```

- `feat/`: yeni geliştirmeler
- `fix/`: bug fix'ler
- `hotfix/`: canlı ortam düzeltmeleri; `release/vx`'ten açılmalıdır

Bunlara ek olarak `docs/`, `ref/` ve `chore/` gibi prefix'ler de uygun senaryolarda kullanılabilir.

### Çoklu branch yapısı

Epic veya birden fazla paralel geliştirme gerektiren story'lerde, ana epic/story kimliğiyle bir üst feature branch açıp alt branch'ler çıkarabilirsiniz. Alt çalışmalar önce bu ara branch'te birleşir, ardından `main`'e gider.

```bash
feat/epic-story-no
  |
  |-- feat/sub-story-1
  |-- feat/sub-story-2
```

## Pull Request

Tüm merge'ler Pull Request (PR) üzerinden yapılır. PR açmadan önce branch'i rebase etmeniz gerekir. Uzun süreli geliştirmelerde her gün `main`'den tekrar rebase almak iyi bir pratiktir.

PR onaylandığında mümkünse `squash and merge` kullanırız. Bu, gerektiğinde değişikliği geri almayı kolaylaştırır ve daha temiz, daha düz bir history oluşturur.

### Integration branch kullanımı

Bazen kendi değişikliklerinizi deployment branch'lerine taşımak için geçici bir integration branch açmanız gerekebilir. Amaç, feature branch'inizi gereksiz merge commit'lerle kirletmeden `develop` veya `test/v1` gibi hedef branch'lere taşıma yapabilmektir.

Örnek isimlendirme şu şekilde olabilir:

```bash
feat/JIRA-123_origin-relation-matrix
feat/JIRA-123-integration
```

Bu durumda `feat/JIRA-123-integration` branch'i feature branch'inizden açılır; deployment'a çıkmak için gereken merge commit'leri bu branch üzerinde tutulur. Böylece asıl feature branch'iniz daha temiz kalır, hedef deployment branch'e taşımayı ise integration branch üzerinden yaparsınız.

Alternatif olarak kendi branch'inizi geçici olarak merge commit'li hale getirip, işiniz bittikten sonra branch geçmişini temizlemek için `git push --force-with-lease` kullanabilirsiniz. Bu yöntem yalnızca size ait veya ekipçe koordine edilmiş branch'lerde kullanılmalıdır; başkalarının aktif kullandığı branch'lerde history rewrite yapmak doğru değildir.

Bu yaklaşım `main`'e merge süreci için geçerli değildir. `main`'e gidecek gerçek çalışma branch'i feature branch'inizin kendisi olmalıdır. İş tamamlandığında branch zaten merge edilecek ve sonrasında silinecektir.

### Git worktree kullanımı

`git worktree`, aynı repository için birden fazla çalışma dizini açmanıza imkân verir. Bu sayede tek bir branch üzerinde çalışırken işinizi yarım bırakıp stash almak veya branch değiştirip çalışma alanını kirletmek zorunda kalmadan, başka bir branch'i ayrı bir dizinde açarak çalışabilirsiniz.

Bu yöntem özellikle iki durumda faydalıdır:

- Aynı anda birden fazla feature üzerinde çalışmanız gerektiğinde
- Bir feature üzerinde çalışırken acil bir bug veya hotfix ihtiyacı çıktığında

Örneğin bir feature üzerinde çalışırken canlıda kritik bir problem çıktıysa, mevcut değişikliklerinizi kenara toplamaya çalışmak yerine yeni bir worktree açıp hotfix branch'inizi orada hazırlayabilirsiniz.

```bash
# main'den yeni bir feature branch'i için ayrı worktree
git worktree add ../my-project-feature-456 -b feat/JIRA-456_new-feature main

# release branch'inden hotfix için ayrı worktree
git worktree add ../my-project-hotfix-789 -b hotfix/JIRA-789_critical-issue release/vx
```

Bu yaklaşımın avantajı, her iş parçasının kendi çalışma dizininde ve kendi branch'inde izole kalmasıdır. Böylece bir feature üzerinde `node_modules`, build çıktıları, local config farkları veya yarım kalmış değişiklikler varken başka bir işe geçmek daha güvenli olur.

`worktree`, feature branch kullanımının yerine geçmez; tam tersine onu daha rahat kullanmanızı sağlar. Her worktree için ayrı bir branch açmanız önerilir. Git zaten aynı branch'in aynı anda birden fazla worktree'de aktif olmasını varsayılan olarak engeller; bu korumayı zorlamaya çalışmak yerine her iş için ayrı branch açmak daha doğru yaklaşımdır.

İşiniz bittiğinde aktif worktree'leri görmek ve artık gerekmeyenleri kaldırmak için şu komutları kullanabilirsiniz:

```bash
git worktree list
git worktree remove ../my-project-feature-456
```

## Resetting

`develop` ve `test` branch'leri deployment branch'leridir. Gerektiğinde bu branch'leri `main`'den resetleyebilmelisiniz. Özellikle sprint sonlarında bu temizliği yapmak faydalıdır. Reset sonrasında hâlâ devam eden ve deploy edilmiş çalışmalar varsa, ilgili feature branch'lerin yeniden hedef branch'lere taşınması gerekir.

## Akış Diyagramı

Aşağıdaki akışta feature branch her zaman `main`'den çıkar. Aynı feature branch önce `develop` ortamına deploy edilmek için, ardından `test/v1` ortamında kabul testi almak için kullanılır. Test onayı geldikten sonra feature branch tekrar `main`'e merge edilir; prod'a çıkış ise zamanı geldiğinde `main`'in `release/vx` branch'ine alınmasıyla yapılır.

Doğrudan `develop` veya `dev` branch'i üzerinde geliştirme yapmak doğru değildir. Bu durumda branch üzerinde biriken test edilmemiş değişiklikler birbirine karışır; tek bir feature'ı güvenle ayırıp `main` ve sonrasında prod akışına taşımak mümkün olmaz.

### Önerilen akış

```mermaid
flowchart TD
  M[main]
  F[feat/JIRA-123_ornek-feature]
  D[develop<br/>DEV deployment branch]
  T[test/v1<br/>TEST deployment branch]
  OK{Test onayi var mi?}
  R[release/vx]
  P[PROD environment]

  M -->|branch cikar| F
  F -->|DEV'e deploy etmek icin merge et| D
  F -->|TEST'e deploy etmek icin merge et| T
  T --> OK
  OK -->|evet| M
  OK -->|hayir, gelistirmeye devam| F
  M -->|release zamani| R
  R -->|deploy| P
```

---

### Yanlış akış: `dev` branch'inde doğrudan geliştirme

```mermaid
flowchart TD
  D2[develop/dev]
  U[Test edilmemis feature'lar<br/>A + B + C]
  Q{Tek bir feature<br/>guvenle ayrisilabiliyor mu?}
  N[Hayir<br/>main'e ve prod'a<br/>tasinamaz]

  D2 -->|dogrudan commit| U
  U --> Q
  Q -->|hayir| N
```
