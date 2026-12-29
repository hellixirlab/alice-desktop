<p align="center">
  <a href="https://apps.microsoft.com/detail/9n9ndf0hj9q3"><strong>Microsoft Store’dan ücretsiz indir</strong></a> &nbsp; · &nbsp;
  <a href="https://hellixir.com/lab/alice-desktop">İlk kullanım rehberi</a> &nbsp; · &nbsp;
  <a href="README.en.md">English</a>
</p>

<a href="https://apps.microsoft.com/detail/9n9ndf0hj9q3">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/open-tr.webp">
    <img width="1040" src="images/notch-tr.webp" alt="Alice Desktop Windows betası. Ekranın üst kenarındaki iki göz, imleç yaklaşınca saatli bir çentiğe dönüşüyor. Tıklayınca son sohbet ve sıradaki hatırlatma açılıyor.">
  </picture>
</a>

# Alice Desktop ile tanış

**Alice Desktop, Windows’ta ekranının üst kenarına yerleşen bir yapay zekâ asistanı.** Çentik kapalıyken yalnızca bir çift göz görürsün. İmleci üzerine getirince çentik genişler. Tıkladığında Alice açılır. Bir soru sorabilir, son konuşmana dönebilir ya da sıradaki görevine bakabilirsin.

Bu çentiğe **Ada** adını verdim. Yukarıdaki örnekte son sohbetim, bir kayıttaki dip sesini nasıl azaltabileceğimle ilgili. Akşam 18.30’da mikrofonu tekrar deneyeceğim. Aradan birkaç saat ve onlarca pencere geçse de ikisini aynı yerde bulabiliyorum.

## İki dakikada ilk deneme

