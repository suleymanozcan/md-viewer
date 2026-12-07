<p align="center">
  <img src="docs/assets/app-icon-256.png" width="128" height="128" alt="MD Viewer uygulama simgesi">
</p>

<h1 align="center">MD Viewer</h1>

<p align="center">
  <b>macOS ve Windows için ücretsiz bir Markdown görüntüleyici: yapay zekâ ajanlarının yazdığı planlar ve Obsidian kasaları için.</b>
</p>

<p align="center">
  <a href="README.md">English</a> | Türkçe
</p>

<p align="center">
  <a href="https://github.com/suleymanozcan/md-viewer/releases/latest/download/MDViewer.dmg"><b>⬇&nbsp; MD Viewer'ı macOS için indir</b></a>
</p>

<p align="center">
  <a href="https://github.com/suleymanozcan/md-viewer/releases/latest/download/MD-Viewer-x64-setup.exe"><b>⬇&nbsp; MD Viewer'ı Windows için indir (x64)</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/suleymanozcan/md-viewer/releases/latest/download/MD-Viewer-arm64-setup.exe"><b>Windows (ARM64)</b></a>
</p>

<p align="center">
  <img alt="macOS 14 ve üzeri" src="https://img.shields.io/badge/macOS-14%2B-1f2328?logo=apple&logoColor=white">
  <img alt="Apple silikon ve Intel" src="https://img.shields.io/badge/Apple%20silikon%20%26%20Intel-evrensel-1f2328">
  <img alt="Apple tarafından imzalı ve notarize" src="https://img.shields.io/badge/imzalı%20%26%20notarize-Apple-1f2328">
  <img alt="Windows 10 ve 11, x64 ve ARM64" src="https://img.shields.io/badge/Windows-10%20ve%2011%2C%20x64%20ve%20ARM64-1f2328">
  <img alt="Ücretsiz" src="https://img.shields.io/badge/fiyat-%C3%BCcretsiz-2da44e">
</p>

<p align="center">
  <b>macOS:</b> macOS 14 ve üzeri · Apple silikon ve Intel · App Sandbox, Developer ID ile imzalı, Apple tarafından notarize edilmiş<br>
  <b>Windows:</b> Windows 10 veya 11 · x64 ve ARM64 · kurucu ya da taşınabilir sürüm · <a href="#windows-bilgisayarınızı-korudu-smartscreen">henüz kod imzalı değil</a><br>
  Ücretsiz, hesapsız, çevrimdışı çalışır
</p>

<p align="center">
  <img src="docs/screenshots/hero-tr.png" width="900" alt="MD Viewer, yapay zekâ tarafından yazılmış bir geçiş planını Sayfa modunda, küçük resimler ve cam sekmelerle gösteriyor">
</p>

<p align="center">
  <a href="#neden-md-viewer">Neden</a> ·
  <a href="#özellikler">Özellikler</a> ·
  <a href="#kurulum">Kurulum</a> ·
  <a href="#windowsta-kurulum">Windows</a> ·
  <a href="#klasör-erişimi">Klasör erişimi</a> ·
  <a href="#klavye-kısayolları">Kısayollar</a> ·
  <a href="#sık-sorulan-sorular">SSS</a> ·
  <a href="docs/USAGE.tr.md">Kullanım kılavuzu</a> ·
  <a href="CHANGELOG.md">Değişiklik günlüğü</a>
</p>

## Neden MD Viewer

- **Ajanların yazdığını, yazılırken okuyun.** Yapay zekâ kodlama ajanlarının planları, şartnameleri ve mimari notları Markdown'dır. MD Viewer ajan dosyayı düzenlerken onu takip eder, neyin değiştiğini gösterir, herhangi bir pasaja yorum bırakmanızı sağlar ve bu yorumları ajana hazır bir istem olarak geri verir.
- **Obsidian kasaları için.** Herhangi bir notu ya da klasörü açın; Obsidian'ı başlatmadan wikilink, gömü, callout, özellik kartı, geri bağlantı, etiket, hızlı geçiş, kasada arama ve canvas'ları alın.
- **Yerel ve çevrimdışı.** Mac'te SwiftUI ile yazılmış yerel bir uygulama; indirme boyutu yaklaşık 13 MB, Electron yok. Windows'ta aynı görüntüleyici Electron üzerine kuruludur ve kendi Chromium kopyasını taşır; bu yüzden indirme daha büyüktür (yaklaşık 110 MB). Hesap yok. Mermaid, KaTeX ve gerisi uygulamanın içinde olduğundan tümüyle çevrimdışı çalışır.
- **Ücretsiz ve gizli.** Reklam yok, telemetri yok, abonelik yok. Belgeleriniz bilgisayarınızda kalır. Mac'te MD Viewer macOS App Sandbox (korumalı alan) içinde çalışır: yalnızca açtığınız ya da izin verdiğiniz öğeleri okuyabilir ([Klasör erişimi](#klasör-erişimi) bölümüne bakın). Windows'ta böyle bir korumalı alan yoktur: orada MD Viewer yalnız açtığınız dosyaları ve bir belgenin bağlandığı dosyaları okur; bu sınırı Windows değil uygulama uygular. Bkz. [PRIVACY.md](PRIVACY.md).

## Özellikler

Bu bölümdeki kısayollar Mac içindir; Windows'ta Ctrl ve Alt kullanılır ([Windows kısayol tablosu](docs/USAGE.tr.md#windowsta-klavye-kısayolları)). Ekran görüntüleri, "Windows" yazmıyorsa Mac sürümünü gösterir.

### Okuma

#### Sayfa modu ve küçük resimler

Sayfa modu belgenizi Önizleme'deki gibi A4 sayfalar olarak dizer; solda sayfa küçük resimleri ve tıklanabilir bir İçindekiler listesi bulunur. Başlıklar ve küçük bloklar sayfalar arasında bölünmez; yüksek bir tablo sonraki sayfada başlık satırı tekrarlanarak devam eder. Sayfa ile Akış arasında **⌃⌘1** ve **⌃⌘2** ile geçin; Küçük Resimler **⌥⌘1**, İçindekiler **⌥⌘2** ile açılır.

<p align="center">
  <img src="docs/screenshots/pages-tr.png" width="860" alt="Küçük resim şeridinde ikinci sayfanın seçili olduğu Sayfa modu">
  <br><sub>Sayfa modu: A4 sayfalar, solda küçük resimler, altta sayfa sayacı ve yakınlaştırma.</sub>
</p>

#### Akış modu ve İçindekiler

Akış, metni pencere genişliğine göre yeniden akıtır; uzun okumalar ve dar pencereler için daha rahattır. İçindekiler kenar çubuğu tüm başlıkları listeler; birine tıklayınca oraya gidilir. **⌘+** ve **⌘−** ile yakınlaştırın, **⌘0** ile sıfırlayın; varsayılanı Ayarlar'dan seçebilirsiniz.

<p align="center">
  <img src="docs/screenshots/flow-tr.png" width="860" alt="İçindekiler kenar çubuğu açıkken bir Mermaid diyagramı ve tabloyu gösteren Akış modu">
  <br><sub>İçindekiler kenar çubuğuyla Akış modu. Okudukça geçerli bölüm vurgulanır.</sub>
