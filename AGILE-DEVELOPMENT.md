# Agile Development

ATEZ'de Agile prensiplerle çalışırız. Sprint planlama, günlük stand-up ve retrospektiflerle sürekli iyileşmeyi hedefleriz. Takip için Jira, dokümantasyon ve bilgi paylaşımı için Confluence kullanırız.

İşleri Fibonacci ölçeğiyle 1 ile 21 arasında puanlarız. Standart Jira akışına ek olarak `dev-done` ve `test/review` gibi adımlar da kullanırız.

Git dokümanında anlatıldığı gibi, her ticket için branch açar ve işi PR / Code Review süreciyle tamamlarız.

## Code Review / PR

Geliştirmeyi tamamladığımızda ekip arkadaşlarımıza PR açar ve işin Code Review sürecinden geçmesini sağlarız.

Code Review bize şunları sağlar:

- Hataları henüz local branch aşamasındayken daha erken yakalamak
- Kullanılan yaklaşımı, paketi ve teknik kararları ekip içinde görünür kılmak
- Benzer problemlerde ortak bir geliştirme dili oluşturmak
- Kod hakimiyetini ekip geneline yaymak

Böylece ekip, benzer bir problemle karşılaştığında daha tutarlı çözümler üretir ve gereksiz teknoloji çeşitliliğinin önüne geçilir.

[Code Review rehberi](https://google.github.io/eng-practices/review/reviewer/)
