# Kafeterya Sipariş Sistemi: Çevik Proje Yönetimi (Scrum)

**TBS418 Çevik Proje Yönetimi** dersi kapsamında dört kişilik **Takım PYT**'nin, bir **Kafeterya Sipariş Sistemi**'ni Scrum yöntemiyle iki sprintte geliştirme sürecini anlatan proje sonuç raporu.

📄 **Raporun tamamı:** [Cevik Proje Yönetimi.pdf](Cevik%20Proje%20Y%C3%B6netimi.pdf) (58 sayfa, Türkçe, 24 Aralık 2025)

> Bu repo yazılımın kaynak kodunu değil, **proje yönetimi sürecini belgeleyen raporu** içerir. Kod örnekleri, ekran görüntüleri ve çizenekler raporun içinde yer alır.

---

## Proje hakkında

Kafeterya için ürün, müşteri, sipariş ve ödeme bilgilerinin yönetildiği bir sipariş sistemi geliştirildi. Sistemin karşılaması beklenen üç temel gereksinim:

1. Ürün bilgilerini giriş ve güncelleme
2. Müşteri bilgilerini kayıt, sorgulama ve güncelleme
3. Sipariş ve ödeme bilgilerini kayıt, sorgulama ve güncelleme

### Kullanılan teknolojiler

| Alan | Araç |
|---|---|
| Programlama dili | Java (BlueJ) |
| Arayüz | Java masaüstü arayüzü (ürün ekleme, müşteri ekleme, ödeme ekranları) |
| Veritabanı | MySQL, JDBC bağlantısı |
| Veritabanı tasarımı | MySQL Workbench (EER çizeneği) |
| Proje yönetimi | GitHub Projects (Scrum görev tahtası, sprint backlog) |

**Veritabanı tabloları:** `urun`, `UrunGrubu`, `musteri`, `odeme`, `kafeterya`, `Kasa`

## Takım ve roller

| Rol | Kişi | Sorumluluk |
|---|---|---|
| Scrum Master | Prof. Dr. Murat Paşa Uysal | |
| Product Owner | Doğa Su Türkileri | Proje sonuç raporu ve dokümantasyon |
| Development Team | Furkan Efe Tuğrul | İş süreçlerinin ve sistemin analizi |
| | Mina Özcan | UML ile yazılım tasarımı |
| | Süleyman Efe Sağlam | Yazılım testi |

Kodlama aşamasında Development Team'in dört üyesi de görev aldı.

## Scrum süreci

### Product Backlog

Gereksinimler dört kullanıcı hikâyesine (user story) dönüştürüldü. Her biri yaklaşık iki haftalık iş olarak tahmin edildi:

| # | Kullanıcı hikâyesi | Öncelik |
|---|---|---|
| 1 | Veri giriş elemanı olarak ürün bilgilerini kaydetmek, sorgulamak ve güncellemek; böylece ürün envanterini oluşturmak | 1 |
| 2 | Sistem yöneticisi olarak kullanıcı bilgilerini kaydetmek, sorgulamak ve güncellemek; böylece sistemi ve kullanıcıları takip etmek | 2 |
| 3 | Müşteri olarak müşteri bilgilerini kaydetmek, sorgulamak ve güncellemek; böylece siparişleri takip etmek | 3 |
| 4 | Müşteri olarak sipariş ve ödeme işlemlerini yapmak ve takip etmek | 4 |

### Sprint 1 (Ekim 2025)

- **Kapsam:** 1. ve 2. kullanıcı hikâyeleri
- **Planlama:** Takım kapasitesi 204–367 saat, gereken iş gücü yaklaşık 288 saat olarak hesaplandı
- **Yapılanlar:** İhtiyaç analizi, UML çizenekleri (use case, activity, sınıf), veri akış çizenekleri (seviye 0, 1, 2), varlık-bağıntı çizeneği ve veritabanının oluşturulması, ürün, müşteri ve ödeme modüllerinin kodlanması
- **Review (20 Ekim 2025):** Ürün, müşteri ve ödeme bilgileri modülleri canlı demo ile gösterildi. Product Owner işlevselliği yeterli buldu, arayüz için küçük iyileştirmeler önerdi.

### Sprint 2 (Aralık 2025)

- **Kapsam:** 3. ve 4. kullanıcı hikâyeleri, sipariş ve ödeme süreçlerinin entegrasyonu, test senaryoları, arayüz iyileştirmeleri
- **Yapılanlar:** Ürün listeleme geliştirildi, müşteri, sipariş ve ürün sınıfları arasındaki ilişkiler gözden geçirildi, arayüz tasarlandı, kod gözden geçirme oturumu yapıldı, son testler tamamlanıp hatalar giderildi
- **Review (12 Aralık 2025):** Sipariş, müşteri ve ürün modüllerinin kayıt, güncelleme ve sorgulama işlevleri tamamlandı.

### Retrospektiflerden öğrenilenler

- ✅ İşlerin önceliklendirilmesi sayesinde planlanan işler zamanında bitti.
- ✅ Kod gözden geçirme oturumları geliştirme kalitesini artırdı.
- ✅ Sprint hedeflerini küçük, yönetilebilir parçalara bölmek daha tutarlı sonuç verdi.
- ⚠️ Test otomasyonuna ve test süreçlerine yeterince zaman ayrılamadı.
- ⚠️ Teknik borçlar ertelendi; bunun sonraki sprintlerde iş yükünü artırabileceği öngörüldü.

## Raporun içeriği

| Bölüm | Konu | Sayfa |
|---|---|---|
| 1 | Proje yönetim yapısı: roller ve sorumluluklar | 4 |
| 2 | Proje yönetim platformu: grup, proje ve üyelerin oluşturulması | 5 |
| 3.1–3.3 | Yazılım gereksinimleri, Product Backlog, story point'ler, sürüm planlaması | 7 |
| 3.4 | Proje başlangıcında Scrum görev tahtası | 11 |
| 3.5 | **Sprint 1:** planlama, kabul ve tamamlama ölçütleri, iş gücü tahmini, tasarım, veritabanı, kodlama, test, burndown grafikleri, daily scrum, review, retrospective | 12 |
| 3.6 | **Sprint 2:** aynı başlıklar | 38 |
| 3.7 | Risk yönetimi: risklerin belirlenmesi, analizi, önceliklendirilmesi, önlemler ve izlenmesi | 54 |
| 3.8 | Yazılım kalite yönetimi: ISO/IEC 25000 (SQuaRE) kalite modelleri, ölçümü, ihtiyaçları ve değerlendirmesi | 56 |

## Risk yönetimi özeti

| Öncelik | Risk |
|---|---|
| Yüksek | Test süreçlerinin yetersiz kalması; sipariş–ödeme entegrasyonunda çıkabilecek hatalar |
| Orta | Zaman yönetiminde aksaklık; görev dağılımında dengesizlik; gerçekçi olmayan hedefler |
| Düşük | Ekip içi küçük koordinasyon sorunları |

Riskler; Daily Scrum, Sprint Review ve Retrospective toplantılarında izlendi. Görevler ekip kapasitesine göre dağıtıldı, gerektiğinde yeniden paylaştırıldı.

---

*Rapor, Prof. Dr. Murat Paşa Uysal'ın Scrum Proje İlerleme Raporu şablonu kullanılarak hazırlanmıştır.*
