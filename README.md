# KrediPro — Kredi, Faiz ve Ödeme Planı Hesaplayıcı

Bireysel ve kurumsal kredilerin gerçek maliyetini hesaplayan mobil uygulama. Faize ek olarak BSMV ve KKDF vergilerini de hesaba katar; aylık ödeme planını, toplam maliyeti ve farklı kredi tekliflerinin karşılaştırmasını tek ekranda gösterir. Flutter ile tek başıma tasarlayıp geliştirdim. Aynı kod Android, iOS, web ve masaüstünde çalışır.

> **Not:** Kaynak kod bu depoda paylaşılmıyor. Bu sayfa uygulamanın kapsamını ve teknik yapısını anlatır.

*English summary below.*

| Hesaplama | Sonuç | Ödeme planı | Karşılaştırma |
|---|---|---|---|
| ![Hesaplama](ekranlar/1-hesapla.jpg) | ![Sonuç](ekranlar/2-sonuc.jpg) | ![Amortizman tablosu](ekranlar/3-amortizman.jpg) | ![Senaryo karşılaştırma](ekranlar/4-karsilastir.jpg) |

## Neler yapıyor

- **Dört kredi türü:** ihtiyaç, taşıt, konut ve kurumsal.
- **Vergili gerçek maliyet:** faizin üzerine BSMV ve KKDF eklenir; toplam ödeme, toplam faiz, toplam vergi ve efektif yıllık faiz ayrı ayrı gösterilir.
- **Maliyet dağılımı:** ödenen paranın ne kadarının anapara, faiz ve vergi olduğu oranlarıyla gösterilir.
- **Amortizman tablosu:** her ay için taksit, anapara, faiz ve kalan borç.
- **Senaryo karşılaştırma:** farklı tutar, vade, faiz ve kredi türlerini yan yana koyup en uygun teklifi bulma.
- **Hesaplama geçmişi:** yapılan hesaplamalar telefonda saklanır ve sonra yeniden açılabilir.

## Teknik yapı

| Katman | Kullanılan |
|---|---|
| Uygulama | Flutter, Dart 3 |
| Tasarım | Material Design 3, kendi renk ve yazı teması |
| Hesap motoru | Eşit taksitli (anüite) ödeme formülü, aylık faiz üzerinden vergi hesabı |
| Yerel kayıt | shared_preferences (geçmiş telefonda tutulur; sunucuya veri gitmez) |
| Platformlar | Android, iOS, web, Windows, macOS, Linux |

**Öne çıkan tasarım kararları**

- **Hesap motoru arayüzden ayrı:** tüm hesaplar tek bir sınıfta, ekranlardan bağımsız; bu yüzden aynı hesap her ekranda tutarlı sonuç verir.
- **Gizlilik:** uygulama internete bağlanmaz, girilen tutarlar cihazdan çıkmaz.
- **Tek kod, çok platform:** aynı kaynaktan telefon, tarayıcı ve masaüstü sürümleri derlenir.

---

## English summary

**KrediPro** is a Flutter app that calculates the true cost of personal and business loans in Turkey. On top of interest it applies the BSMV and KKDF taxes, then shows the monthly installment, total payment, total interest and tax, effective annual rate, a full amortization schedule, and a side-by-side comparison of loan scenarios. Calculation history is stored locally on the device; no data leaves the phone. I designed and built it as a solo developer; the same codebase runs on Android, iOS, web and desktop.

**Stack:** Flutter / Dart 3, Material Design 3, shared_preferences for local storage, a UI-independent calculation engine based on the annuity formula.
