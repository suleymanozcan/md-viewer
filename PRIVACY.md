# MD Viewer Privacy Policy · Gizlilik Politikası

[English](#english) · [Türkçe](#türkçe)

---

## English

**Effective date:** December 7, 2026

**Developer:** Minata Entertainment, LLC, a studio based in Antalya, Türkiye, registered as a limited liability company in Delaware, United States.
**Contact:** [hello@minata.dev](mailto:hello@minata.dev)

This policy applies to MD Viewer 1.0.0 and later, the macOS and Windows Markdown viewer. On the Mac it covers the app whether you download it from this repository or get it from the Mac App Store, and the Quick Look extension that comes with it. On Windows it covers the installer, the portable build and the File Explorer preview that come with it; see [MD Viewer for Windows](#md-viewer-for-windows).

### In short

- MD Viewer **does not collect any data**. Nothing is sent to us.
- There are **no accounts, no analytics, no tracking, no advertising and no crash reporting** in the app.
- On the Mac, MD Viewer **sends nothing over the network**. Its own code contains no networking, no update check and no telemetry, and the libraries it needs are bundled inside the app. The only exception is the optional *Load images from the internet* setting (see below), which is off by default. The Windows version has the same rules for its own code; see [MD Viewer for Windows](#md-viewer-for-windows).
- On the Mac, MD Viewer runs in the **macOS App Sandbox**: it can read only the files and folders you open or allow, and the folder permissions you grant stay on your Mac. Windows has no such sandbox; see [MD Viewer for Windows](#md-viewer-for-windows).
- Your documents are read on your Mac or PC and stay there.

### What the app does on your Mac

**Reading.** MD Viewer reads the Markdown files and folders you open. Opening a document gives MD Viewer access to that file only; to show images next to it, resolve `[[links]]` or save comments beside it, MD Viewer asks you, with a band in the window and the standard macOS folder panel, to allow the folder. A folder or Obsidian vault index, if you allow one, is kept in memory only and is never written to disk. The history behind the *Changes* view exists only while a document is open and is discarded when you quit.

**Writing.** The app changes files only when you ask it to:

- clicking a task checkbox (`- [ ]`) updates that checkbox in the `.md` file (you can undo it with ⌘Z);
- adding a review comment creates or updates a side file named `<document>.md.review.md` next to the document once you have allowed the document's folder; until then the comments are kept in the app's own storage on your Mac and move next to the document when you allow the folder. The document itself is not touched;
- *Export as PDF* saves a PDF at the location you choose.

**Folder permissions and the App Sandbox.** MD Viewer runs in the macOS App Sandbox, so it can read and write only the files and folders you open or allow. A folder you allow is remembered as a *security-scoped bookmark*, which is stored locally in the app's preferences on your Mac. It never leaves your device and is not shared with anyone. You can review and remove every allowed folder under Settings ▸ Folder Access; removing access deletes nothing on your Mac.

**Preferences.** Settings such as theme, view mode, zoom, language, Markdown dialect, and the lists of recent and favorite folders and documents are stored locally on your Mac, in the app's preferences and in the recent-items lists that macOS keeps. They are never transmitted. You can reset them by deleting the app's preferences.

**Quick Look.** The Quick Look extension runs in the macOS sandbox with read-only access to the file being previewed and has no network access.

### The sandbox and network access

The permissions of a sandboxed app include one for *outgoing network connections* (`com.apple.security.network.client`), and MD Viewer holds it. The reason is technical: the system web engine (WebKit) that draws your documents does not start inside the sandbox without it. MD Viewer's own code has no networking, and the content security policy of the pages that draw your documents blocks every request they could make to a remote address, except images from the internet when you turn that setting on. The Quick Look extension has no network access at all.

### Remote images

Remote images are **off by default**. If you turn on *Load images from the internet* in Settings, a document that references an image by web address makes your Mac request that image from the server that hosts it. That server can then see your IP address and the time of the request, as with any web page. Turn the setting off again at any time.

Clicking a web link in a document opens it in your default browser (MD Viewer asks you to confirm links that look risky). From then on the browser, not MD Viewer, is connecting to that site.

### MD Viewer for Windows

This part applies to MD Viewer for Windows (Windows 10 and 11, x64 and ARM64), the installer, the portable build and the File Explorer preview that come with them. The parts above that talk about the Mac, the App Sandbox and Quick Look describe the Mac version.

#### In short, on Windows

- MD Viewer **does not collect any data**. Nothing is sent to us.
- There are **no accounts, no analytics, no tracking, no advertising and no crash reporting** in the app.
- MD Viewer's own code **makes no network requests and has no update check**; the libraries it needs are bundled in the app, and the windows that draw your documents block every web request. The only exception is the optional *Load images from the internet* setting, which is off by default (when it is on, the image servers see your IP address like any website would).
- The Windows version is built on Electron, which includes the Chromium web engine.
- Your documents are read on your PC and stay on your PC.

#### Windows has no App Sandbox: what that means

On Windows MD Viewer is **not** confined by the operating system. It reads the Markdown files and folders you open, and the files a document links to (for example the pictures next to it, or `[[links]]` to notes in the same folder or vault). It does not browse your disk on its own, and it never opens a linked program: a link to a file that is not a document is only shown in File Explorer. This limit is how the app behaves; unlike on the Mac, it is **not enforced by Windows**.

#### What the app writes on Windows

The app changes your files only when you ask it to: clicking a task checkbox updates that checkbox in the `.md` file; adding a review comment creates or updates a side file `<document>.md.review.md` next to the document (if that folder is not writable, the comments are kept in the app's data folder instead and moved next to the document later); *Export as PDF* saves a PDF where you choose.

#### What is stored on your PC

| Where | What |
|---|---|
| `%APPDATA%\MD Viewer\` | settings, window layout together with the files and folders that were open (so they come back at the next start), lists of recent files and folders, the "don't ask again" flag, `logs\main.log` (event codes only, no document text, no file paths), `Reviews\` (backups of review comments that could not be written next to their document) |
| `%LOCALAPPDATA%\MD Viewer\SessionData\` | the web engine's cache and session data |
| `%USERPROFILE%\AppData\LocalLow\MD Viewer\Preview\` | temporary copies of the file being previewed (deleted automatically) and the preview engine's profile; only when you use the File Explorer preview |
| Windows' own lists | when you open a file, Windows adds it to *Recent* and to the taskbar Jump List. These lists belong to Windows and are not removed when you uninstall MD Viewer |

Nothing in this table leaves your PC. To reset MD Viewer, delete the two `MD Viewer` folders above; the uninstaller offers to do it (it keeps them by default). The note index that MD Viewer builds for a folder or vault (quick switcher, links, search) lives in memory only and is never written to disk. The portable build writes no registry entries and no Jump List, and keeps its data in `%APPDATA%\MD Viewer\`.

#### File Explorer preview

The preview runs in a separate process with the Microsoft Edge WebView2 runtime. It can only read the single file Explorer hands to it, shows no pictures from disk or from the internet, and loads only its own bundled files: the preview refuses requests to anything else.

#### Windows security features

When you download or start the installer, Windows SmartScreen and Smart App Control may check the file against Microsoft's reputation service. That is Windows' behavior, not the app's.

### Data sharing

MD Viewer does not share, sell or rent any data, because it does not collect any. No third-party service is built into the app, and no third-party code is loaded from the internet.

macOS itself may offer to send crash reports to Apple if you have enabled that in System Settings. That is a macOS feature that MD Viewer neither controls nor receives.

### Children

MD Viewer collects no data from anyone, including children.

### Changes to this policy

If this policy changes, the new text is published in this repository with a new effective date at the top. The history of changes is visible in the repository.

### Contact

Questions about privacy: [hello@minata.dev](mailto:hello@minata.dev) · Minata Entertainment, LLC, Antalya, Türkiye.

---

## Türkçe

**Yürürlük tarihi:** 7 Aralık 2026

**Geliştirici:** Minata Entertainment, LLC. Antalya, Türkiye'de çalışan, ABD'nin Delaware eyaletinde limited şirket (LLC) olarak kayıtlı bir stüdyo.
**İletişim:** [hello@minata.dev](mailto:hello@minata.dev)

Bu politika, macOS ve Windows için Markdown görüntüleyici MD Viewer'ın 1.0.0 ve sonraki sürümlerine uygulanır. Mac'te uygulamayı (bu depodan indirseniz de Mac App Store'dan edinseniz de) ve onunla gelen Quick Look uzantısını kapsar. Windows'ta kurucuyu, taşınabilir sürümü ve birlikte gelen Dosya Gezgini önizlemesini kapsar; bkz. [Windows için MD Viewer](#windows-için-md-viewer).

### Kısaca

- MD Viewer **hiçbir veri toplamaz**. Bize hiçbir şey gönderilmez.
- Uygulamada **hesap, analitik, izleme, reklam ve çökme raporlama yoktur**.
- Mac'te MD Viewer **ağ üzerinden hiçbir şey göndermez**. Kendi kodunda ağ iletişimi, güncelleme denetimi ve telemetri yoktur; ihtiyaç duyduğu kütüphaneler uygulamanın içindedir. Tek istisna, varsayılan olarak kapalı olan isteğe bağlı *İnternetteki görselleri yükle* ayarıdır (aşağıya bakın). Windows sürümünde kendi kodu için aynı kurallar geçerlidir; bkz. [Windows için MD Viewer](#windows-için-md-viewer).
- Mac'te MD Viewer **macOS App Sandbox (korumalı alan)** içinde çalışır: yalnızca açtığınız ya da izin verdiğiniz dosya ve klasörleri okuyabilir; verdiğiniz klasör izinleri Mac'inizde kalır. Windows'ta böyle bir korumalı alan yoktur; bkz. [Windows için MD Viewer](#windows-için-md-viewer).
- Belgeleriniz Mac'inizde ya da PC'nizde okunur ve orada kalır.

### Uygulama Mac'inizde ne yapar

**Okuma.** MD Viewer, açtığınız Markdown dosyalarını ve klasörlerini okur. Bir belgeyi açmak MD Viewer'a yalnızca o dosyaya erişim verir; yanındaki görselleri göstermek, `[[bağlantıları]]` çözmek ya da yorumları yanına kaydetmek için MD Viewer, penceredeki bir şerit ve standart macOS klasör paneliyle klasöre izin vermenizi ister. Bir klasör ya da Obsidian kasası dizinine izin verirseniz, bu dizin yalnızca bellekte tutulur ve diske yazılmaz. *Değişiklikler* görünümünün geçmişi belge açık olduğu sürece vardır ve uygulamadan çıkınca silinir.

**Yazma.** Uygulama dosyalara yalnızca siz istediğinizde yazar:

- bir görev kutusuna (`- [ ]`) tıklamak, `.md` dosyasındaki o kutuyu günceller (⌘Z ile geri alabilirsiniz);
- inceleme yorumu eklemek, belgenin klasörüne izin verdikten sonra belgenin yanında `<belge>.md.review.md` adlı bir yan dosya oluşturur ya da günceller; o zamana kadar yorumlar Mac'inizde uygulamanın kendi depolama alanında tutulur ve klasöre izin verdiğinizde belgenin yanına taşınır. Belgenin kendisine dokunulmaz;
- *PDF Olarak Dışa Aktar*, seçtiğiniz konuma bir PDF kaydeder.

**Klasör izinleri ve App Sandbox.** MD Viewer macOS App Sandbox içinde çalıştığından yalnızca açtığınız ya da izin verdiğiniz dosya ve klasörleri okuyabilir ve onlara yazabilir. İzin verdiğiniz klasör, Mac'inizde uygulamanın tercihlerinde yerel olarak saklanan bir *güvenlik kapsamlı yer imi* olarak hatırlanır. Cihazınızdan hiç çıkmaz ve kimseyle paylaşılmaz. İzin verilen her klasörü Ayarlar ▸ Klasör Erişimi altında görüp kaldırabilirsiniz; erişimi kaldırmak Mac'inizde hiçbir şeyi silmez.

**Tercihler.** Tema, görünüm modu, yakınlaştırma, dil, Markdown lehçesi ve son/favori klasör ve belge listeleri gibi ayarlar Mac'inizde, uygulamanın tercihlerinde ve macOS'un tuttuğu son kullanılanlar listelerinde yerel olarak saklanır. Hiçbir yere iletilmez. Uygulamanın tercihlerini silerek sıfırlayabilirsiniz.

**Quick Look.** Quick Look uzantısı macOS sandbox içinde çalışır; yalnızca önizlenen dosyaya salt okunur erişimi vardır ve ağ erişimi yoktur.

### Sandbox ve ağ erişimi

Korumalı alandaki bir uygulamanın izinleri arasında *giden ağ bağlantıları* için bir izin de vardır (`com.apple.security.network.client`) ve MD Viewer bu izne sahiptir. Gerekçe teknik: belgelerinizi çizen sistem web motoru (WebKit) bu izin olmadan korumalı alanda başlamaz. MD Viewer'ın kendi kodunda ağ iletişimi yoktur ve belgelerinizi çizen sayfaların içerik güvenlik politikası, ayarını açtığınızda internetteki görseller dışında, uzak bir adrese yapabilecekleri her isteği engeller. Quick Look uzantısının hiçbir ağ erişimi yoktur.

### Uzak görseller

Uzak görseller **varsayılan olarak kapalıdır**. Ayarlar'da *İnternetteki görselleri yükle*'yi açarsanız, bir görseli web adresiyle belirten belge, Mac'inizin o görseli barındıran sunucudan istemesine yol açar. Her web sayfasında olduğu gibi, o sunucu IP adresinizi ve isteğin zamanını görebilir. Ayarı istediğiniz an yeniden kapatabilirsiniz.

Belgedeki bir web bağlantısına tıklamak, onu varsayılan tarayıcınızda açar (riskli görünen bağlantılar için MD Viewer önce onay ister). O andan sonra o siteye bağlanan MD Viewer değil, tarayıcınızdır.

### Windows için MD Viewer

Bu bölüm MD Viewer'ın Windows sürümü (Windows 10 ve 11, x64 ve ARM64), kurucusu, taşınabilir sürümü ve birlikte gelen Dosya Gezgini önizlemesi için geçerlidir. Yukarıda Mac'ten, App Sandbox'tan ve Quick Look'tan söz eden bölümler Mac sürümünü anlatır.

#### Windows'ta kısaca

- MD Viewer **hiçbir veri toplamaz**. Bize hiçbir şey gönderilmez.
- Uygulamada **hesap, analitik, izleme, reklam ve çökme raporlama yoktur**.
- MD Viewer'ın kendi kodu **ağ isteği yapmaz ve güncelleme denetlemez**; ihtiyaç duyduğu kütüphaneler uygulamanın içindedir ve belgelerinizi çizen pencereler her web isteğini engeller. Tek istisna isteğe bağlı *İnternetten görselleri yükle* ayarıdır; varsayılan kapalıdır (açıkken görsel sunucuları, her web sitesi gibi, IP adresinizi görür).
- Windows sürümü, Chromium web motorunu içeren Electron üzerine kuruludur.
- Belgeleriniz PC'nizde okunur ve PC'nizde kalır.

#### Windows'ta App Sandbox yoktur: bunun anlamı

Windows'ta MD Viewer işletim sistemi tarafından **kısıtlanmaz**. Açtığınız Markdown dosyalarını ve klasörlerini, bir de belgenin bağlandığı dosyaları (örneğin yanındaki resimler, aynı klasördeki ya da kasadaki notlara `[[bağlantılar]]`) okur. Diskinizi kendiliğinden taramaz ve bağlantıyla bir programı asla açmaz: belge olmayan bir dosyaya bağlantı yalnız Dosya Gezgini'nde gösterilir. Bu sınır uygulamanın davranışıdır; Mac'in aksine **Windows tarafından zorlanmaz**.

#### Windows'ta uygulama neyi yazar

Uygulama dosyalarınızı yalnız siz isteyince değiştirir: bir görev kutusuna tıklamak `.md` dosyasındaki o kutuyu günceller; inceleme yorumu eklemek belgenin yanında `<belge>.md.review.md` yan dosyasını oluşturur ya da günceller (klasör yazılabilir değilse yorumlar uygulamanın veri klasöründe tutulur, sonra belgenin yanına taşınır); *PDF Olarak Dışa Aktar* seçtiğiniz yere PDF kaydeder.

#### PC'nizde neler saklanır

| Nerede | Ne |
|---|---|
| `%APPDATA%\MD Viewer\` | ayarlar, pencere düzeni ve açık olan dosya ile klasörler (bir sonraki açılışta geri gelsin diye), son dosya ve klasör listeleri, "bir daha sorma" bayrağı, `logs\main.log` (yalnız olay kodları; belge metni ve dosya yolu yok), `Reviews\` (belgenin yanına yazılamayan inceleme yorumlarının yedekleri) |
| `%LOCALAPPDATA%\MD Viewer\SessionData\` | web motorunun önbelleği ve oturum verisi |
| `%USERPROFILE%\AppData\LocalLow\MD Viewer\Preview\` | önizlenen dosyanın geçici kopyası (kendiliğinden silinir) ve önizleme motorunun profili; yalnız Dosya Gezgini önizlemesini kullandığınızda |
| Windows'un kendi listeleri | bir dosyayı açtığınızda Windows onu *Son kullanılanlar*'a ve görev çubuğu atlama listesine ekler. Bu listeler Windows'a aittir; MD Viewer'ı kaldırınca silinmez |

Bu tablodaki hiçbir şey PC'nizden çıkmaz. MD Viewer'ı sıfırlamak için yukarıdaki iki `MD Viewer` klasörünü silin; kaldırıcı bunu yapmayı önerir (varsayılan olarak korur). MD Viewer'ın bir klasör ya da kasa için oluşturduğu not dizini (hızlı geçiş, bağlantılar, arama) yalnız bellekte durur ve diske hiç yazılmaz. Taşınabilir sürüm kayıt defterine ve atlama listesine hiçbir şey yazmaz, verisini `%APPDATA%\MD Viewer\` içinde tutar.

#### Dosya Gezgini önizlemesi

Önizleme, Microsoft Edge WebView2 çalışma zamanıyla ayrı bir süreçte çalışır. Yalnız Gezgin'in verdiği tek dosyayı okuyabilir, diskten ya da internetten görsel göstermez ve yalnız kendi paketlenmiş dosyalarını yükler: başka her şeye yapılan isteği önizlemenin kendisi reddeder.

#### Windows güvenlik özellikleri

Kurucuyu indirirken ya da başlatırken Windows SmartScreen ve Akıllı Uygulama Denetimi dosyayı Microsoft'un itibar hizmetine karşı denetleyebilir. Bu Windows'un davranışıdır, uygulamanın değil.

### Veri paylaşımı

MD Viewer hiçbir veri toplamadığı için hiçbir veriyi paylaşmaz, satmaz ya da kiralamaz. Uygulamada yerleşik bir üçüncü taraf hizmeti yoktur ve internetten üçüncü taraf kodu yüklenmez.

macOS'un kendisi, Sistem Ayarları'nda etkinleştirdiyseniz çökme raporlarını Apple'a göndermeyi önerebilir. Bu, MD Viewer'ın denetlemediği ve almadığı bir macOS özelliğidir.

### Çocuklar

MD Viewer çocuklar dahil kimseden veri toplamaz.

### Politikadaki değişiklikler

Bu politika değişirse yeni metin, en üstte yeni bir yürürlük tarihiyle bu depoda yayımlanır. Değişikliklerin geçmişi depoda görülebilir.

### İletişim

Gizlilikle ilgili sorular: [hello@minata.dev](mailto:hello@minata.dev) · Minata Entertainment, LLC, Antalya, Türkiye.
