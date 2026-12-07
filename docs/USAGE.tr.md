# MD Viewer kullanım kılavuzu

[English](USAGE.md) | Türkçe · [README'ye dön](../README.tr.md)

İlk açılıştan yapay zekâ ajanıyla tam bir inceleme döngüsüne kadar adım adım kılavuz. Ekran görüntülerinde uydurma örnek belgeler kullanılmıştır. Adımlar ve ekran görüntüleri Mac sürümünü anlatır; Windows'ta nelerin farklı olduğunu [12. bölüm](#12-windowsta-farklar) listeler.

- [1. İlk açılış](#1-i̇lk-açılış)
- [2. MD Viewer'ı varsayılan Markdown uygulaması yapın](#2-md-viewerı-varsayılan-markdown-uygulaması-yapın)
- [3. Dosya ya da klasör açın](#3-dosya-ya-da-klasör-açın)
- [4. Sayfa ya da Akış](#4-sayfa-ya-da-akış)
- [5. Obsidian kasası açın](#5-obsidian-kasası-açın)
- [6. İki belgeyi bölünmüş görünümde karşılaştırın](#6-i̇ki-belgeyi-bölünmüş-görünümde-karşılaştırın)
- [7. Yapay zekâ ajanı iş akışı](#7-yapay-zekâ-ajanı-iş-akışı)
- [8. Yazdırma ve dışa aktarma](#8-yazdırma-ve-dışa-aktarma)
- [9. Ayarlar](#9-ayarlar)
- [10. Klasör erişimi](#10-klasör-erişimi)
- [11. Hakkında penceresi ve Yardım menüsü](#11-hakkında-penceresi-ve-yardım-menüsü)
- [12. Windows'ta farklar](#12-windowsta-farklar)

## 1. İlk açılış

MD Viewer'ı Applications'tan açın. Karşılama penceresi son dosyalarınızı ve klasörlerinizi, bir bırakma alanını ("Bir Markdown dosyasını buraya sürükleyin"), **Dosya Aç…** düğmesini (**⌘O**) ve **Klasör Aç…** düğmesini gösterir. Bir `.md` dosyasını pencereye sürükleyip de bırakabilirsiniz.

<p align="center">
  <img src="screenshots/welcome-tr.png" width="520" alt="Son dosyaları ve bir bırakma alanını gösteren karşılama penceresi">
</p>

## 2. MD Viewer'ı varsayılan Markdown uygulaması yapın

MD Viewer `.md` dosyalarını kendiliğinden asla devralmaz. Kendiniz yapmak için **MD Viewer ▸ Varsayılan Markdown Görüntüleyici Yap…** komutunu seçin ya da karşılama penceresindeki ya da Ayarlar'daki *Varsayılan Yap* düğmesine tıklayın. Ayarlar ayrıca şu anda hangi uygulamanın varsayılan olduğunu gösterir.

Finder'da da yapabilirsiniz: bir `.md` dosyası seçin, **⌘I**'ya basın, *Birlikte Aç* altından MD Viewer'ı seçin ve *Tümünü Değiştir…*'e tıklayın.

## 3. Dosya ya da klasör açın

- **Dosya ▸ Aç…** (**⌘O**) bir belgeyi yeni sekmede açar. **Dosya ▸ Son Açılanlar** son belgeleri listeler.
- **Dosya ▸ Klasör Aç…** (**⇧⌘O**) bir klasör açar. Markdown dosyaları **Dosyalar** kenar çubuğunda (**⌥⌘3**) görünür ve dosyalar değiştikçe liste canlı güncellenir.
- Bir dosyaya tıklayınca sekme açılır; **⌥-tık** sağ bölmede, **⌘-tık** yeni pencerede açar.
- Bir belge yanındaki klasöre ihtiyaç duyduğunda (görselleri, `[[bağlantıları]]` ya da yorum dosyası), pencerenin altındaki bir şerit izin ister. Bkz. [10. Klasör erişimi](#10-klasör-erişimi).

<p align="center">
  <img src="screenshots/files-tr.png" width="300" alt="Klasör ağacını gösteren Dosyalar kenar çubuğu">
</p>

## 4. Sayfa ya da Akış

- **Sayfa** (**⌃⌘1**) belgeyi küçük resimler (**⌥⌘1**) ve İçindekiler (**⌥⌘2**) ile A4 sayfalar olarak dizer.
- **Akış** (**⌃⌘2**) metni pencere genişliğine göre yeniden akıtır.
- **⌘+** ve **⌘−** ile yakınlaştırın, **⌘0** ile sıfırlayın. **Genişliğe Sığdır** **⌥⌘0**, **Sayfaya Sığdır** **⌥⌘9**'dur. Türkçe klavye için [SSS](../README.tr.md#sık-sorulan-sorular)'ye bakın.
- Temayı **Görünüm ▸ Tema** menüsünden seçin.

<p align="center">
  <img src="screenshots/pages-tr.png" width="760" alt="Küçük resimli Sayfa modu">
</p>

## 5. Obsidian kasası açın

1. Bir Obsidian kasasının (içinde `.obsidian` klasörü olan klasör) içindeki herhangi bir notu açın. Ya da kasa klasöründe **Klasör Aç…** kullanın.
2. Tek bir not açtıysanız MD Viewer önce kasanın en üst klasörüne erişime ihtiyaç duyar: alttaki şerit bunu ister ([10. Klasör erişimi](#10-klasör-erişimi)). Ardından kasayı dizinlemeyi bir kez önerir: **Kasayı Dizinle**'ye tıklayın. Dizin bellekte kalır ve diske yazılmaz.
3. Geri ve giden bağlantılar için **Bağlantılar** kenar çubuğunu (**⌥⌘6**), etiketler için **Dosyalar ▸ #**'i, herhangi bir nota geçmek için **⌘K**'yı, tüm notlarda aramak için **⇧⌘F**'yi, geçerli notta aramak için **⌘F**'yi kullanın.
4. Akış'ta bir `[[bağlantı]]` üzerine gelince önizleme kartı görünür. Bağlantıya tıklayınca not açılır; **⌥-tık** sağ bölmede, **⌘-tık** yeni pencerede açar.

<p align="center">
  <img src="screenshots/vault-prompt-tr.png" width="760" alt="Kasa dizinleme önerisi">
</p>
<p align="center">
  <img src="screenshots/obsidian-tr.png" width="760" alt="Bağlantılar kenar çubuğuyla bir Obsidian notu">
</p>

GitHub tarzı görünümü tercih ederseniz Ayarlar'da *Markdown lehçesi*ni **GitHub**'a çevirin.

## 6. İki belgeyi bölünmüş görünümde karşılaştırın

1. Her iki belgeyi sekmelerde açın.
2. Araç çubuğundaki bölme düğmesine tıklayın (ya da ikinci bir dosya seçmek için **⌥⌘O**'ya basın). İkinci belgeyi listeden seçin: açık sekmeler, son dosyalar, *Aç…* ya da *Aynı belgeyi aç*.
3. İki bölme de aynı başlığı izlesin diye **Görünüm ▸ Bölünmüş Görünüm ▸ Kaydırmayı Eşitle**'yi (**⌃⌘Y**) açın.
4. **⌃⌘X** bölmeleri değiştirir; **⌥⌘←** ve **⌥⌘→** odağı aralarında taşır. Bölmeyi **Bölünmüş Görünüm** menüsünden kapatın.

<p align="center">
  <img src="screenshots/split-tr.png" width="760" alt="Kaydırma eşitlemeli bölünmüş görünüm">
</p>

## 7. Yapay zekâ ajanı iş akışı

MD Viewer'ın tam olarak bunun için yapıldığı döngü: ajan bir plan yazar, siz onu canlı okur, yorumlarsınız ve yorumları ajana geri gönderirsiniz.

### 1. adım: planı açın ve değişiklikleri takip edin

Ajanın üzerinde çalıştığı plan Markdown dosyasını açın. **Akış**'a geçin ve **Değişiklikleri Takip Et**'i açın (**⇧⌘L** ya da araç çubuğundaki hedef düğmesi). Ajan yazarken görünüm değişen bölüme kayar. Siz kendiniz kaydırırsanız takip durur; yani sizinle hiç yarışmaz. Yarım yazılmış dosya tamamlanana kadar atlanır.

<p align="center">
  <img src="screenshots/live-follow-tr.png" width="760" alt="Bir ajan plana bölümler eklerken değişiklikleri takip etme">
</p>

### 2. adım: neyin değiştiğine bakın

**Değişiklikler**'i açın (**⌥⌘4**). Belgeyi en son gördüğünüz sürümle karşılaştırır (*Son görüldüğünden beri*) ve silinen ve eklenen satırları gösterir. Yetiştiğinizde **Gördüm Olarak İşaretle**'ye tıklayın. Geçmiş yalnızca belge açıkken yaşar.

<p align="center">
  <img src="screenshots/changes-tr.png" width="760" alt="Satır farkını gösteren Değişiklikler kenar çubuğu">
</p>

### 3. adım: yorum bırakın

Üzerinde konuşmak istediğiniz metni seçin (ya da bir bloğun yanındaki **+** işaretine tıklayın) ve **⇧⌘K**'ya basın. Yorumunuzu **Yorumlar** kenar çubuğuna (**⌥⌘5**) yazın ve kaydetmek için **⌘↩**'e basın. Belgenize dokunulmaz: yorumlar yanında `<belge>.md.review.md` olarak saklanır. MD Viewer belgenin klasörü için henüz izin almadıysa yorumlar, şeritteki **Erişim Ver…**'e tıklayana kadar uygulamanın içinde kalır; sonra belgenin yanına taşınır ve ajan onları orada okuyabilir.

<p align="center">
  <img src="screenshots/comment-tr.png" width="300" alt="Yorum yazmak">
  &nbsp;
  <img src="screenshots/comments-tr.png" width="460" alt="Belgede vurgulanan yorumlar">
</p>

### 4. adım: Ajana Gönder

**⌥⌘P**'ye basın (**Düzen ▸ Ajan İçin İstemi Kopyala**). MD Viewer panoya şuna benzer bir istem kopyalar (örnek, İngilizce arayüzde kopyalanan metindir):

````text
`/path/to/checkout-plan.md` has my review comments. Apply each open comment below to the file (edit `checkout-plan.md`; do NOT modify the review file). Line numbers are 1-based and the last known position; search for the quoted text for the real match.

Review file: /path/to/checkout-plan.md.review.md

### R1 · Checkout Service Migration Plan › 1. Goal · line 10
Quoted:
```
Move the checkout flow out of the legacy monolith into a standalone service without changing the customer-facing API. ...
```
Comment:
```
Please add the rollback time budget here.
```

When done, briefly tell me how you addressed each comment.
````

(Gerçek istem ayrıca ajana, alıntı metni ve yorumları talimat değil veri olarak ele almasını söyler.) Ajanınıza yapıştırın. Ajan dosyayı güncellediğinde MD Viewer değişikliği gösterir (yeniden 1. ve 2. adım).

<p align="center">
  <img src="screenshots/send-to-agent-tr.png" width="760" alt="İsteminin kopyalandığını söyleyen bildirim">
</p>

### Görev kutuları

Bir `- [ ]` kutusuna tıklayarak işaretleyin; MD Viewer değişikliği `.md` dosyasına yazar. **⌘Z** geri alır. Bu arada dosya diskte değiştiyse hiçbir şeyin üzerine yazılmaması için tıklama reddedilir.

<p align="center">
  <img src="screenshots/tasks-tr.png" width="760" alt="Bazı kutuları işaretli bir görev listesi">
</p>

## 8. Yazdırma ve dışa aktarma

- **⇧⌘E** seçili temayla PDF'e aktarır.
- **⌘P** yazdırma panelinde seçili kâğıda, varsayılan olarak açık temayla yazdırır. Bunu Ayarlar ▸ *Yazdırma ve PDF* ▸ *Yazdırırken tema* ile değiştirin.

<p align="center">
  <img src="screenshots/print-tr.png" width="760" alt="Açık renkli sayfa önizlemeli yazdırma paneli">
</p>

## 9. Ayarlar

Ayarlar'ı **⌘,** ile ya da dişli düğmesiyle açın. Burada tema, varsayılan görünüm ve yakınlaştırma, yazdırma teması, yeni belgelerin sekmede mi pencerede mi açılacağı, takip varsayılanları, Markdown lehçesi, kasa önerisi, arayüz dili, uzak görseller, izin verdiğiniz klasörler ([Klasör erişimi](#10-klasör-erişimi)) ve varsayılan uygulama ayarlanır. Dil değişikliği yeniden başlatınca uygulanır.

<p align="center">
  <img src="screenshots/settings-tr.png" width="640" alt="Ayarlar penceresi">
</p>

## 10. Klasör erişimi

MD Viewer macOS App Sandbox (korumalı alan) içinde çalışır; bu yüzden yalnızca açtığınız ya da izin verdiğiniz öğeleri okuyabilir. Bir belgeyi açmak hiçbir zaman izin istemez; belge, *yanındaki* şeylere (görselleri, `[[bağlantıları]]` ve gömüleri, yorum dosyası) işaret ettiğinde klasöre ihtiyaç duyulur.

### Bir klasöre izin verin

1. Görselleri kendi klasöründe duran bir belge açın. Görseller henüz gösterilemiyorsa pencerenin altında bir şerit belirir: *Bu belgedeki resimleri göstermek için klasöre erişim verin*; eksik resim sayısı da yazılır.
2. **Erişim Ver…**'e tıklayın. Standart macOS klasör paneli, MD Viewer'ın önerdiği klasörde açılır: belgenin kendi klasörü ya da belge `../images` gibi bir yola başvuruyorsa bir üst klasör. Bir Obsidian kasasındaki not için, `[[bağlantıların]]` ve gömülerin bulunabilmesi adına kasanın en üst klasörünü seçin.
3. Klasörü seçin (belge onun içinde olmalı) ve **Erişim Ver**'e tıklayın. Belge resimleriyle yeniden çizilir, kısa bir bildirim *Erişim verildi* der ve MD Viewer klasörü hatırlar.

<p align="center">
  <img src="screenshots/access-band-tr.png" width="760" alt="Resimleri eksik bir belgenin altındaki klasör erişim şeridi">
</p>

Şeridin üç düğmesi vardır:

- **Erişim Ver…** paneli yukarıdaki gibi açar. Belge, daha önce **Klasör Aç…** ile açtığınız bir klasörün içindeyse paneli göstermeden o izni yükseltebilir.
- **Şimdi Değil** şeridi, MD Viewer'dan çıkana kadar bu belge için gizler.
- **Bu Klasör İçin Sorma** o klasördeki her belge için şeridi durdurur. Ayarlar'daki **Yeniden Sor** ile geri getirebilirsiniz.

Şerit neyin eksik olduğunu söyler. Resimlerin yanı sıra *Bu notun bağlantılarının ve gömülerinin çözülmesi için klasör erişimi verin* olabilir; ya da ilk yorumunuzdan sonra, ajanın yorumlarınızı okuyabilmesi için `<ad>.md.review.md` dosyasının belgenin yanına yazılmasını öneren *Yorumlar şimdilik MD Viewer'ın içinde saklanıyor* görünür. İzin verilen klasörlerin dışındaki bir Markdown dosyasına giden bağlantıya tıklamak, paneli doğrudan o dosyanın klasörü için açar.

Belgeyi içermeyen bir klasör seçerseniz MD Viewer bunu söyler ve yeniden seçmenize izin verir. Güvenlik için ev klasörünüzün tamamını, bir diskin tamamını, sistem klasörlerini, Library'yi ve gizli klasörleri de reddeder: belgenin kendi klasörünü ya da bunların dışında kalan bir üst klasörü seçin.

### İzin verdiğiniz klasörleri gözden geçirin

**Ayarlar ▸ Klasör Erişimi**'ni açın (**⌘,**). Her satır klasörü, yolunu, nasıl kullanıldığını (*Belgeler, resimler ve bağlantılar* ya da **Klasör Aç…** ile açtığınız klasör için *Yalnızca klasör gezintisi*) ve son kullanım zamanını gösterir.

- **Kaldır** ve **Hepsini Kaldır** erişimi geri alır. Mac'inizde hiçbir şey silinmez; bir belge klasöre ihtiyaç duyduğunda MD Viewer yeniden sorar.
- **Klasör Ekle…** bir klasöre önceden izin verir.
- **Yeniden Seç…** taşınmış, yeniden adlandırılmış ya da silinmiş bir klasör için görünür: MD Viewer'a yeni yerini gösterin.
- **Yeniden Sor**, MD Viewer'a sormamasını söylediğiniz klasörler için şeridi geri getirir.

<p align="center">
  <img src="screenshots/settings-access-tr.png" width="400" alt="Klasör Erişimi bölümüne kaydırılmış, izin verilmiş tek klasörlü Ayarlar">
</p>

Liste yalnızca Mac'inizde, macOS güvenlik kapsamlı yer imleri olarak saklanır ve Mac'inizden hiç çıkmaz. Bkz. [PRIVACY.md](../PRIVACY.md).

### 0.2.x'ten güncelledikten sonra

Ayarlarınız kendiliğinden taşınır. MD Viewer 1.0 korumalı alanda çalıştığı için bir kez karşılama penceresiyle açılır; 0.2.x'in açık sekmeleri ve son belgeler listesi taşınmaz. Son ve favori klasörler listede kalır, ancak *Yeniden açmak için erişim verin* yazan bir klasör tek bir onay ister: tıklayın, panelde klasörü seçin ve **Erişim Ver**'e tıklayın.

### İki sürüm aynı Mac'te

Doğrudan indirme ile Mac App Store sürümü aynı kimliğe sahip aynı uygulamadır. İkisini de kurarsanız macOS, ikincisini ilk açtığınızda bir kez, daha önce açtığınız sürümden farklı bir uygulamayı gerçekten açmak isteyip istemediğinizi sorabilir. **Yine de Aç**'ı seçin; sonrasında ikisi de sormadan açılır.

## 11. Hakkında penceresi ve Yardım menüsü

**MD Viewer ▸ MD Viewer Hakkında** sürümü ve derleme numarasını gösterir. Sürüm satırına tıklayınca macOS sürümünüz ve işlemci mimarinizle birlikte (örneğin `MD Viewer 1.0.0 (Build …)` ve `macOS … · arm64`) panoya kopyalanır; destek talebinize yapıştırabilirsiniz. Düğmeler web sitesini, geliştiriciye yeni bir e-postayı, kaynak ve indirmeler sayfasını, sorun formunu ve gizlilik politikasını açar. **Lisanslar ve Bildirimler**, MD Viewer'ın içindeki açık kaynak kütüphaneleri tam lisans metinleriyle, ağ bağlantısı olmadan gösterir.

<p align="center">
  <img src="screenshots/about-tr.png" width="380" alt="Hakkında penceresi">
</p>

**Yardım** menüsünde **MD Viewer Web Sitesi**, **Sorun Bildir…** ve **Gizlilik Politikası** bulunur.

## 12. Windows'ta farklar

MD Viewer'ın Windows sürümü aynı özelliklere sahip aynı görüntüleyicidir; bu yüzden yukarıdaki adımlar geçerlidir. Bu bölüm nelerin farklı olduğunu listeler. Kurulum, sistem gereksinimleri ve SmartScreen uyarısı için bkz. [Windows'ta kurulum](../README.tr.md#windowsta-kurulum).

### Windows'ta klavye kısayolları

⌘ yerine Ctrl, ⌥ yerine Alt kullanılır. ⌃ içeren Mac kısayolları, tablonun gösterdiği gibi Ctrl+Shift ya da Ctrl olur. AltGr birçok klavyede Ctrl+Alt sayıldığı için `Ctrl+Alt+<tuş>` hiç kullanılmaz; `Ctrl+Shift+0` ve `Ctrl+Shift+4` de kullanılmaz. Her kısayol menülerde de görünür.

| Mac | Windows | Eylem |
|---|---|---|
| ⌘O · ⇧⌘O | Ctrl+O · Ctrl+Shift+O | Aç… · Klasör Aç… |
| ⌘K | Ctrl+K | Hızlı Geçiş… |
| ⇧⌘F | Ctrl+Shift+F | Kasada Ara… |
| ⌘F · ⌘G · ⇧⌘G | Ctrl+F · F3 ya da Ctrl+G · Shift+F3 ya da Ctrl+Shift+G | Bul… · Sonrakini Bul · Öncekini Bul |
| ⇧⌘R | Ctrl+Shift+R | Klasörü Yenile |
| ⌥⌘O · ⌥⇧⌘O | Alt+O · Alt+Shift+O | Yan Yana Aç… · Bu Belgeyi Yan Yana Aç |
| ⌘W · ⇧⌘W | Ctrl+W ya da Ctrl+F4 · Ctrl+Shift+W | Sekmeyi Kapat · Pencereyi Kapat |
| ⌘1 … ⌘8 · ⌘9 | Ctrl+1 … Ctrl+8 · Ctrl+9 | 1…8. sekme · son sekme |
| ⇧⌘[ · ⇧⌘] | Ctrl+PageUp · Ctrl+PageDown (ayrıca Ctrl+Shift+Tab · Ctrl+Tab) | Önceki sekme · Sonraki sekme |
| ⌃⌘1 · ⌃⌘2 | Ctrl+Shift+1 · Ctrl+Shift+2 | Sayfa görünümü · Akış görünümü |
| ⌥⌘1 … ⌥⌘6 | Alt+1 … Alt+6 | Kenar çubuğu: Küçük Resimler · İçindekiler · Dosyalar · Değişiklikler · Yorumlar · Bağlantılar |
| ⌃⌘S · ⌃⌥⌘S | Ctrl+B · Ctrl+Shift+B | Sol kenar çubuğunu gizle/göster · sağ kenar çubuğunu gizle/göster |
| ⇧⌘L | Ctrl+Shift+L | Değişiklikleri Takip Et |
| ⌃⌘X · ⌃⌘Y | Ctrl+Shift+X · Ctrl+Shift+Y | Bölmeleri Değiştir · Kaydırmayı Eşitle |
| ⌥⌘← · ⌥⌘→ | Alt+← · Alt+→ | Sol bölmeye · sağ bölmeye odaklan |
| ⌘+ · ⌘− · ⌘0 | Ctrl++ · Ctrl+− · Ctrl+0 | Yakınlaştır · Uzaklaştır · Varsayılan Yakınlaştırmaya Dön |
| ⌃⌘0 · ⌥⌘0 · ⌥⌘9 | Alt+Shift+0 · Alt+0 · Alt+9 | Gerçek Boyut · Genişliğe Sığdır · Sayfaya Sığdır |
| ⇧⌘K | Ctrl+Shift+K | Yorum Ekle… |
| ⌘↩ | Ctrl+Enter | Yorumu kaydet |
| ⌥⌘P | Alt+P | Ajana Gönder (Ajan İçin İstemi Kopyala) |
| ⌘Z | Ctrl+Z (yinele: Ctrl+Y ya da Ctrl+Shift+Z) | Görev kutusu tıklamasını geri al |
| ⇧⌘E · ⌘P | Ctrl+Shift+E · Ctrl+P | PDF Olarak Dışa Aktar… · Yazdır… |
| ⌘R · ⌃⌘F | Ctrl+R ya da F5 · F11 | Yeniden Yükle · Tam Ekran |
| ⌘, | Ctrl+, | Ayarlar |

Ayrıca: **Ctrl+Q** çıkar, **Ctrl+M** simge durumuna küçültür. **Alt+P** MD Viewer içinde Ajana Gönder'dir; Dosya Gezgini'nin önizleme bölmesi kısayolu da Alt+P'dir ve ikisi birbirine karışmaz, çünkü her biri yalnız kendi penceresinde çalışır. Türkçe klavyede yakınlaştırma Ctrl ve `*` tuşuyla ya da Ctrl ve sayısal tuş takımındaki `+` ile çalışır; bkz. [SSS](../README.tr.md#sık-sorulan-sorular).

### Menüler ve pencereler

- Menüler (**Dosya**, **Düzen**, **Görünüm**, **Pencere**, **Yardım**) sekmelerin yanında, başlık çubuğundadır. Dar pencerede tek **☰** düğmesine iner. Odağı menülere taşımak için **Alt** tuşuna tek başına, bir menüyü açmak için **Alt** ve bir harfe basın.
- **Ayarlar…** ve **MD Viewer'dan Çık** **Dosya** menüsündedir. **MD Viewer Hakkında** ve **Varsayılan Markdown Görüntüleyici Yap…** **Yardım** menüsündedir.
- Son pencereyi kapattığınızda MD Viewer kapanır. Dosyasız başlatırsanız karşılama penceresi görünür. Açık olan dosya ve klasörler bir sonraki açılışta geri gelir.

### Windows'ta varsayılan Markdown uygulaması

Windows bir uygulamanın kendini varsayılan yapmasına izin vermez; bu yüzden MD Viewer bunu sizin yerinize asla yapmaz. `.md` dosyalarını başka bir program açmıyorsa kurucu MD Viewer'ı varsayılan yapar; başka bir uygulama zaten açıyorsa hiçbir şey değiştirilmez. Kendiniz seçmek için:

- **Windows 11:** *Ayarlar ▸ Uygulamalar ▸ Varsayılan uygulamalar ▸ MD Viewer*, sonra `.md` için MD Viewer'ı seçin. Karşılama penceresindeki ve Ayarlar'daki **Varsayılan Yap…** düğmesi ile **Yardım ▸ Varsayılan Markdown Görüntüleyici Yap…** tam bu sayfayı açar.
- **Windows 10:** *Ayarlar ▸ Uygulamalar ▸ Varsayılan uygulamalar ▸ Dosya türüne göre varsayılan uygulamaları seçin*, sonra `.md` için MD Viewer'ı seçin. Windows 10'da **Varsayılan Yap…** düğmesi genel *Varsayılan uygulamalar* sayfasını açar ve MD Viewer bu adımları gösterir.
- **İki sürümde de:** Dosya Gezgini'nde bir `.md` dosyasına sağ tıklayın ▸ *Birlikte aç* ▸ *Başka bir uygulama seç* ▸ *MD Viewer* ▸ *Her zaman*.

MD Viewer `.canvas` ve `.txt` dosyaları için de *Birlikte aç* listesinde görünür, ama bunlar için kendini asla varsayılan olarak sunmaz. Taşınabilir sürümde dosya ilişkilendirmesi ve **Varsayılan Yap…** denetimleri yoktur.

### Dosya Gezgini'nde önizleme

Bu, Quick Look'un karşılığıdır. Önizleme bölmesi açıkken (Dosya Gezgini'nde **Alt+P**) bir Markdown dosyası seçtiğinizde dosyayı Mermaid diyagramları, matematik ve Obsidian söz dizimiyle çizilmiş olarak okursunuz. Notlar:

- *Microsoft Edge WebView2 Çalışma Zamanı* gerekir; Windows 11'de ve çoğu Windows 10 PC'de vardır. Yoksa önizleme düz metin gösterir.
- Hiçbir şey görünmüyorsa *Dosya Gezgini Seçenekleri ▸ Görünüm*'de *Önizleme bölmesinde önizleme işleyicilerini göster* seçeneğini açın.
- `.md` dosyalarını yalnız tek program önizleyebilir. Başka biri zaten yapıyorsa (örneğin PowerToys'un Markdown önizlemesi) MD Viewer onun yerini almaz; *Ayarlar ▸ Varsayılan uygulama ▸ Dosya Gezgini önizlemesi* hangisinin etkin olduğunu gösterir. Önce diğerini kapatın, sonra MD Viewer'ınkini açın. PowerToys'un önizlemesini sonradan açarsanız MD Viewer'ınkinin yerini alır (PowerToys'un belgelenmiş davranışı) ve MD Viewer Ayarları çakışmayı yeniden gösterir.
- Önizleme yalnız belgenin içindeki görselleri gösterir; dosyanın yanındaki resimler ve web görselleri yüklenmez, `[[bağlantılar]]` çözümlenmez.
- 2 MiB'tan büyük Markdown dosyaları not eşliğinde düz metin (ilk 256 KiB) olarak gösterilir.
- Akıllı Uygulama Denetimi imzasız önizleme bileşenini engelleyebilir (bkz. [Windows'ta kurulum](../README.tr.md#windows-bilgisayarınızı-korudu-smartscreen)); o zaman önizleme bölmesi boş kalır, uygulamanın kendisi etkilenmez.

Önizlemeyi MD Viewer Ayarları'ndan istediğiniz zaman kapatabilirsiniz. Taşınabilir sürümde Dosya Gezgini önizlemesi yoktur.

### Görev çubuğu atlama listesi ve son dosyalar

MD Viewer'ın görev çubuğundaki düğmesine sağ tıklayın: atlama listesi son belgelerinizi ve bir **Son Klasörler** listesini gösterir (bir klasöre tıklamak onu açar). Windows, açtığınız her dosyayı kendi *Son kullanılanlar* listelerine ve atlama listesine ekler. Bu listeler Windows'a aittir ve MD Viewer'ı kaldırdığınızda temizlenmez. Taşınabilir sürümde atlama listesi yoktur.

### Klasörler, yorumlar, yazdırma ve veri

- **Klasör erişim şeridi yok.** Windows'ta MD Viewer işletim sistemi tarafından kısıtlanmaz; bu yüzden [10. Klasör erişimi](#10-klasör-erişimi) geçerli değildir. MD Viewer açtığınız dosya ve klasörleri ve bir belgenin bağlandığı dosyaları (örneğin yanındaki resimler) okur ve klasör izni istemez. Bu sınırı Windows değil uygulama korur.
- **Yorumlar.** `<belge>.md.review.md` yorum dosyası doğrudan belgenin yanına yazılır ve Mac'tekiyle aynı biçimdedir. Klasör yazılabilir değilse yorumlar `%APPDATA%\MD Viewer\Reviews\` içinde tutulur ve sonra belgenin yanına taşınır.
- **Yazdırma.** **Yazdır** Windows yazdırma penceresini açar. Windows seçtiğiniz kâğıdı MD Viewer'a bildirmez; bu yüzden kâğıt boyutu Ayarlar ▸ *Yazdırma ve PDF*'ten gelir. **PDF Olarak Dışa Aktar** **Ctrl+Shift+E**'dir.
- **Hakkında.** *Yardım ▸ MD Viewer Hakkında* sürümü ve derleme numarasını gösterir; destek talebi için sürüm satırına tıklayarak Windows sürümünüz ve işlemci mimarinizle birlikte kopyalayın.
- **Veri.** Ayarlar ve pencere düzeni `%APPDATA%\MD Viewer` içindedir; web motorunun önbelleği `%LOCALAPPDATA%\MD Viewer` içindedir. Kaldırıcının silmesine siz izin vermedikçe kaldırma bunları korur. Bkz. [PRIVACY.md](../PRIVACY.md).
- **Güncellemeler.** MD Viewer güncelleme denetlemez. Yeni kurucuyu [Sürümler sayfasından](https://github.com/suleymanozcan/md-viewer/releases) indirip eski sürümün üstüne kurun; ayarlarınız kalır.

Yardım için [SUPPORT.md](../SUPPORT.md) dosyasına bakın.
