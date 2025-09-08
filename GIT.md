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

## resetting

develop ve test branch'lari deployment branch'laridir, bu branch'lariistediğiniz zaman main'den resetleyebiliyor olmalısınız. Her sprint sonunda bu işlemin yapılması önerilir, reset sonrasın çalışma devam eden deploy edilmiş branch'leri tekrar birleştirmek gerekecektir.
