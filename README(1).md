# Claude Skill Araştırması

Bu depo, Claude'un **Skill**, **Model Context Protocol (MCP)**, **prompt teknikleri** ve **workflow tasarımları** üzerine hazırlanan teknik araştırma raporunu ve bu raporun sunumunu içerir.

Çalışma, bu araçların Fırat Üniversitesi Dijital Dönüşüm ve Yazılım Ofisi bünyesinde nasıl kullanılabileceğini; verimlilik, güvenlik, insan denetimi ve kurumsal uygulanabilirlik açısından değerlendirmektedir.

## Dosyalar

| Belge | Açıklama | Sayfa |
| --- | --- | ---: |
| [Teknik Rapor](docs/claude-skill-teknik-raporu.pdf) | Araştırmanın metodolojisini, kavramsal çerçevesini, testlerini, kullanım örneklerini, risklerini ve önerilerini ayrıntılı biçimde içerir. | 20 |
| [Araştırma Sunumu](docs/claude-skill-arastirmasi-sunumu.pdf) | Teknik rapordaki temel bulguların ve önerilen workflow'ların kısa, görsel özetidir. | 9 |

## Araştırmanın Kapsamı

- Claude Skill'lerinin yapısı ve kullanım alanları
- Model Context Protocol (MCP) ve kurumlara yönelik entegrasyon önerileri
- Açık talimat, few-shot, XML ile görev bölme ve adım adım değerlendirme teknikleri
- Belgelenmiş kullanım örnekleri
- Teknik araştırma ve rapor hazırlama workflow'u
- Test ve hata yönetimi workflow'u
- Veri gizliliği, KVKK, doğrulama ve yetkilendirme riskleri

## Öne Çıkan Bulgular

- **Skill**, belirli bir görevin nasıl ve hangi standartlarla yapılacağını tanımlar.
- **MCP**, Claude'un harici veri kaynakları ve araçlarla standart biçimde bağlantı kurmasını sağlar.
- **Prompt**, tek bir görevin amacını, bağlamını, kısıtlarını ve beklenen çıktı biçimini açıklar.
- **Workflow**, süreç adımlarını, sorumlu rolleri, kullanılan araçları ve insan onayı noktalarını bir araya getirir.
- Araştırmada kullanılan hata senaryosunda açık ve net talimat ile adım adım değerlendirme yaklaşımları en yüksek puanı almıştır.
- Kurum için düşük riskli ilk pilot alan olarak teknik dokümantasyon; daha ileri bir uygulama olarak salt okunur Test ve Hata Takip MCP entegrasyonu önerilmiştir.

## Önerilen Kurumsal Uygulamalar

1. **Yazılım Projesi Dokümantasyon Skill'i**
   - Teknik rapor, API açıklaması, test raporu, kullanım kılavuzu ve sürüm notlarını ortak kurum şablonuna dönüştürür.

2. **KVKK ve Veri Güvenliği Ön Kontrol Skill'i**
   - Kişisel veya hassas bilgi içerebilecek alanları işaretler ve anonimleştirme önerileri sunar.
   - Hukuki uygunluk kararı vermez; nihai değerlendirme yetkili kişide kalır.

3. **Test ve Hata Takip MCP Entegrasyonu**
   - Mevcut hata kayıtlarını incelemeyi, benzer kayıtları belirlemeyi ve ham test notlarını standart hata raporuna dönüştürmeyi destekler.
   - İlk aşamada salt okunur erişimle çalıştırılması; kayıt atama ve kapatma işlemlerinin insan onayına bağlanması önerilir.

## Workflow'lar

### Teknik Araştırma ve Rapor Hazırlama

Konu belirleme → Kaynak araştırma → Bilgi doğrulama → Claude ile taslak → Uzman kontrolü → Belge oluşturma → Yayımlama

### Test ve Hata Yönetimi

Hata bildirimi → MCP ile kayıt kontrolü → Claude ile raporlama → Test uzmanı kontrolü → Geliştiriciye atama → Düzeltme → Yeniden test

## Temel Güvenlik İlkeleri

- Kişisel ve kurumsal veriler için veri minimizasyonu uygulanmalıdır.
- MCP bağlantıları en az ayrıcalık ilkesiyle yapılandırılmalıdır.
- Kritik işlemler insan onayı olmadan gerçekleştirilmemelidir.
- Yapay zekâ çıktıları resmî kaynaklarla ve alan uzmanları tarafından doğrulanmalıdır.
- Üçüncü taraf Skill ve MCP paketlerinin kaynakları, scriptleri ve istediği izinler incelenmelidir.


## Hazırlayan

**Hira Nur Yıldırım**  
Yazılım Mühendisliği  
Fırat Üniversitesi Dijital Dönüşüm ve Yazılım Ofisi  
29 Temmuz 2026

## Not

Bu çalışma, Claude'u kurum uzmanının yerine geçen bir karar sistemi olarak değil; araştırma, taslak hazırlama, dokümantasyon ve süreç standardizasyonunu destekleyen bir yardımcı olarak konumlandırmaktadır.
