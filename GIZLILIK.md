# Gelecek Bilimde uygulamaları gizlilik politikası

Yürürlük tarihi: 1 Aralık 2026

Bu politika Gelecek Bilimde'nin mobil uygulamalarını kapsar:

- Android: Google Play sürümü ve F-Droid sürümü
- iOS: App Store sürümü ve AltStore sürümü

Uygulamaların kaynak kodu açıktır; aşağıda yazılanları kodda doğrulayabilirsiniz: [Android](https://github.com/gelecekbilimde/android-new), [iOS](https://github.com/gelecekbilimde/iOS).

## Kısaca

- **Hesap yok.** Uygulamada giriş veya üyelik yoktur. Adınızı, e-postanızı ya da telefon numaranızı istemiyoruz.
- **Reklam ve izleme yok.** Reklam göstermeyiz. Reklam kimliğini (Android'de AD_ID, iOS'ta IDFA) kullanmayız. Kullanım analitiği toplamıyoruz.
- **Verileriniz cihazınızda kalır.** Ayarlarınız, kaydettiğiniz yazılar, kişisel akış ("Sana göre") modeli ve indirdiğiniz yayınlar yalnızca telefonunuzda saklanır.
- **Veri satmayız ve paylaşmayız.**

## Cihazınızda kalan bilgiler

Aşağıdakiler yalnızca telefonunuzda saklanır ve bize ya da başka birine gönderilmez:

- Ayarlar: tema, akış kaynakları, DergiPark dergileri, arXiv alanları, okuma ayarları, bildirim tercihleri.
- Kaydedilenler.
- Kişisel akış modeli. Açtığınız, indirdiğiniz ve "Daha fazla / Daha az böyle" dediğiniz içeriklerden ve içe aktardığınız Zotero kütüphanesinden öğrenilen kelime ağırlıklarıdır.
- İndirdiğiniz bilimsel yayınlar (PDF).
- Sesli okuma cihazın kendi metin okuma özelliğiyle yapılır.

**Yedekle** dediğinizde bu bilgiler sizin seçtiğiniz bir dosyaya yazılır; dosya size aittir.

Android'de telefonun kendi yedeklemesi açıksa ayarlar, kişisel akış modeli ve Kaydedilenler Android'in otomatik yedeğine girer. Bu yedek Google hesabınızda saklanır ve ekran kilidi varsa uçtan uca şifrelenir; telefondan telefona aktarımda da taşınır. Biz bu yedeği göremeyiz. İndirilen PDF'ler ve hata günlüğü yedeklemeye dahil edilmez. iOS'ta bu bilgiler telefonun kendi iCloud ya da bilgisayar yedeğine girer.

Uygulamayı silmek cihazdaki bu bilgilerin hepsini siler.

## İçeriğin alındığı yerler

Uygulama içerikleri doğrudan kaynaklarından indirir. Bu bağlantılarda kaynak sunucular, her internet bağlantısında olduğu gibi IP adresinizi ve cihaz türünüzü (user agent) görebilir. Bu sunucuların her birinin kendi gizlilik politikası vardır.

- Makaleler: gelecekbilimde.net.
- Videolar: YouTube Data API ve YouTube oynatıcısı (Google). Video oynatılırken YouTube'un kendi koşulları ve [Google Gizlilik Politikası](https://policies.google.com/privacy) geçerlidir. iOS'ta oynatıcı çerez kullanmayan youtube-nocookie.com adresinden açılır. F-Droid ve AltStore sürümleri videoları doğrudan YouTube'dan alır.
- Podcast: podcast yayın akışı (Spotify for Creators / Anchor).
- Bilim Akışı: seçtiğiniz haber siteleri, dergiler, arXiv, bioRxiv, medRxiv ve DergiPark'ın herkese açık RSS/Atom akışları. Bir yayını indirdiğinizde PDF, yayının kendi sitesinden indirilir.
- Canlı yayın denetimi (F-Droid sürümü): YouTube ve Kick'in herkese açık sayfaları.

Akış ya da bildirimler için Gelecek Bilimde'nin kendi sunucusu kullanılıyorsa, bu sunucuya yalnızca istenen içerik (ör. akış filtresi) ve bildirim kaydı gönderilir. Kişisel bir bilgi gönderilmez.

## Bildirimler

- **Google Play ve App Store sürümleri:** Bildirimler Firebase Cloud Messaging (Google) ile gönderilir. Bildirimleri açtığınızda cihazınıza Firebase tarafından rastgele bir bildirim jetonu verilir. Uygulama bu jetonla yalnızca seçtiğiniz konulara abone olur: yeni yazılar, yeni videolar, canlı yayınlar. Jetonda adınız ya da iletişim bilginiz bulunmaz. Bildirimleri kapattığınızda abonelik kaldırılır.
- **F-Droid sürümü:** Google servislerini kullanmaz. Yeni içerik denetimi cihazda yapılır. Sunucu tanımlıysa, kendi seçtiğiniz bir UnifiedPush dağıtıcısı (ör. ntfy) kullanılır.
- **Yeni bilimsel yayın bildirimleri:** Tamamen cihazda üretilir. Uygulama seçtiğiniz kaynakların herkese açık akışlarına bakar; bize bir şey gönderilmez.
- **AltStore sürümü:** Firebase bildirimleri çalışmaz. Yeni bilimsel yayın bildirimleri çalışır.

## Çökme raporları ve analitik

Uygulamalar çökme raporu ya da kullanım analitiği göndermez. Firebase Analytics, Crashlytics ya da benzeri izleyiciler kullanılmaz.

Uygulama çökerse, ayrıntılar **Ayarlar > Hata günlüğü**'nde yalnızca cihazda saklanır. Bunlar hatanın türü, kod satırları (iOS'ta kod adresleri), uygulama ve işletim sistemi sürümü ve cihaz modelidir. iOS'ta bu bilgiyi Apple'ın cihazdaki MetricKit tanılaması bir sonraki açılışta uygulamaya verir. Hata mesajları yazılmaz ve en fazla son 5 kayıt tutulur. Günlüğü görebilir, silebilir ya da isterseniz "Gönder" ile bize iletebilirsiniz (örneğin e-posta yoluyla). Hiçbir şey kendiliğinden gönderilmez.

