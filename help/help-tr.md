# City Poster Studio — şehir haritası posteri

Bu Windows uygulaması, bir şehri duvara asabileceğiniz bir sokak haritası posterine dönüştürür. Gerçek sokak, su, park ve demiryolu verileriyle çizer: sokaklar sınıflara göre derecelendirilir, su ve parklar renklenir, kâğıtta şehrin adı, ülkesi ve koordinatları yazılır. On altı özenle ayarlanmış şablon, aynı sokaklara on altı farklı hava verir — İskandinav minimalizminden mavi-beyaz porselene, mürekkepten neon geceye. Göz atmak, önizlemek ve ayarlamak ücretsizdir; dışa aktarma aylık abonelik gerektirir ve istediğiniz zaman iptal edilebilir. Posterler kendi bilgisayarınızda oluşturulur.

## Hızlı başlangıç

1. **Şehir arayın**: bir ad yazın (ör. Shanghai, Paris) ve sonuçlardan birini seçin. Çevrimdışı gazetteer yaklaşık 34.000 şehir içerir ve Çince adları ile takma adları da kabul eder.
2. **Stil seçin**: porselen, vintage, suluboya, ilkbahar sakurası, kış karı, yılbaşı kırmızısı ve daha fazlası — tek tık yeterli, poster modu sonucu her an gösterir.
3. **Çerçeveleyin**: harita modunda sürükleyip yakınlaştırarak çizmek istediğiniz birkaç sokağı kapsayın; 「Aralığı ayarla」kaydırıcısı yer yüzeyi genişliğini ince ayarlar.
4. **Dışa aktarın**: PNG / PDF / SVG, hepsi baskı kalitesinde. Abonelik olmadan PNG filigran taşır; abonelikle yüksek çözünürlüklü görüntüler ve filigransız vektör dosyaları alırsınız.

## Harita modu ve poster modu

Harita modu yeri bulmak ve aralığı belirlemek içindir: normal bir haritada olduğu gibi kaydırın ve yakınlaştırın. Poster modu bitmiş sonucu gösterir — kâğıt oranı, renkler ve metin anında güncellenir. Herhangi bir moddaki değişiklik posterde hemen görünür ve modlar arasında geçiş durumu korur.

Başlık çubuğunun solundaki oklar tarayıcıdaki geri/ileri düğmeleri gibi çalışır: **Alt+←** ve **Alt+→**, ayrıca fare yan tuşları. Yeniden açılan bir sayfa, bıraktığınız andaki durumunu korur.

## Stil şablonları

On altı şablonun her biri kendi paleti, katmanları ve çerçevesiyle gelir: İskandinav minimalizmi, siyah-altın, gece mavisi (ücretsiz); plan çizimi, vintage, suluboya, anı pembesi, mürekkep, yılbaşı kırmızısı, mavi-beyaz porselen, neon gece, Morandi, kış karı, ilkbahar sakurası, zinobar-altın, Bauhaus (abonelikle açılır).

Şablon çizgi kalınlıklarını ve renklerini, su ile yeşilin tonlarını ve çerçeveyi belirler. Katman panelinde yapılan bireysel renk değişiklikleri şablonun varsayılanlarını geçersiz kılar. Şablon değiştirmek seçtiğiniz yeri ve aralığı kaybettirmez.

## Kâğıt boyutları

| Kâğıt | mm | Kâğıt | mm |
| --- | --- | --- | --- |
| A4 | 210×297 | A1 | 594×841 |
| A3 | 297×420 | A0 | 841×1189 |
| A2 | 420×594 | 50×70 | 500×700 |

50–2000 mm arasında özel boyutlar da mümkündür. Kâğıt, posterin en-boy oranını ve PDF'in fiziksel boyutunu belirler; PNG dışa aktarımları 1500 veya 3000 piksel genişliğindedir. Küçük kâğıt ve geniş aralık çok yoğun çizgiler verir — karar vermeden önce poster önizlemesine bakın.

## Ölçek ve yer yüzeyi aralığı

Ölçek = kâğıt genişliği ÷ yer yüzeyi genişliği. 21 km'yi kapsayan bir A2 yaklaşık 1:50.000 ölçeğinde basılır; 1:500'de aynı A2 yalnızca 210 m'yi kapsar ve sokaklar çok daha kalın görünür. Uygulamadaki en küçük aralık 1 km'dir.

Yani ölçek, yazılacak bir sayı değil; seçtiğiniz aralıktan ve kâğıttan doğar. Bütün bir şehir için aralığı genişletin, birkaç sokağın dokusunu çizmek için daraltın. Karolar z12–z14 verilerinden çizilir; daha fazla yakınlaştırmak haritada olmayan ayrıntıyı üretmez.

## Katmanlar ve renkler

Arka plan, su, yeşil alanlar, binalar, demiryolları ve her sokak sınıfı ayrı ayrı renklendirilebilir ve gösterilip gizlenebilir; çizgi kalınlığı ölçeği bütün sokakları birlikte ayarlar. Sık kullanılan ayarlar: daha temiz bir sayfa için binaları gizlemek, ritmi güçlendirmek için sadece ana yolları bırakmak veya su rengini kâğıt tonundan uzaklaştırmak.

## Başlık ve metin

Başlık, alt başlık, koordinatlar ve tarih metni düzenlenebilir. Şehir ve ülke adları varsayılan olarak arama sonucundan, koordinatlar seçilen alanın merkezinden gelir. Özel metin yalnızca tipografiyi değiştirir, haritayı asla değiştirmez.

## Abonelik ve filigran

Aboneliğe kadar poster önizlemesi karo desenli filigran taşır ve dosya dışa aktarma (1500/3000 px PNG ve vektör PDF) kilitlidir; abonelik filigranı kaldırır ve dışa aktarmayı açar. Şehir aramak, haritayı görmek, aralığı çerçevelemek, şablonları değiştirmek ve katmanları ayarlamak her zaman ücretsizdir — abonelik yalnızca önizleme filigranını ve dışa aktarmayı etkiler. Abonelik Microsoft Store üzerinden yönetilir; uygulama kendi hesabını veya şifresini saklamaz.

## Sık sorulan sorular

**Şehir bulunamadı mı?** Yer adı verisi GeoNames'ten gelir — İngilizce veya romanize adı deneyin. Çok küçük kasabalar yaklaşık 34.000 kayıt arasında olmayabilir.

**PDF kâğıtla uyuşmuyor mu?** PDF seçilen kâğıdın fiziksel boyutunda üretilir. «Gerçek boyut / %100» ile yazdırın, «Sayfaya sığdır» ile değil.

**Renk değişikliği uygulanmadı mı?** Yeniden eşitlemek için bir kez stil değiştirin — şablon değişimi posteri mevcut katman ayarlarıyla yeniden çizer.

## Veri kaynakları ve teşekkürler

Sokaklar, su ve yeşil alanlar **OpenStreetMap** katkıda bulunanlarından gelir ve **OpenFreeMap** karo servisiyle sunulur; şehir adları ve koordinatlar çevrimdışı **GeoNames** gazetteer'ından (CC BY 4.0) alınır. Uygulamayı kullanırken ihtiyaç halinde az sayıda herkese açık karo indirilir ve yerel önbelleğe kaydedilir; boyut sınırı vardır ve hiçbir şey yüklenmez. Uygulamanın kendisi veri toplamaz, hesabı ve telemetrisi yoktur.

Yardıma mı ihtiyacınız var? **gaqo@outlook.com** adresine yazın.