1. [Alice’i kur](https://apps.microsoft.com/detail/9n9ndf0hj9q3). Açılış rehberinde **Sonra**’yı seç. Bu deneme için yapay zekâ hesabı gerekmiyor.
2. Ada’daki dişliye tıkla. **Ayarlar → Görevler** bölümüne `2 dakika sonra mola vermeyi hatırlat` yaz.
3. **Planı önizle** ile saati kontrol et, **Planla**’ya bas ve Alice’i açık bırak. İki dakika sonra ekranın üstüne bak.

![Çentikten açılan bir başka hatırlatma. Alice mikrofonu tekrar denemeyi ve ilk heceyi kontrol etmeyi hatırlatıyor.](images/notify-tr.webp)

**Nerede kaldığını da hatırla.** Diyelim ki bir kaydın ilk hecesi kesiliyor. **Hafıza**’da “Mikrofonu dene” diye bir not oluştur ve **Takibe al** ile bir saat seç. Sonradan nota “İlk heceyi kontrol et” diye ekle. Vakti geldiğinde Alice sana notun güncel hâlini gösterir. Bildirimi kaçırdıysan **Sen yokken** satırına bak.

**Bir dosya mı bekliyorsun?** Klasör takibini aç. Alice belirlediğin aralıklarla bilgisayarındaki klasörü kontrol eder ve değişiklikleri haber verir.

## Ekranında gördüğünü sor

Ses dosyasını açarken uzun bir hata mesajı çıktı. **Sohbet**’te ataşın yanındaki çerçeve simgesine tıkla, uyarının olduğu alanı seç ve “Bu hata ne demek? Önce neyi kontrol edeyim?” diye sor.

![Sakura görünümündeki Alice, ekranın üstünden açılan Sohbet sekmesinde. Seçilen ekran görüntüsü ve soru ChatGPT’ye gönderilmeyi bekliyor.](images/ask-tr.webp)

Soruyu göndermeden önce görüntüdeki özel bilgileri kontrol et. Gönderdiğinde seçtiğin model soruyu ve ekini birlikte işler. Aynı yerden bir dosya ekleyip mikrofonunun kullanım kılavuzunda giriş ayarının hangi sayfada olduğunu da sorabilirsin.

## Bugün hangi Alice?

[![Uygulamadaki beş görünüm yan yana. Sakura, Obsidyen, Buz IV, Güneş ve Ametist.](images/looks.webp)](images/appearance.webp)

**15 görünüm** arasından birini seç ya da her gün farklı bir Alice’le karşılaş. Çentiği açıp üç boyutlu Alice’i fareyle masaüstüne sürükleyebilirsin. Çentik kapalıyken gözlerin yerine saat veya tarih de gösterebilirsin.

[Windows’ta çentiğin ve görünüm galerisinin tam ekran görüntüsü](images/appearance.webp)

## Hangi yapay zekâyı kullanabilirim?

| Elindeki seçenek | Alice’te nasıl kullanırsın? |
| --- | --- |
| **ChatGPT ve Claude** | Rehber, ChatGPT için Codex CLI aracını, Claude için Claude Code’u bulmana ve kendi hesabınla giriş yapmana yardımcı olur. |
| **Gemini** | **Ayarlar → Sağlayıcılar** üzerinden bağlantını kur. |
| **Bilgisayarındaki modeller** | Ollama veya LM Studio’da çalıştırdığın desteklenen bir modeli bağla. |
| **Hesap bağlamadan** | Hatırlatmalar, klasör takibi ve kendi notlarınla başlayabilirsin. |

Alice’i ücretsiz indirebilirsin. Kullanabileceğin özellikler seçtiğin modele ve araca bağlı. Kullandığın hizmetin ücretleri ve kullanım sınırları geçerli. API anahtarıyla yaptığın istekler ayrıca ücretlendirilebilir.

## Kod yazarken de gözünün önünde

Uygulamayı her açtığında koyu tema kayboluyor. **Kod** sekmesinde proje klasörünü seçip Claude Code veya Codex’ten önce sorunun kaynağını bulmasını iste. Başka bir pencereye geçince çentikten işin durumunu takip edebilirsin.

![Obsidyen görünümündeki Alice’in Kod sekmesinde Claude Code ve tema klasörü seçili. Dosyaları değiştirmeden hatayı araştırmasını istiyorum.](images/dev-tr.webp)

Daha büyük bir iş için **Ekip**’i aç. Örneğin tek bir istekle başlayabilirsin.

> Tercihler ekranına açık ve koyu tema ekle. Uygulamayı kapatıp açtığımda seçtiğim tema korunsun. Bunu doğrulayan bir test de yaz.

Planı incele, her role bir model seç ve tur sınırını belirle. Hazır olduğunda **Başlat**’a bas. İlerlemeyi bilgisayarında 30 gün saklamayı seçersen geri döndüğünde Alice değişen dosyaları gösterir.

<details>
<summary><strong>Örnek projenin planını, kaldığın yere dönüşü ve sonuç raporunu gör</strong></summary>

| Planı incele | Değişikliklere bak | Sonucu kontrol et |
| --- | --- | --- |
| [![Plan ve model seçimleri](images/plan.png)](images/plan.png) | [![Değişen dosya için onay](images/resume.png)](images/resume.png) | [![Test sonuçları ve proje raporu](images/report.png)](images/report.png) |

Görselleri tıklayarak büyütebilirsin. Plan hazırlanırken de model kullanım hakkın harcanabilir. Kodlama araçları izinleri dâhilinde proje dosyalarını okuyup değiştirebilir. Testleri yalnızca güvendiğin projelerde çalıştır.

</details>

## Sık sorulanlar

**Hangi bilgisayarlarda çalışır?**

Microsoft Store’daki Windows beta paketi x64 bilgisayarlar için. En az Windows 10 sürüm 2004 (derleme 19041) gerekiyor. Windows 11 x64 de destekleniyor. Ekranında fiziksel çentik olması gerekmiyor.

**Çentik tarayıcı sekmemin üzerine gelirse?**

Altta bir pencere varken kapalı veya küçük Ada soluklaşır. Hemen tıklarsan alttaki sekmeye ulaşırsın. İmleci bir an bekletirsen Alice geri gelir.

**Verilerim nerede işleniyor?**

Hatırlatmalar ve klasör takibi bilgisayarında çalışır. Sohbette mesajların, eklerin ve ilgili hafıza notların seçtiğin hizmete iletilebilir. [Gizlilik politikasını oku.](https://hellixir.com/alice/gizlilik)

**Kurulum ve güncellemeler nereden geliyor?**

[Microsoft Store](https://apps.microsoft.com/detail/9n9ndf0hj9q3) üzerinden. Bu depo tanıtım ve ekran görüntüleri içindir. Uygulamanın kaynak kodu kapalıdır. Alice’i kaldırmadan önce bağladığın kodlama araçlarını **Ayarlar → Ajanlar** bölümünden ayır.

## Peki masadan kalkınca?

Akşam evdeki Alice robotunun yanına gidip “Alice, mikrofonu neden tekrar deneyecektik?” diye sorduğunu düşün. “İlk hece kesiliyordu” diyebilmesi için bilgisayarında paylaşmayı seçtiğin tek bir not yeterli olsa nasıl olurdu?

**AliceOS** ile denemek istediğim fikir bu. Cihazlar arasında devam etme özelliği henüz Windows betasında yok.

---

[**Microsoft Store’dan indir**](https://apps.microsoft.com/detail/9n9ndf0hj9q3) &nbsp; · &nbsp; [Hellixir Lab’da ayrıntılı tanıtım](https://hellixir.com/lab/alice-desktop) &nbsp; · &nbsp; [Geri bildirim](https://hellixir.com/lab/iletisim)

<sub>Mustafa Yalçın · Hellixir. Çentik kayıtlarında Alice’in arayüzünü örnek verilerle bir ekran maketi üzerinde gösterdim. Görünüm galerisi Windows betasından, Ekip panoları bir deneme projesinden.</sub>
