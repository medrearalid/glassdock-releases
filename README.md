<div align="center">

# glassdock artık Glassmode

**glassdock'un yeni adı Glassmode. Yeni evi [glassmode.app](https://glassmode.app/tr/).**

<a href="https://glassmode.app/tr/download"><img src="https://img.shields.io/badge/GLASSMODE'U%20%C4%B0ND%C4%B0R-glassmode.app-0A84FF?style=for-the-badge&logo=windows11&logoColor=white" alt="Glassmode'u indir" height="36"></a>

<sub>[Ne oldu?](#ne-oldu) · [Kendiliğinden geçiş](#kendiliğinden-geçiş) · [Ücretsiz lisans](#glassdock-kullanıcılarına-ücretsiz-lisans) · [SSS](#sss) · [English](#english)</sub>

</div>

<br>

## Ne oldu?

glassdock'u aylardır bu depodan ücretsiz yayınlıyorduk. Kullandığın, hata bildirdiğin ve fikir verdiğin için teşekkürler. Bu kadar ilerlemesini sağlayan sizdiniz.

Dock büyüdükçe arkasındaki iş de büyüdü. Onu düzgün sürdürebilmek için bir ad, bir ev ve bir gelir modeli gerekiyordu. 9 Aralık 2026'da glassdock, **Glassmode** adıyla 1.0 sürümüne geçti:

- Yeni sürümler artık [glassmode.app](https://glassmode.app/tr/) adresinden yayınlanıyor. Bu depoya yeni sürüm gelmeyecek.
- Glassmode ücretli. Tek seferlik satın alınıyor, abonelik yok. Bir anahtar aynı anda bir bilgisayarda çalışır.
- Bugüne kadar glassdock kullananlar için ücretsiz lisans hakkı var. Ayrıntısı [aşağıda](#glassdock-kullanıcılarına-ücretsiz-lisans).

1.0 ile neler geldiğini [sürüm notlarında](https://glassmode.app/tr/changelog) bulabilirsin. Kısaca: İngilizce arayüz, masaüstünde kelime kelime akan şarkı sözleri, yenilenen ayarlar, iki yeni canlı duvar kâğıdı ve imzalı güncellemeler.

## Kendiliğinden geçiş

Bu depodaki **v1.0.0** sürümü bir köprü. glassdock 0.9 güncellemeleri burada aradığı için Glassmode 1.0.0'ı buraya bir kez koyduk.

**Otomatik güncelleme açıksa bir şey yapmana gerek yok.** glassdock açıldıktan bir dakika sonra, sonra da günde bir kez güncelleme arar. Glassmode'u bulunca indirir, SHA-256 ile doğrular ve sessizce kurar. Sonra şunlar olur:

1. Eski glassdock kapanır, yerine Glassmode açılır.
2. Ayarların, dock düzenin, duvar kâğıtların ve müzik girişlerin `%APPDATA%\glassdock` klasöründen `%APPDATA%\Glassmode` klasörüne kopyalanır.
3. Başlangıçta açılma ayarın olduğu gibi Glassmode'a geçer.
4. Eski program klasörü silinir. Başlat menüsünde artık Glassmode görünür.
5. Glassmode ilk açıldığında lisans penceresi gelir. Bundan sonraki güncellemeleri glassmode.app'ten imzalı olarak kendisi kurar.

**Otomatik güncellemeyi kapattıysan** dock'a sağ tıkla ve **Güncellemeleri denetle**'yi seç. Ya da ayarlardan otomatik güncellemeyi aç. Geçiş aynı şekilde olur.

İstersen Glassmode'u doğrudan [glassmode.app/tr/download](https://glassmode.app/tr/download) adresinden de kurabilirsin. Kurulum glassdock'u bulup aynı geçişi yapar.

## glassdock kullanıcılarına ücretsiz lisans

glassdock'u 1.0'dan önce kurduysan Glassmode ilk açılışta seni "Glassmode'a hoş geldin" penceresiyle karşılar. Lisansın bizden:

1. **Ücretsiz lisansımı al** düğmesine bas. Tarayıcın açılır.
2. Yalnızca e-posta adresini yaz.
3. Anahtarın uygulamaya kendiliğinden gelir ve Glassmode etkinleşir.

Bilmen gerekenler:

- **Glassmode'u ilk açtığın andan itibaren 14 günün var.** Talepler en geç 9 Ocak 2027'de kapanıyor, hangisi önce gelirse.
- **Ücretsiz lisans ilk 50 talep için.** Erken davranmanda fayda var.
- Hak, glassdock'un bu bilgisayarda 1.0'dan önce kurulmuş olmasına bağlı. Glassmode bunu kendisi anlar, senin bir şey göstermen gerekmez.

Pencereyi kapattıysan dert etme. Dock kaç gün kaldığını hatırlatır, hatırlatmaya tıklayınca pencere geri gelir.

## Bu depoda ne kaldı?

- **v1.0.0**: 0.9 kullanıcılarını Glassmode'a taşıyan köprü sürümü.
- **wallpapers**: Glassmode'un hazır canlı duvar kâğıtları buradan iner, o yüzden yerinde kalıyor.
- **wallpapers/** klasörü: glassdock için hazırladığımız üç sabit duvar kâğıdı. Hâlâ indirebilirsin.

Eski 0.9 ve öncesi sürümleri kaldırdık. Artık güncelleme almayacaklardı ve yeni kurulumların doğrudan Glassmode'a gitmesini istedik.

## SSS

<details>
<summary><b>Glassmode'a geçmek istemiyorum. Ne olur?</b></summary>
<br>
glassdock 0.9'u otomatik güncellemesi kapalı olarak kullanmaya devam edebilirsin. Ama artık güncelleme ya da düzeltme almayacak.
</details>

<details>
<summary><b>Geçişten sonra glassdock klasörünü silebilir miyim?</b></summary>
<br>
Evet. Glassmode her şeyi kendi klasörüne kopyalar. Bir süre sorunsuz kullandıktan sonra <code>%APPDATA%\glassdock</code> klasörünü silebilirsin.
</details>

<details>
<summary><b>Glassmode internete neden bağlanıyor?</b></summary>
<br>
Lisansını ara sıra doğrulamak ve güncellemeleri indirmek için. İnternetsiz 30 gün çalışır. Hesap istemez, telemetri göndermez. Arama ve Başlat paneli tamamen bilgisayarında çalışır.
</details>

<details>
<summary><b>Yeni bilgisayara geçince lisansım ne olur?</b></summary>
<br>
Lisansını yeni bilgisayarına kendin taşırsın, yılda iki kez. Eski bilgisayara erişmen gerekmez.
</details>

<details>
<summary><b>Hata bildirmek ya da fikir vermek istiyorum</b></summary>
<br>
<a href="https://glassmode.app/tr/feedback">glassmode.app/tr/feedback</a> sayfasını kullan. Bu depoya açılan issue'lar artık takip edilmiyor.
</details>

<br>

---

<br>

## English

### glassdock is now Glassmode

glassdock has a new name, **Glassmode**, and a new home at [glassmode.app](https://glassmode.app). Thank you for using it, reporting bugs and sharing ideas. You got it this far.

On 9 December 2026 glassdock became Glassmode 1.0:

- New versions are published on [glassmode.app](https://glassmode.app). Nothing new will be released here.
- Glassmode is paid. It's a one-time purchase with no subscription. A key runs on one computer at a time.
- If you've been using glassdock, you can get a free license. See below.

What's new in 1.0 is in the [changelog](https://glassmode.app/changelog): an English interface, word-by-word lyrics on your desktop, redesigned settings, two new live wallpapers and signed updates.

### Moving over happens on its own

The **v1.0.0** release here is a bridge. glassdock 0.9 looks for updates in this repo, so Glassmode 1.0.0 sits here once.

**If auto-update is on, you don't need to do anything.** glassdock checks a minute after it starts, then once a day. It finds Glassmode, checks its SHA-256 and installs it quietly. Then:

1. glassdock closes and Glassmode opens in its place.
2. Your settings, dock layout, wallpapers and music sign-ins are copied from `%APPDATA%\glassdock` to `%APPDATA%\Glassmode`.
3. Your start-with-Windows choice carries over.
4. The old program folder is removed and the Start menu shows Glassmode.
5. On first launch, Glassmode shows its license window. From then on it installs signed updates from glassmode.app by itself.

**If you turned auto-update off**, right-click the dock and choose **Güncellemeleri denetle** (glassdock 0.9 is Turkish only, this is its Check for updates). Or turn auto-update back on in settings. The same move happens.

You can also install Glassmode straight from [glassmode.app/download](https://glassmode.app/download). The installer finds glassdock and moves you over the same way.

### A free license for glassdock users

If you installed glassdock before 1.0, Glassmode greets you with a welcome window on first launch. Your license is on us:

1. Press **Get my free license**. Your browser opens.
2. Enter just your email address.
3. Your key arrives in the app on its own and Glassmode activates.

Good to know:

- **You have 14 days from the first time Glassmode opens.** Claims close on 9 January 2027 at the latest, whichever comes first.
- **The free license is for the first 50 claims.** Don't wait too long.
- Eligibility comes from glassdock having been installed on this computer before 1.0. Glassmode checks this itself, so there's nothing to prove.

Closed the window? No problem. The dock reminds you how many days are left, and clicking the reminder brings the window back.

### What's left in this repo

- **v1.0.0**: the bridge that moves 0.9 users to Glassmode.
- **wallpapers**: Glassmode downloads its sample live wallpapers from this release, so it stays.
- The **wallpapers/** folder: three still wallpapers made for glassdock, still free to download.

Releases 0.9 and older were removed. They would never get another update, and new installs should go straight to Glassmode.

### Questions

- **I don't want to switch.** Keep using glassdock 0.9 with auto-update off. It won't get updates or fixes anymore.
- **Can I delete the glassdock folder afterwards?** Yes. Glassmode copies everything to its own folder. Once things look right, delete `%APPDATA%\glassdock`.
- **Why does Glassmode go online?** To check your license now and then and to download updates. It works offline for 30 days. No account, no telemetry. Search and the Start panel run entirely on your computer.
- **What happens when I get a new computer?** Move your license yourself, twice a year, without needing the old computer.
- **Bugs and ideas:** use [glassmode.app/feedback](https://glassmode.app/feedback). Issues in this repo are no longer watched.

<br>

<sub>© 2026 Guney. The files in this repo are covered by [LICENSE](LICENSE). Glassmode itself has its own license terms at [glassmode.app](https://glassmode.app).</sub>
