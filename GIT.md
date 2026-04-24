# Git Branching Strategy

## Özet

Basit bir git akışı hedefliyoruz, ana geliştirme branch'i ve deployment'a bağlı 3 ayrı branch, tagging vs kullanılmıyor, deploy'larda kullanılan imaj'larda commit hash'i yeterli oluyor.

## Git Repository Setup

Her deployable için bir git repo olmasından ziyade her proje için bir git repo olması, içinde bir biriyle ilişkili kodların bir arada durması açısından önemlidir. Bu nedenle öncelikle git repo'nuzu ayarlarken bir ana proje dizini açıp o seviye git init yapılmalı. Basit bir mono repo yapısı olarak şunu kullanabilirsiniz.

```bash
my-project-monorepo/
├── .github/                 # GitHub CI/CD workflow'ları
├── apps/                    # Uygulamalar (deployable units)
│   ├── web-ui/              # Web uygulaması
│   ├── rest-api/            # Backend
│   ├── admin-ui/            # Admin FrontEnd
│
├── packages/                # Paylaşılan paketler (npm packages)
│   ├── ui/                  # Shared React component library
│   │   ├── src/
│   │   └── package.json
│   ├── utils/               # Shared utilities
│   └── config/              # ESLint, TypeScript configleri
│       └── package.json
├── docs/                    # Documentation
├── libs/                    # Paylaşılan kütüphaneler
│   ├── auth/                # Authentication library
│   └── database/            # Database utilities

```

Bu nodejs için örnek bir yapı, sizin projenizde bunların hepsi olmak zorunda değil. Mutlaka ana bir proje dizini, içine apps ve sonrasında sizin başladığınız ilk projeniz burada olmalıdır. Çoğu projede tek repo olarak başlansada sonrasında ek uygulamalar geldiği için monorepo yapısında ilerlenemedi, bu nedenle bu proje tek deployable olacak diye basit başlayalım diye düşünmeyin.

## main

Her yeni çalışmanın başı ve sonu bu branch olmalı.

Tüm geliştirmeler için buradan branch alırız, branch'ınız tüm aşamaları geçip buraya merge edildigine feature branch'ınızla işiniz bitmiş demektir, artık silebilirsiniz.

## release/vx

production'a deploy edilmiş koddur.

Release takvimine bağlı olarak main branch'i buraya merge edip, geliştirmeleri canlıya buradan cıkacarız. main'e atılan her şey takvimi geldiğinde release edilecektir. db migration gibi konuları da düşünerek bunu kontrollü gerçekleştirmek isteriz. Yine de çoğu projemizde release'e commit atıldığında Github Actions çalışır ve canlıya deploy olur.

Canlıdaki bir bug'ı fix etmek istediğimizde (hotfix), main'den degil, release'den branch almalıyız. Böylece main'deki henüz canlıya atılmamış  geliştirmeleri canlıya atmak zorunda kalmadan problemi çözüp release'e merge ederek deploy çıkabiliriz.

Hotfix branch'ını main'e merge ettikten sonra silebilirsiniz.

## develop(ment)

Geliştirme ortamına deploy edilen branch. (DEV-xxx.singlewindow.io)

Geliştirme yaptığımız tüm branch'lerin ilk durağı burasıdır, local'deki çalışmalar bir noktaya ulaştığında geliştirmeleri deploy edip cloud'da çalıştırabilir ve test edebiliriz, frontend/backend tarafında çalışma gerektiği durumda çalışmalara bu ortamda koordine olarak devam ederiz.

 gelistirmeler tamamlaninca feature branch'ı test edilmek üzere test branchine tasiriz.

## test/v1

Test ortamına deploy edilen branch. (TEST-xxx.singlewindow.io)

Bu ortamı DEMO ve OTOMASYON testlerini koşmak için de kullanıyoruz.

Feature'un main'e birleştirilmeden önce kabul testi için buraya deploy edilmesi gerekir. Feature'la ilgili çalışmalar geri dönüşlere göre yine feature branch üzerinde devam eder.

## Branching & Naming

Tüm geliştirmeler için main'den branch alırız;

İsimlendirme standardımız şu şekilde;

feat/ticket-code_tanim-icin-birkac-kelime

feat/JIRA-123_origin-relation-matrix (yeni geliştirmeler için)