Bir sorunu aşağıdaki iletişim adresinden ya da GitHub üzerinden de bildirebilirsiniz.

## İzinler

- **İnternet ve ağ durumu:** içerikleri indirmek ve bağlantı yokken denetimleri ertelemek için.
- **Bildirim:** yalnızca bildirimleri açarsanız istenir.
- **Ön plan hizmeti (medya oynatma) ve uyanık tutma:** podcast ve sesli dinleme, ekran kapalıyken de çalabilmesi için.
- **Açılışta çalışma:** telefon yeniden başladığında yeni içerik denetimlerinin kaldığı yerden devam etmesi için.
- **Bildirim alma (yalnızca Google Play sürümü):** Firebase Cloud Messaging bildirimleri için.

Konum, kişiler, kamera, mikrofon ya da dosyalarınıza genel erişim izni istemiyoruz. Dosya yalnızca siz seçtiğinizde açılır; örneğin, bir yedek ya da Zotero dosyası.

## Çocuklar

Uygulamalar her yaştan bilim meraklısına yöneliktir. Kimseden, çocuklar dahil, kişisel bilgi istemeyiz ve toplamayız.

## Değişiklikler

Bu politika değişirse, güncel hali bu sayfada yayımlanır ve yürürlük tarihi güncellenir. Değişikliklerin geçmişini bu sayfanın GitHub geçmişinde görebilirsiniz.

## İletişim

Sorularınız için: **info@gelecekbilimde.net**
Gelecek Bilimde · [gelecekbilimde.net](https://gelecekbilimde.net)

---

## Privacy policy (English summary)

Effective: 1 December 2026. This summary covers the Gelecek Bilimde apps: Android (Google Play and F-Droid) and iOS (App Store and AltStore). The Turkish text above is the full policy.

- **No accounts, ads, advertising ID or usage analytics.** We do not collect your name, email address, or phone number.
- **Settings, bookmarks, the on-device "For you" model and downloaded papers stay on your device.** A backup file is written only where you choose.
- **Content is fetched directly from its sources.** These are gelecekbilimde.net, YouTube, the podcast feed, and public RSS/Atom feeds of news sites, journals, arXiv and DergiPark. As with any connection, those servers can see your IP address.
- **Notifications.** On the Google Play and App Store versions, they use Firebase Cloud Messaging: a random token is subscribed to the topics you choose. The F-Droid version uses no Google services. New-paper alerts are generated on the device.
- **No crash reporting or analytics SDKs** (no Firebase Analytics, no Crashlytics). Crash details are kept only on the device (Settings > Error log; on iOS from Apple's on-device MetricKit) and are sent only if you choose to share them.
- **We do not sell or share data.** Contact: info@gelecekbilimde.net