</p>

#### Açık ve koyu tema

**Görünüm ▸ Tema** menüsünden Açık, Koyu ya da Sistem'i seçin. PDF'e aktarma seçili temayı kullanır; yazdırma ise koyu temada okunan belgeler de okunaklı çıksın diye varsayılan olarak açık temayı kullanır (bkz. [Yazdırma](#yazdırma-ve-pdf-olarak-dışa-aktarma)).

<p align="center">
  <img src="docs/screenshots/themes-tr.png" width="860" alt="Aynı belgenin yarısı açık, yarısı koyu temada">
  <br><sub>Aynı pencere açık (solda) ve koyu (sağda) temada.</sub>
</p>

### Zengin içerik

#### Markdown, Mermaid, KaTeX ve kod

MD Viewer GitHub Flavored Markdown'ı (tablo, görev listesi, üstü çizili, otomatik bağlantı), dipnotları, `> [!NOTE]` gibi uyarı kutularını, front matter kartını, başlık çapalarını, emoji kısa kodlarını, göreli resimleri ve yaklaşık 190 dil için kod vurgulamayı gösterir. **Mermaid** diyagramları ve **KaTeX** formülleri çevrimdışı çizilir ve yalnızca belgede varsa yüklenir.

<p align="center">
  <img src="docs/screenshots/render-tr.png" width="860" alt="Koyu temada bir Mermaid akış şeması, bir KaTeX formülü ve vurgulanmış bir TypeScript kod bloğu">
  <br><sub>Tek belgede Mermaid akış şeması, KaTeX formülü ve vurgulanmış kod (koyu tema).</sub>
</p>

#### ASCII diyagramlar çizime dönüşür

Yapay zekâ ajanları mimariyi düz metinle kutular ve oklarla çizmeyi sever. MD Viewer ASCII ve Unicode kutu diyagramlarını net bir vektör çizim olarak yeniden çizer: kesintisiz çizgiler, yuvarlak köşeler, gerçek ok uçları; açık ve koyu temaya uyar. Akış'ta her diyagram kartında bir **Diyagram | Metin** anahtarı bulunur; PDF'te diyagramın metni seçilebilir ve aranabilir kalır. Uygulama bir bloğun diyagram olduğundan emin değilse bloğa dokunmaz, olduğu gibi bırakır.

<p align="center">
  <img src="docs/screenshots/ascii-tr.png" width="860" alt="Aynı ASCII kutu diyagramı üstte düz metin, altta vektör çizim olarak">
  <br><sub>Üstte: özgün ASCII metin (Metin anahtarı). Altta: aynı blok diyagram olarak yeniden çizilmiş.</sub>
</p>

#### Obsidian notları

MD Viewer varsayılan olarak Obsidian'ın Markdown lehçesini okur: `[[wikilink]]` (etiketli, başlıklı ve blok başvurulu), not, başlık, blok ve görsel `![[gömüleri]]`, callout'lar (13 tür, katlanabilir, iç içe), etiket ve takma ad çipli **Özellikler** kartı, `#etiket`, `==vurgu==`, `%%gizli yorum%%`, `^blok-kimliği`, `- [/]` ve `- [-]` gibi özel görev durumları ve Obsidian satır sonları. Düz GitHub görünümünü mü tercih edersiniz? Ayarlar'da **GitHub** lehçesine geçin; açık belgeler anında güncellenir.

<p align="center">
  <img src="docs/screenshots/obsidian-tr.png" width="860" alt="Özellikler kartı ve callout'lu bir Obsidian notu; solda geri ve giden bağlantıları gösteren Bağlantılar kenar çubuğu">
  <br><sub>Özellikler kartı ve callout'lu bir not. Solda, Bağlantılar kenar çubuğu geri bağlantıları ve giden bağlantıları listeler.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/obsidian-body-tr.png" width="860" alt="Aynı not aşağı kaydırılmış: özel görev durumları, bir vurgu ve gömülü bir bölüm">
  <br><sub>Aynı notun devamı: özel görev durumları, bir ==vurgu== ve gömülü bir bölüm.</sub>
</p>

### Çalışma alanı

#### Cam sekmeler ve bölünmüş görünüm

Belgeler cam bir şeritte sekmeler olarak açılır. İki belgeyi (ya da aynı belgeyi iki kez) **⌥⌘O** ile yan yana koyun ya da bir sekmeyi bölmenin üzerine sürükleyin. Kaydırma eşitleme (**⌃⌘Y**) iki bölmeyi aynı başlıkta tutar; çeviriyi aslıyla ya da yeni planı eskisiyle karşılaştırmak kolaylaşır. Her bölmenin kendi yakınlaştırması ve kendi kenar çubuğu vardır; kenar çubukları pencerenin dış kenarına doğru yansıtılır. Bir sekmeyi **Pencere ▸ Sekmeyi Yeni Pencereye Taşı** ile ayrı pencereye alın; sekmeler arasında **⌘1** ile **⌘9** ya da **⇧⌘[** ve **⇧⌘]** ile geçin.

<p align="center">
  <img src="docs/screenshots/tabs-tr.png" width="860" alt="Cam sekme şeridinde üç belge sekmesi">
  <br><sub>Cam şeritte sekmeler.</sub>
</p>

<p align="center">
  <img src="docs/screenshots/split-tr.png" width="860" alt="Aynı belgenin Türkçe ve İngilizce sürümlerinin aynı başlığa kaydırıldığı, kenar çubuğunun sağ kenarda olduğu bölünmüş görünüm">
  <br><sub>Kaydırma eşitlemeli bölünmüş görünüm: iki sürüm aynı başlığı izler. Etkin bölmenin kenar çubuğu dış kenarda durur.</sub>
</p>

#### Klasörler, kasalar, bağlantılar ve etiketler

**Klasör Aç…** (**⇧⌘O**) bir klasörün Markdown dosyalarını **Dosyalar** kenar çubuğunda (**⌥⌘3**) listeler. Klasörü standart macOS panelinde seçersiniz; MD Viewer klasörü okuma iznini de bu sayede alır ve klasörü hatırlar. Liste canlı güncellenir; favori ve son klasörler tek tıkla açılır. Bir dosyaya tıklayınca yeni sekme açılır; **⌥-tık** sağ bölmede, **⌘-tık** yeni pencerede açar.

Bir Obsidian kasasındaki bir notu açtığınızda MD Viewer klasörü dizinlemeyi bir kez önerir. Tek başına açılan bir not için önce kasanın en üst klasörüne erişim gerekir; şerit bunu ister ([Klasör erişimi](#klasör-erişimi)). Dizin yalnızca bellekte tutulur, hiçbir yere yazılmaz; öneriyi Ayarlar'dan kapatabilirsiniz. Dizinle birlikte **Bağlantılar** kenar çubuğu (**⌥⌘6**) geri ve giden bağlantıları bağlam satırlarıyla gösterir; **Dosyalar ▸ Etiketler** (**#** düğmesi) iç içe etiket ağacını gösterir: üst etiket alt etiketlerini kapsar.

<p align="center">
  <img src="docs/screenshots/vault-prompt-tr.png" width="860" alt="Bir Obsidian kasasını dizinlemeyi öneren tek seferlik bildirim">
  <br><sub>Bir not Obsidian kasasındaysa çıkan tek seferlik öneri.</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/files-tr.png" alt="Klasör ağacını gösteren Dosyalar kenar çubuğu"><br><sub>Dosyalar: klasörün Markdown dosyaları ve alt klasörleri.</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/tags-tr.png" alt="Dosyalar kenar çubuğunun iç içe etiket ağacını gösteren Etiketler modu"><br><sub>Etiketler: not sayılarıyla iç içe etiket ağacı.</sub></td>
  </tr>
</table>

#### Hızlı Geçiş, kasada arama ve Bul

- **Hızlı Geçiş (⌘K)** kasadaki notları bulanık eşleşmeyle bulur; takma adlar dahildir. Sorgu boşken açık sekmeleri ve son belgeleri listeler. **⌘O** "Aç…" olarak kalır.
- **Kasada Ara (⇧⌘F)** tüm notlarda arar: boşlukla ayrılan sözcükler VE anlamına gelir; `"tam ifade"`, `-hariç`, `tag:`, `path:` ve `file:` süzgeçleri çalışır; eşleşme büyük/küçük harf ve aksan duyarsızdır (Türkçe `ı` ve `İ` dahil). Sonuçlar not başına gruplanır.
- **Bul (⌘F, ⌘G, ⇧⌘G)** geçerli belgede Akış, Sayfa ve Canvas'ta arar.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/quick-switcher-tr.png" alt="Birkaç sonuç gösteren Hızlı Geçiş"><br><sub>Hızlı Geçiş (⌘K).</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/vault-search-tr.png" alt="Nota göre gruplanmış Kasada Ara sonuçları"><br><sub>Kasada Ara (⇧⌘F).</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="docs/screenshots/find-tr.png" width="560" alt="Belgede eşleşmeleri vurgulayan bul çubuğu"><br><sub>Belgede Bul (⌘F).</sub></td>
  </tr>
</table>

#### Üzerine gelince önizleme ve Canvas

Akış'ta bir `[[bağlantı]]` üzerinde kısa bir süre bekleyin; hedef notun ilgili bölümü küçük bir kartta görünür. Obsidian `.canvas` dosyaları salt okunur açılır: kaydırma, yakınlaştırma ve sığdırma; not, dosya, bağlantı ve grup düğümleri desteklenir.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/hover-tr.png" alt="Bir wikilink üzerine gelince bağlı notun önizleme kartı"><br><sub>Bağlı notun üzerine gelince önizleme.</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/canvas-tr.png" alt="Notları, metin kartlarını, bir grubu ve okları gösteren bir Obsidian canvas'ı"><br><sub>Salt okunur bir canvas.</sub></td>
  </tr>
</table>

### Yapay zekâ ajanları için

#### Canlı takip

Dosya değiştiğinde belge kendiliğinden yenilenir; ajan dosyayı üzerine yazarak kaydetse bile okuma konumunuz korunur. **Değişiklikleri Takip Et**'i açın (**⇧⌘L**, araç çubuğundaki hedef düğmesi); ajan yazarken görünüm değişen bölüme, isterseniz belge sonuna kayar (**Görünüm ▸ Takip Hedefi**). Kısa bir bildirim takibin ne yaptığını ve dosyanın şu an yazılıp yazılmadığını söyler. Yarım yazılmış dosya, bozuk bir sayfa göstermek yerine atlanır.

<p align="center">
  <img src="docs/screenshots/live-follow-tr.png" width="860" alt="Bir ajanın az önce düzenleyip uzattığı plan; MD Viewer değişen bölümü takip ediyor, altta Takip Ediliyor göstergesi var">
  <br><sub>Bir ajan planı düzenler ve uzatır; MD Viewer değişen bölümü izler. (Buradaki ajan küçük bir betiktir.)</sub>
</p>

#### Değişiklikler

**Değişiklikler** (**⌥⌘4**) oturum boyunca gördüğünüz belge sürümlerini tutar ve neyin değiştiğini gösterir: Akış'ta kenarda değişiklik çubukları, Sayfa'da bölüm rozetleri, kenar çubuğunda *Gördüm Olarak İşaretle* ile satır farkı. Geçmiş kaydedilmez; uygulamadan çıkınca silinir.

<p align="center">
  <img src="docs/screenshots/changes-tr.png" width="860" alt="Belgenin yanında satır farkını ve yeşil değişiklik çubuklarını gösteren Değişiklikler kenar çubuğu">
  <br><sub>Değişiklikler kenar çubuğu silinen ve eklenen satırları gösterir; yeşil çubuklar değişen blokları işaretler.</sub>
</p>

#### Özet kartı

Araç çubuğunun altındaki küçük kart belgeyi bir bakışta özetler; değerler dosyanın kendisinden sayılır (yapay zekâ yok): **görev ilerlemesi** (tıklayınca ilk açık göreve gider), **açık yorumlar**, **bölümler** ve son *Gördüm Olarak İşaretle*'den beri **eklenen ve silinen satırlar**. Bir alana tıklayınca ilgili kenar çubuğu açılır. Ajan yazarken sayılar canlı güncellenir. Kart yazdırılmaz ve dışa aktarılmaz; **Görünüm ▸ Özeti Göster** ya da Ayarlar ▸ *İçerik* ile kapatılır.

#### Yorumlar ve Ajana Gönder

Metni seçin ya da bir bloğun yanındaki **+** işaretine tıklayın ve yorum eklemek için **⇧⌘K**'ya basın. Yorumlar belgenize **dokunmaz**: yanındaki `<belge>.md.review.md` adlı bir yan dosyada saklanır. MD Viewer belgenin klasörüne henüz erişemiyorsa yorumları uygulamanın içinde tutar ve pencerenin altındaki şeritte **Erişim Ver…** önerir; klasöre izin verdiğinizde yorumlar belgenin yanına taşınır ([Klasör erişimi](#klasör-erişimi)). **Ajana Gönder** (**⌥⌘P** ya da *Düzen ▸ Ajan İçin İstemi Kopyala*) açık yorumların hepsini belge yolu ve alıntılarla biçimli bir istem olarak panoya koyar; ajanınıza yapıştırmanız yeter.

Windows'ta yorum yan dosyası doğrudan belgenin yanına, Mac'tekiyle aynı biçimde yazılır. Klasör yazılabilir değilse yorumlar uygulamanın veri klasöründe tutulur ve sonra belgenin yanına taşınır.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/comment-tr.png" alt="Yorumlar kenar çubuğunda seçili bir paragrafa yorum yazılıyor"><br><sub>Yorum yazmak (⌘↩ kaydeder).</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/comments-tr.png" alt="Belgede vurgulanan ve kenar çubuğunda listelenen iki yorumlu pasaj"><br><sub>Yorumlu pasajlar vurgulanır ve listelenir.</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/send-to-agent-tr.png" width="860" alt="İsteminin panoya kopyalandığını söyleyen bildirim">
  <br><sub>Ajana Gönder, yapıştırmaya hazır bir istem kopyalar.</sub>
</p>

#### Görev kutusu tıklama

Bir `- [ ]` kutusuna tıklayın; MD Viewer değişikliği `.md` dosyasına yazar. **⌘Z** geri alır; bu arada dosya diskte değiştiyse hiçbir şeyin üzerine yazmak yerine tıklama reddedilir.

<p align="center">
  <img src="docs/screenshots/tasks-tr.png" width="860" alt="Bazı kutuları işaretli bir görev listesi">
  <br><sub>Görüntüleyicide bir görevi işaretleyin; diskteki dosya güncellenir.</sub>
</p>

### Çıktı ve sistem

#### Yazdırma ve PDF olarak dışa aktarma

**PDF Olarak Dışa Aktar** (**⇧⌘E**) belgeyi seçili temayla kaydeder. **Yazdır** (**⌘P**) belgeyi yazdırma panelinde seçili kâğıda göre (A4, ABD'de Letter) 20 mm kenar boşluğuyla sayfalar ve varsayılan olarak açık temayı kullanır: beyaz kâğıt ve siyah metin, siz koyu temada okusanız bile daha okunaklıdır ve mürekkep tasarrufu sağlar. Ayarlar ▸ *Yazdırma ve PDF* ▸ *Yazdırırken tema* ile seçili temaya geçilir.

Windows'ta **Yazdır** (**Ctrl+P**) Windows yazdırma penceresini açar; kâğıt boyutu Ayarlar ▸ *Yazdırma ve PDF*'ten gelir, çünkü Windows seçtiğiniz kâğıdı MD Viewer'a bildirmez. **PDF Olarak Dışa Aktar** **Ctrl+Shift+E**'dir.

<p align="center">
  <img src="docs/screenshots/print-tr.png" width="860" alt="Koyu temalı bir belgenin önünde yazdırma paneli; önizlemede açık renkli sayfa">
  <br><sub>Yazdırma önizlemesi: koyu temalı belge açık renkli sayfaya basılır.</sub>
</p>

#### Quick Look (Hızlı Bakış)

Finder'da bir Markdown dosyasında **Boşluk** tuşuna basın; aynı oluşturucuyla önizlenir: Mermaid, KaTeX, kod vurgulama, açık ve koyu tema ve Obsidian söz dizimi. Quick Look'ta kasa yoktur; bu yüzden `[[bağlantı]]`lar çözümlenmez, dosyanın yanındaki görseller gösterilmez ve 2 MiB üstü dosyalar düz metin görünür.

Windows'ta karşılığı Dosya Gezgini'ndeki önizleme bölmesidir; bkz. [Windows notları](#windows-notları).

#### Ayarlar

Tema, varsayılan görünüm ve yakınlaştırma, yazdırma teması, yeni belgelerin nasıl açılacağı (sekme ya da pencere), takip varsayılanları, Markdown lehçesi, kasa dizinleme önerisi, arayüz dili (Sistem, Türkçe ya da English; yeniden başlatınca uygulanır), uzak görseller, izin verdiğiniz klasörler ([Klasör erişimi](#klasör-erişimi), yalnız macOS) ve varsayılan Markdown uygulaması (Windows'ta ayrıca Dosya Gezgini önizlemesi).

<p align="center">
  <img src="docs/screenshots/settings-tr.png" width="720" alt="Ayarlar penceresinin üst ve alt bölümleri yan yana">
  <br><sub>Ayarlar (pencerenin üst ve alt bölümü yan yana).</sub>
</p>

#### Hakkında penceresi ve Yardım menüsü

**MD Viewer ▸ MD Viewer Hakkında** (Windows'ta **Yardım ▸ MD Viewer Hakkında**) sürümü ve derleme numarasını gösterir. Sürüm satırına tıklayınca macOS ya da Windows sürümünüz ve işlemci mimarinizle birlikte panoya kopyalanır; destek talebinize yapıştırabilirsiniz. Düğmeler web sitesini, geliştiriciye yeni bir e-postayı, kaynak ve indirmeler sayfasını, sorun formunu ve gizlilik politikasını varsayılan uygulamalarınızda açar. **Lisanslar ve Bildirimler**, MD Viewer'ın içindeki açık kaynak kütüphaneleri tam lisans metinleriyle listeler; metinler uygulamayla gelir ve ağ bağlantısı olmadan açılır. **Yardım** menüsünde aynı web sitesi, sorun ve gizlilik bağlantıları bulunur.

<p align="center">
  <img src="docs/screenshots/about-tr.png" width="380" alt="Sürüm, geliştirici kartı ve altı bağlantı düğmesiyle Hakkında penceresi">
  <br><sub>Hakkında penceresi. Sürümü kopyalamak için tıklayın.</sub>
</p>

## Kurulum

**macOS:** aşağıdaki adımları izleyin. **Windows:** bkz. [Windows'ta kurulum](#windowsta-kurulum).

1. [DMG'yi indirin](https://github.com/suleymanozcan/md-viewer/releases/latest/download/MDViewer.dmg) (eski sürümler [Sürümler sayfasında](https://github.com/suleymanozcan/md-viewer/releases)).
2. DMG'yi açın ve **MD Viewer**'ı **Applications** kısayoluna sürükleyin.
3. MD Viewer'ı Applications'tan açın. Uygulama Developer ID ile imzalı ve Apple tarafından notarize edilmiştir; bu yüzden sağ tık ▸ Aç gibi bir yola gerek kalmadan açılır. macOS ilk açılışta her zamanki "İnternet'ten indirilmiş" onayını gösterebilir.

**İndirmeyi doğrulayın (isteğe bağlı).** Her sürümde DMG'nin yanında bir SHA-256 özeti listelenir. Mac'inizdekiyle karşılaştırın:

```bash
shasum -a 256 ~/Downloads/MDViewer.dmg
```

**Varsayılan Markdown görüntüleyiciniz yapın.** Uygulamada *MD Viewer ▸ Varsayılan Markdown Görüntüleyici Yap…* komutunu seçin (ya da karşılama penceresindeki ya da Ayarlar'daki düğmeyi kullanın). MD Viewer bunu kendiliğinden asla yapmaz. Dilerseniz Finder'da bir `.md` dosyası seçip **⌘I**'ya basın, *Birlikte Aç* altından MD Viewer'ı seçin ve *Tümünü Değiştir…*'e tıklayın.

**Quick Look'u açın.** Önizleme uzantısı uygulamanın içinde gelir. Uygulamayı Applications'a kopyalayıp bir kez açın. Önizleme yine görünmezse Sistem Ayarları'nı açıp Hızlı Bakış uzantıları listesini arayın (yeni macOS sürümlerinde *Giriş Öğeleri ve Uzantılar* altındadır; tam yol macOS sürümüne göre değişir) ve *MD Viewer Quick Look*'u etkinleştirin. Başka bir Markdown Quick Look uzantısı kuruluysa `.md` dosyalarını bunlardan yalnızca biri ele alabilir.

<!-- APP_STORE_URL -->

**Mac App Store: yakında.** MD Viewer, Mac App Store'a "MD Viewer for Markdown Docs" adıyla geliyor. Buradaki doğrudan indirme ana kanal olarak kalır. İkisi de aynı korumalı alandaki uygulamadır.

**0.2.x'ten güncelleme.** Eski uygulamanın yerine yenisini koyun. Ayarlarınız kendiliğinden taşınır. MD Viewer 1.0 korumalı alanda çalıştığı için bir kez karşılama penceresiyle açılır ve son klasörlerden biri yeniden izin isteyebilir; [SSS](#sık-sorulan-sorular)'ye bakın.

**İki sürüm aynı Mac'te.** Doğrudan indirmeyi ve Mac App Store sürümünü birlikte kurarsanız macOS, ikincisini ilk açtığınızda bir kez, daha önce açtığınız sürümden farklı bir uygulamayı gerçekten açmak isteyip istemediğinizi sorabilir. **Yine de Aç**'ı seçin; sonrasında ikisi de sormadan açılır.

**Dil.** Arayüz Türkçe ve English olarak sunulur ve sistem dilinizi izler. *Görünüm ▸ Dil* menüsünden ya da Ayarlar'dan değiştirin.

**Görünüm.** macOS 26'da arayüz Liquid Glass kullanır. macOS 14 ve 15'te sistemin yarı saydam malzemelerini kullanır.

## Windows'ta kurulum

MD Viewer'ın Windows sürümü **Windows 10 ya da 11** yüklü, **x64 veya ARM64** bir PC ister. Mac'tekiyle aynı görüntüleyicidir (aynı çizim, aynı Markdown ve Obsidian söz dizimi) ve Electron üzerine kuruludur. Kurucu, kendi Chromium kopyasını taşıdığı için yaklaşık 110 MB'tır.

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/windows-welcome.png" alt="Windows'ta MD Viewer karşılama penceresi: bırakma alanı, Ctrl+O gösteren Dosya Aç düğmesi ve boş son dosya ile klasör listeleri"><br><sub>Windows'ta karşılama penceresi (arayüz İngilizce).</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/windows-pages.png" alt="Windows'ta MD Viewer, uzun bir örnek belgeyi Sayfa modunda, solda sayfa küçük resimleri ve İçindekiler listesiyle gösteriyor"><br><sub>Windows'ta Sayfa modu (arayüz İngilizce).</sub></td>
  </tr>
</table>

1. PC'nize uygun kurucuyu [Sürümler sayfasından](https://github.com/suleymanozcan/md-viewer/releases/latest) indirin: [**x64**](https://github.com/suleymanozcan/md-viewer/releases/latest/download/MD-Viewer-x64-setup.exe) (çoğu PC) ya da [**ARM64**](https://github.com/suleymanozcan/md-viewer/releases/latest/download/MD-Viewer-arm64-setup.exe) (Surface Pro X, Snapdragon X işlemcili PC'ler ve diğer ARM cihazlar). Hangisine sahip olduğunuzu görmek için *Ayarlar ▸ Sistem ▸ Hakkında* sayfasında *Sistem türü*'ne bakın.
2. Çalıştırın. MD Viewer yalnız sizin kullanıcınız için kurulur ve yönetici izni istemez. Klasörü ikinci sayfada değiştirebilirsiniz.
3. MD Viewer'ı Başlat menüsünden açın ya da bir `.md` dosyasına çift tıklayın.

[Sürümler sayfasında](https://github.com/suleymanozcan/md-viewer/releases/latest) **taşınabilir** sürüm de vardır (`MD-Viewer-<sürüm>-x64-portable.exe` ve `MD-Viewer-<sürüm>-arm64-portable.exe`). Kurulum gerektirmez, ama dosya ilişkilendirmesi, Başlat menüsü girdisi, görev çubuğu atlama listesi, Dosya Gezgini önizlemesi ve *Varsayılan Yap…* denetimleri yoktur; bunlar için kurucuyu kullanın.

**İndirmeyi doğrulayın (isteğe bağlı).** Sürümler sayfasındaki her `.exe` dosyasının yanında ona ait bir `<dosya adı>.sha256` dosyası vardır. Yukarıdaki iki sabit adlı indirme bağlantısı sürüm adlı kurucuların kopyasıdır; bu yüzden `MD-Viewer-<sürüm>-x64-setup.exe.sha256` ya da `MD-Viewer-<sürüm>-arm64-setup.exe.sha256` ile karşılaştırın. PowerShell'de (özetteki harf büyüklüğü önemli değildir):

```powershell
Get-FileHash $env:USERPROFILE\Downloads\MD-Viewer-x64-setup.exe -Algorithm SHA256
```

**Önce bilmeniz gerekenler.**

- Çalıştırılabilir dosyalar **henüz kod imzalı değildir**; bu yüzden Windows ilk çalıştırmada onay isteyecektir (aşağıya bakın).
- **ARM64** kurucusu ve taşınabilir sürümü derlenip paketlenir, ama gerçek bir ARM64 PC'de henüz çalıştırılmamıştır.
- **Windows 10** desteklenir, ama otomatik testler yalnız Windows Server 2025'te (x64) çalıştı.
- **Görünüm.** Windows 11'de pencere Mica malzemesini kullanır; Windows 10 düz bir zemin gösterir.
- **Dil.** Arayüz Türkçe ve English olarak sunulur ve sistem dilinizi izler; *Görünüm ▸ Dil* menüsünden ya da Ayarlar'dan değiştirin.

### "Windows bilgisayarınızı korudu" (SmartScreen)

İndirdiğiniz kurucuyu ilk çalıştırışınızda Windows SmartScreen, çalıştırılabilir dosyalar henüz imzalı olmadığı için *Windows bilgisayarınızı korudu* uyarısını gösterebilir ve yayıncıyı bilinmeyen olarak adlandırabilir. Dosyayı bu sayfadan indirdiyseniz:

1. **Ek bilgi**'ye tıklayın.
2. **Yine de çalıştır**'a tıklayın.

**Akıllı Uygulama Denetimi** (Smart App Control) açıksa (Windows 11, *Ayarlar ▸ Gizlilik ve güvenlik ▸ Windows Güvenliği ▸ Uygulama ve tarayıcı denetimi*), imzasız programları tümüyle engelleyebilir ve "Yine de çalıştır" düğmesi çıkmaz. Bu durumda MD Viewer imzalanana kadar kurulamaz. Akıllı Uygulama Denetimi'ni kapatmak tüm sistemi ilgilendiren bir karardır ve çoğu Windows 11 sürümünde Windows'u yeniden kurmadan geri alınamaz; bu yüzden önermiyoruz.

### Windows notları

- **Kısayollar.** ⌘ yerine Ctrl, ⌥ yerine Alt kullanılır; birkaç istisna vardır: örneğin Sayfa ve Akış **Ctrl+Shift+1** ve **Ctrl+Shift+2**'dir. AltGr, Ctrl+Alt sayıldığı için `Ctrl+Alt+<tuş>` hiç kullanılmaz. Tablonun tamamı [kullanım kılavuzundadır](docs/USAGE.tr.md#windowsta-klavye-kısayolları).
- **Menüler.** Menüler (Dosya, Düzen, Görünüm, Pencere, Yardım) başlık çubuğundadır. Dar pencerede tek **☰** düğmesine iner; **Alt** tuşuna tek başına basmak odağı menülere taşır. *MD Viewer Hakkında* ve *Varsayılan Markdown Görüntüleyici Yap…* **Yardım** menüsündedir.
- **Yorumlar.** `<belge>.md.review.md` yorum dosyası Mac'tekiyle aynı biçimdedir; bir ajan onu aynı şekilde okur.
- **Dosya Gezgini önizlemesi.** Quick Look'un karşılığı: önizleme bölmesi açıkken (Dosya Gezgini'nde **Alt+P**) bir Markdown dosyası seçin ve çizilmiş olarak okuyun. *Microsoft Edge WebView2 Çalışma Zamanı* gerekir (Windows 11'de ve çoğu Windows 10 PC'de vardır); yoksa önizleme düz metin gösterir. `.md` dosyalarını yalnız tek program önizleyebilir: başka biri zaten yapıyorsa (örneğin PowerToys'un Markdown önizlemesi) MD Viewer onun yerini almaz; PowerToys'un önizlemesini sonradan açarsanız MD Viewer'ınkinin yerini alır. MD Viewer Ayarları hangisinin etkin olduğunu gösterir. Ayrıntılar [kullanım kılavuzundadır](docs/USAGE.tr.md#dosya-gezgininde-önizleme).
- **Varsayılan Markdown uygulaması.** Windows bir uygulamanın kendini varsayılan yapmasına izin vermez ve MD Viewer bunu denemez. `.md` dosyalarını başka bir program açmıyorsa kurucu MD Viewer'ı varsayılan yapar; açıyorsa hiçbir şey değiştirilmez. Kendiniz seçmek için *Ayarlar ▸ Uygulamalar ▸ Varsayılan uygulamalar ▸ MD Viewer*'ı (Windows 11) ya da karşılama penceresindeki ve Ayarlar'daki, o sayfayı açan **Varsayılan Yap…** düğmesini kullanın. İki Windows sürümü için adımlar [kullanım kılavuzundadır](docs/USAGE.tr.md#windowsta-varsayılan-markdown-uygulaması).
- **Klasör erişim şeridi yok.** Windows'ta MD Viewer işletim sistemi tarafından kısıtlanmaz: açtığınız dosya ve klasörleri ve bir belgenin bağlandığı dosyaları (örneğin yanındaki resimler) okur ve klasör izni istemez. Bu sınırı Windows değil uygulama korur. Bkz. [PRIVACY.md](PRIVACY.md).
- **Kaldırma.** *Ayarlar ▸ Uygulamalar ▸ Yüklü uygulamalar ▸ MD Viewer ▸ Kaldır.* Ayarlarınız ve yorum yedekleri varsayılan olarak kalır; kaldırıcı bunları da silmek isteyip istemediğinizi sorar (`%APPDATA%\MD Viewer` ve `%LOCALAPPDATA%\MD Viewer`). Windows'un kendi *Son kullanılanlar* listeleri ve atlama listeleri Windows'a aittir; temizlenmez.
- **Güncellemeler.** MD Viewer güncelleme denetlemez. Yeni kurucuyu [Sürümler sayfasından](https://github.com/suleymanozcan/md-viewer/releases) indirip eski sürümün üstüne kurun; ayarlarınız kalır. Windows sürümü kendi Chromium kopyasını taşır; bu yüzden yeni sürümler duyurulduğunda kurun: Chromium güvenlik düzeltmelerini onlar getirir.

## Klasör erişimi

Bu bölüm Mac sürümünü anlatır. Windows'ta klasör erişim şeridi ve *Klasör Erişimi* ayarları yoktur; bkz. [Windows notları](#windows-notları).

MD Viewer macOS **App Sandbox** (korumalı alan) içinde çalışır; doğrudan indirme ile Mac App Store sürümü aynı biçimde korumalı alandadır. Sizin için bunun tek bir kuralı var: MD Viewer yalnızca açtığınız ya da izin verdiğiniz öğeleri okuyabilir. Diskinizde gezinemez ve hiçbir belge onu, izin verdiğiniz klasörlerin dışındaki dosyaları okumaya yönlendiremez.

**Bir belgeyi açmak hiçbir zaman izin istemez.** İzin yalnızca bir belge, *yanındaki* şeylere işaret ettiğinde gerekir:

- belgenin yanındaki görseller, örneğin `![grafik](images/chart.png)`;
- `[[wikilink]]`lerin ve `![[gömü]]`lerin başvurduğu diğer notlar (kasada, kasanın en üst klasörü);
- yorum yan dosyası `<ad>.md.review.md`; yapay zekâ ajanının okuyabilmesi için belgenin yanında durması gerekir.

Böyle bir durumda belge penceresinin altında bir **şerit** belirir ve neyin eksik olduğunu söyler; örneğin *Bu belgedeki resimleri göstermek için klasöre erişim verin*. Şerit yalnızca bir ileti ve üç düğme gösterir; kendiliğinden hiçbir zaman panel açmaz.

<p align="center">
  <img src="docs/screenshots/access-band-tr.png" width="860" alt="Resimleri gösterilemeyen bir belge; altta Erişim Ver, Şimdi Değil ve Bu Klasör İçin Sorma düğmeli klasör erişim şeridi">
  <br><sub>Şerit: bu belgenin resimleri, MD Viewer'ın henüz okuma izni olmayan bir klasörde duruyor.</sub>
</p>

- **Erişim Ver…** standart macOS klasör panelini açar. Panel, MD Viewer'ın ihtiyaç duyduğunu düşündüğü klasörde açılır: belgenin kendi klasörü ya da belge `../images` veya `![[../not]]` gibi bir yola başvuruyorsa bir üst klasör. Bir klasör seçin (belge onun içinde olmalı) ve **Erişim Ver**'e tıklayın. Belge hemen resimleri ve bağlantılarıyla yeniden çizilir; yorumları da yanına taşınır.
- **Şimdi Değil** şeridi, MD Viewer'dan çıkana kadar bu belge için gizler.
- **Bu Klasör İçin Sorma** o klasördeki belgeler için şeridi durdurur. Ayarlar'dan geri getirebilirsiniz.

Belge, daha önce **Klasör Aç…** ile açtığınız bir klasörün içindeyse **Erişim Ver…** paneli göstermeden o izni yükseltebilir. İzin verilen klasörlerin dışındaki bir Markdown dosyasına giden bağlantıya tıklamak, paneli doğrudan o dosyanın klasörü için açar.

Güvenlik için MD Viewer ev klasörünüzün tamamına, bir diskin tamamına, sistem klasörlerine, Library'ye ya da gizli klasörlere erişim almaz. Belgenin kendi klasörünü ya da bunların dışında kalan bir üst klasörü seçin.

**MD Viewer izin verdiğiniz klasörleri hatırlar.** Bundan sonra izinli bir klasörün içindeki belgeler resimleri, bağlantıları ve yorumlarıyla, şeritsiz açılır. İzin yalnızca Mac'inizde, macOS güvenlik kapsamlı yer imi olarak saklanır ve Mac'inizden hiç çıkmaz.

**Ayarlar ▸ Klasör Erişimi** izin verilen her klasörü yoluyla, nasıl kullanıldığıyla (*Belgeler, resimler ve bağlantılar* ya da **Klasör Aç…** ile açtığınız klasör için *Yalnızca klasör gezintisi*) ve son kullanım zamanıyla listeler.

- **Kaldır** tek bir klasörün, **Hepsini Kaldır** tümünün erişimini kaldırır. Mac'inizde hiçbir şey silinmez; bir belge klasöre ihtiyaç duyduğunda MD Viewer yeniden sorar.
- **Klasör Ekle…** bir klasöre önceden izin verir; böylece belgeleri için şerit çıkmaz.
- **Yeniden Seç…** taşınmış, yeniden adlandırılmış ya da silinmiş bir klasör için görünür; MD Viewer'a yeni yerini gösterin.
- **Yeniden Sor**, MD Viewer'a sormamasını söylediğiniz klasörler için şeridi geri getirir.

<p align="center">
  <img src="docs/screenshots/settings-access-tr.png" width="440" alt="Klasör Erişimi bölümüne kaydırılmış Ayarlar penceresi; izin verilmiş tek klasör, Kaldır ve Klasör Ekle düğmeleriyle listelenir">
  <br><sub>Ayarlar ▸ Klasör Erişimi: izin verdiğiniz klasörler.</sub>
</p>

**Size ne kazandırır.** Yukarıdaki listeyi macOS'un kendisi uygular; bu yüzden MD Viewer Mac'inizin geri kalanını okuyamaz ve listenin tamamını Ayarlar'da görüp değiştirebilirsiniz. Korumalı alanın gizlilik faydası budur; bkz. [PRIVACY.md](PRIVACY.md).

## Klavye kısayolları

Tüm kısayollar menülerde de görünür. Aşağıdaki tablo Mac içindir; Windows kısayolları [kullanım kılavuzundadır](docs/USAGE.tr.md#windowsta-klavye-kısayolları) (⌘ yerine Ctrl, ⌥ yerine Alt; birkaç istisnayla).

| Kısayol | Eylem |
|---|---|
| ⌘O · ⇧⌘O | Aç… · Klasör Aç… |
| ⌘K | Hızlı Geçiş… |
| ⇧⌘F | Kasada Ara… |
| ⌘F · ⌘G · ⇧⌘G | Bul… · Sonrakini Bul · Öncekini Bul |
| ⇧⌘R | Klasörü Yenile |
| ⌥⌘O · ⌥⇧⌘O | Yan Yana Aç… · Bu Belgeyi Yan Yana Aç |
| ⌘W · ⇧⌘W | Sekmeyi Kapat · Pencereyi Kapat |
| ⌘1 … ⌘8 · ⌘9 | 1…8. sekme · son sekme |
| ⇧⌘[ · ⇧⌘] (ayrıca ⌃⇧⇥ · ⌃⇥) | Önceki sekme · Sonraki sekme |
| ⌃⌘1 · ⌃⌘2 | Sayfa görünümü · Akış görünümü |
| ⌥⌘1 … ⌥⌘6 | Kenar çubuğu: Küçük Resimler · İçindekiler · Dosyalar · Değişiklikler · Yorumlar · Bağlantılar |
| ⌃⌘S · ⌃⌥⌘S | Sol kenar çubuğunu gizle/göster · sağ kenar çubuğunu gizle/göster |
| ⇧⌘L | Değişiklikleri Takip Et |
| ⌃⌘X · ⌃⌘Y | Bölmeleri Değiştir · Kaydırmayı Eşitle |
| ⌥⌘← · ⌥⌘→ | Sol bölmeye · sağ bölmeye odaklan |
| ⌘+ · ⌘− · ⌘0 | Yakınlaştır · Uzaklaştır · Varsayılan Yakınlaştırmaya Dön (Türkçe klavye için [SSS](#sık-sorulan-sorular)'ye bakın) |
| ⌃⌘0 · ⌥⌘0 · ⌥⌘9 | Gerçek Boyut · Genişliğe Sığdır · Sayfaya Sığdır |
| ⇧⌘K | Yorum Ekle… |
| ⌥⌘P | Ajana Gönder (Ajan İçin İstemi Kopyala) |
| ⇧⌘E · ⌘P | PDF Olarak Dışa Aktar… · Yazdır… |
| ⌘R · ⌃⌘F | Yeniden Yükle · Tam Ekran |
| ⌘, | Ayarlar |

## Gizlilik

MD Viewer hiçbir veri toplamaz; hesap, analitik ya da izleme içermez ve ağ üzerinden hiçbir şey göndermez: MD Viewer'ın kendi kodunda ağ iletişimi, güncelleme denetimi ve telemetri yoktur. Giden bağlantılar için sandbox hakkı yalnızca belgelerinizi çizen macOS web motoru onsuz başlayamadığı için vardır. Uzak görseller varsayılan olarak kapalıdır; açarsanız görsel sunucuları, her web sitesi gibi, IP adresinizi görür. Verdiğiniz klasör izinleri yalnızca Mac'inizde saklanır. Uygulamanın dosyalarınıza yazdığı tek şeyler, tıkladığınız bir görev kutusu ve `.review.md` yorum yan dosyasıdır. Politikanın tamamı [PRIVACY.md](PRIVACY.md) dosyasında (English ve Türkçe).

**Windows'ta** MD Viewer'ın kendi kodu ağ isteği yapmaz, güncelleme denetlemez ve telemetri içermez; belgelerinizi çizen pencereler, ayarını açtığınızda internetteki görseller dışında her web isteğini engeller. Windows sürümü, kendi Chromium kopyasını taşıyan Electron üzerine kuruludur. Ayarlar, pencere düzeni, açık olan dosya ve klasörler ve belgenin yanına yazılamayan yorumların yedekleri PC'nizde (`%APPDATA%\MD Viewer` ve `%LOCALAPPDATA%\MD Viewer` içinde) saklanır ve PC'nizden hiç çıkmaz. Windows'ta App Sandbox yoktur; bkz. [Windows notları](#windows-notları) ve [PRIVACY.md](PRIVACY.md).

## Sık Sorulan Sorular

**Türkçe klavyemde zoom kısayolları çalışmıyor.**
Türkçe PC düzeninde `+` Shift+4, `=` Shift+0 tuşundadır ve ⌘⇧4 gibi sistem kısayollarıyla çakışır. MD Viewer tuşun ürettiği karaktere bakar: yakınlaştırmak için **⌘ ve `*` tuşuna** (0'ın sağındaki tuş, Shift'siz) ya da **⌘ ve sayısal tuş takımındaki `+`'ya**, uzaklaştırmak için **⌘ ve `-`'ye** (ya da tuş takımındaki `-`) basın. ABD düzeninde ⌘+ ve ⌘= çalışır. Bölünmüş görünümde yakınlaştırma etkin bölmeye uygulanır.

**Türkçe klavyemde zoom kısayolları çalışmıyor (Windows).**
**Ctrl ve `*` tuşuna** (0'ın sağındaki tuş, Shift'siz) ya da **Ctrl ve sayısal tuş takımındaki `+`'ya** basarak yakınlaştırın, **Ctrl ve `-`** (ya da tuş takımındaki `-`) ile uzaklaştırın. ABD düzeninde Ctrl+`+` ve Ctrl+`=` çalışır.

**Obsidian söz dizimini nasıl kapatırım?**
Ayarlar ▸ *Markdown* ▸ *Markdown lehçesi* bölümünden **GitHub**'ı seçin. Açık belgeler hemen yeniden çizilir. Otomatik algılama yoktur: varsayılan olarak her belge Obsidian söz dizimiyle okunur. Kasa dizinleme önerisini durdurmak için aynı bölümde *Obsidian kasalarını dizinlemeyi öner*'i kapatın.

**İnternetteki görseller neden görünmüyor?**
Uzak görseller varsayılan olarak kapalıdır; çünkü yüklenmeleri IP adresinizi ve belgeyi ne zaman açtığınızı gösterir. Ayarlar ▸ *İçerik* ▸ *İnternetteki görselleri yükle* ile açabilirsiniz.

**Koyu temada okuyorum ama yazdırma neden açık tema kullanıyor?**
Beyaz kâğıt üzerinde siyah metin daha okunaklıdır ve mürekkep tasarrufu sağlar. Ayarlar ▸ *Yazdırma ve PDF* ▸ *Yazdırırken tema* ile değiştirin. PDF'e aktarma her zaman seçili temayı kullanır.

**Quick Look önizlemesi görünmüyor.**
[Kurulum](#kurulum) bölümüne bakın. Uygulamayı Applications'tan bir kez açın ve Sistem Ayarları'ndaki Hızlı Bakış uzantıları listesini kontrol edin. Yine de görünmüyorsa Terminal'de `qlmanage -r` ile Quick Look önbelleğini sıfırlayın.

**Windows "bilgisayarınızı korudu" diyor ya da kurucu başlamıyor.**
[Windows bilgisayarınızı korudu](#windows-bilgisayarınızı-korudu-smartscreen) bölümüne bakın. Çalıştırılabilir dosyalar henüz imzalı değil; bu yüzden SmartScreen onay ister ve Akıllı Uygulama Denetimi açıksa onları tümüyle engelleyebilir.

**Dosya Gezgini önizlemesi boş (Windows).**
Dosya Gezgini'nde önizleme bölmesini **Alt+P** ile açın ve *Dosya Gezgini Seçenekleri ▸ Görünüm*'de *Önizleme bölmesinde önizleme işleyicilerini göster*'in açık olduğundan emin olun. PowerToys gibi başka bir program `.md` dosyalarını zaten önizliyorsa MD Viewer onun yerini almaz; MD Viewer Ayarları hangisinin etkin olduğunu söyler. Akıllı Uygulama Denetimi açıksa imzasız önizleme bileşeni engellenebilir, uygulamanın kendisi çalışır. Bkz. [Windows notları](#windows-notları).

**MD Viewer dosyalarımı düzenler mi?**
Yalnızca iki durumda: bir görev kutusuna tıkladığınızda (`.md` dosyası güncellenir; ⌘Z, Windows'ta Ctrl+Z, geri alır) ve yorum eklediğinizde (ayrı bir `<ad>.md.review.md` dosyasına kaydedilir; belgenin kendisi değişmez). Geri kalan her şey salt okunurdur. Mac'te korumalı alan nedeniyle MD Viewer yalnızca açtığınız ya da izin verdiğiniz dosya ve klasörlere yazabilir; Windows'ta korumalı alan yoktur ve uygulamanın kendisi bu iki durumla yetinir.

**Yorumlarım nerede saklanıyor?**
Belgenin yanında, `<ad>.md.review.md` dosyasında. Düz Markdown'dır. Belgeyle birlikte saklayın ya da işiniz bitince silin. Belgenin klasörüne izin verene kadar ([Klasör erişimi](#klasör-erişimi)) yorumlar bunun yerine uygulamanın içinde tutulur; izin verir vermez belgenin yanına taşınır.

**MD Viewer güncellemeleri kendisi denetler mi?**
Hayır. Doğrudan indirme hiçbir zaman denetlemez; yeni sürümleri [Sürümler sayfasından](https://github.com/suleymanozcan/md-viewer/releases) indirin, [değişiklik günlüğü](CHANGELOG.md) neyin değiştiğini listeler. Mac App Store sürümünü App Store günceller. Windows sürümü de denetlemez: yeni kurucuyu indirip eski sürümün üstüne kurun; ayarlarınız kalır.

**MD Viewer neden klasör izni istiyor?**
MD Viewer macOS App Sandbox içinde çalıştığı için yalnızca açtığınız dosyayı okuyabilir. Belgenin yanında duran görselleri göstermek, `[[bağlantıları]]` çözmek ya da yorumları yanına kaydetmek için klasöre ihtiyaç duyar. Şerit yalnızca o zaman çıkar ve klasör panelini yalnızca **Erişim Ver…** düğmesine tıklamanız açar. MD Viewer klasörü hatırlar ve Ayarlar ▸ *Klasör Erişimi* altında listeler; oradan kaldırabilirsiniz. Bkz. [Klasör erişimi](#klasör-erişimi).

**0.2'den güncelledim, son klasörlerim izin istiyor.**
1.0 sürümü korumalı alanda çalışır. 0.2.x, son ve favori klasörlerinizi macOS'un artık istediği izin olmadan kaydetmişti; bu yüzden *Yeniden açmak için erişim verin* yazan bir klasör tek bir onay ister: tıklayın, panelde klasörü seçin ve **Erişim Ver**'e tıklayın. MD Viewer o andan sonra hatırlar. Ayarlarınız kendiliğinden taşınır; 0.2.x'in açık sekmeleri ve son belgeler listesi bir kez boş başlar.

**Hem doğrudan indirmeyi hem Mac App Store sürümünü kurdum ve macOS açmak isteyip istemediğimi soruyor.**
İkisi aynı kimliğe sahip aynı uygulamadır; bu yüzden macOS, açtığınız ikinci sürümü daha önce açtığınız bir uygulamanın farklı bir derlemesi sayıp bir kez sorabilir. **Yine de Aç**'ı seçin; sonrasında ikisi de sormadan açılır.

## Geri bildirim

Bir hata mı buldunuz ya da bir fikriniz mi var? [Issue açın](https://github.com/suleymanozcan/md-viewer/issues/new/choose); form macOS ya da Windows sürümünüzü, MD Viewer sürümünü ve küçük bir Markdown örneğini ister. Lütfen özel belgelerinizi eklemeyin. Ayrıca [hello@minata.dev](mailto:hello@minata.dev) adresine yazabilirsiniz. Daha fazlası [SUPPORT.md](SUPPORT.md) ve [kullanım kılavuzunda](docs/USAGE.tr.md).

## Hakkında

MD Viewer, **Minata Entertainment, LLC** tarafından geliştirilir. Minata Entertainment, Türkiye'nin Antalya kentinde çalışan, ABD'nin Delaware eyaletinde limited şirket olarak kurulmuş bir stüdyodur. Bir ürünü ilk fikirden yayın sürümüne kadar (mimari, arka uç, istemci, mağaza sayfası) götürür ve çıkıştan sonra da yanında kalır.

[minata.dev](https://minata.dev/tr/) · [hello@minata.dev](mailto:hello@minata.dev)

## Lisans

MD Viewer ticari işler dahil kullanımı ücretsizdir ve değiştirilmemiş DMG ve EXE dosyalarını yeniden dağıtabilirsiniz. Kapalı kaynaklı bir yazılımdır ve garanti verilmez. Bkz. [LICENSE](LICENSE) (İngilizce). Uygulamaya paketlenen kütüphaneler kendi lisanslarını korur; [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) dosyasında listelenir.

© 2026 Minata Entertainment, LLC