fix/JIRA-456_ileri-tarih-kontrolu (bug fix'ler için)

release'den branch aldiginizde feature yerine hotfix kullanmaliyiz.

hotfix/JIRA-789_critical-issue (canlı ortam/prod fix'leri için, release/vX den branch almalıyız)

bunlar dışında docs, ref, chore gibi prefixler'de uygun senaryolarda kullanılabilir.

### multi branch

epic veya birden fazla development gereken story'ler de ana epic/story id'si ile bir feature branch oluşturup, bu branch'ten feature branch'leri oluşturabilirsiniz, en son her şey ilk önce bu branch'te merge olur, sonrasında main'e gider.

```bash
feat/epic-story-no
  |
  |-- feat/sub-story-1
  |-- feat/sub-story-2
```

## pull request

tum merge'ler pull request (PR) ile yapılır, PR açmadan once 'rebase' etmeniz gerekir, normal çalışma akışında, uzun sureli development'larda, her gün main'den tekrar rebase edilmesi önerilir.

PR'lari onayladığınızda ise, squash and merge seçenegi ile merge etmeniz bu degişikliğin geri alınması gibi senaryolarda yardımcı olacaktır. Ayrıca temiz ve düz bir history oluşmasını sağlar.

### integration branch kullanimi

Bazen kendi değişikliklerinizi deployment branch'lerine taşımak için geçici bir integration branch açmanız gerekebilir. Amaç, kendi feature branch'inizi gereksiz merge commit'lerle kirletmeden `develop` veya `test/v1` gibi hedef branch'lere taşıma yapabilmektir.

Örnek isimlendirme şu şekilde olabilir:

```bash
feat/JIRA-123_origin-relation-matrix
feat/JIRA-123-integration
```

Bu durumda `feat/JIRA-123-integration` branch'i feature branch'inizden açılır; deployment'a çıkmak için gereken merge commit'leri bu branch üzerinde tutulur. Böylece asıl feature branch'iniz daha temiz kalır, hedef deployment branch'e taşımayı ise integration branch üzerinden yaparsınız.

Alternatif olarak kendi branch'inizi geçici olarak merge commit'li hale getirip, işiniz bittikten sonra branch geçmişini temizlemek için `git push --force-with-lease` kullanabilirsiniz. Bu yöntem sadece size ait veya ekipçe koordine edilmiş branch'lerde kullanılmalıdır; başkalarının aktif kullandığı branch'lerde history rewrite yapmak doğru değildir.

Bu yaklaşım `main`'e merge süreci için geçerli değildir. `main`'e gidecek gerçek çalışma branch'i feature branch'inizin kendisi olmalıdır. İş tamamlandığında branch zaten merge edilecek ve sonrasında silinecektir.

### git worktree kullanimi

`git worktree`, aynı repository için birden fazla çalışma dizini açmanıza imkan verir. Bu sayede tek bir branch üzerinde çalışırken işinizi yarım bırakıp stash almak veya branch değiştirip çalışma alanını kirletmek zorunda kalmadan, başka bir branch'i ayrı bir dizinde açarak çalışabilirsiniz.

Bu yöntem özellikle iki durumda faydalıdır:

- Aynı anda birden fazla feature üzerinde çalışmanız gerektiğinde
- Bir feature üzerinde çalışırken acil bir bug veya hotfix ihtiyacı çıktığında

Örneğin bir feature üzerinde çalışırken canlıda kritik bir problem çıktıysa, mevcut değişikliklerinizi kenara toplamaya çalışmak yerine yeni bir worktree açıp hotfix branch'inizi orada hazırlayabilirsiniz.

```bash
# main'den yeni bir feature branch'i için ayri worktree
git worktree add ../my-project-feature-456 -b feat/JIRA-456_new-feature main

# release branch'inden hotfix için ayri worktree
git worktree add ../my-project-hotfix-789 -b hotfix/JIRA-789_critical-issue release/vx
```

Bu yaklaşımın avantajı, her iş parçasının kendi çalışma dizininde ve kendi branch'inde izole kalmasıdır. Böylece bir feature üzerinde node_modules, build çıktıları, local config farkları veya yarım kalmış değişiklikler varken başka bir işe geçmek daha güvenli olur.

`worktree`, feature branch kullanımının yerine geçmez; tam tersine onu daha rahat kullanmanızı sağlar. Her worktree için ayrı bir branch açmanız önerilir. Git zaten aynı branch'in aynı anda birden fazla worktree'de aktif olmasını varsayılan olarak engeller; bu korumayı zorlamaya çalışmak yerine her iş için ayrı branch açmak daha doğru yaklaşımdır.

İşiniz bittiğinde aktif worktree'leri görmek ve artık gerekmeyenleri kaldırmak için şu komutları kullanabilirsiniz:

```bash
git worktree list
git worktree remove ../my-project-feature-456
```

## resetting

develop ve test branch'lari deployment branch'laridir, bu branch'lariistediğiniz zaman main'den resetleyebiliyor olmalısınız. Her sprint sonunda bu işlemin yapılması önerilir, reset sonrasın çalışma devam eden deploy edilmiş branch'leri tekrar birleştirmek gerekecektir.

## Akış Diyagramı

Aşağıdaki akışta feature branch her zaman `main`'den çıkar. Aynı feature branch önce `develop` ortamına deploy edilmek için, ardından `test/v1` ortamında kabul testi almak için kullanılır. Test onayı geldikten sonra feature branch tekrar `main`'e merge edilir; prod'a çıkış ise zamanı geldiğinde `main`'in `release/vx` branch'ine alınmasıyla yapılır.

Doğrudan `develop`/`dev` branch'i üzerinde geliştirme yapmak doğru değildir. Bu durumda branch üzerinde biriken test edilmemiş değişiklikler birbirine karışır; tek bir feature'ı güvenle ayırıp `main` ve sonrasında prod akışına taşımak mümkün olmaz.

### Onerilen akis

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

### Yanlis akis: dev branch'inde dogrudan gelistirme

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
