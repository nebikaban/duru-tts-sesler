# Duru TTS ek ses paketleri

Bu depo, macOS için Türkçe metin okuma uygulaması **Duru TTS**'in isteğe bağlı ek ses paketlerini dağıtır. Paketleri Duru TTS
kendisi indirir: Ayarlar > Ek sesler. Elle indirmeniz gerekmez.

## Ayşe ve Zeynep (yapay zekâ)

- **Ayşe** ve **Zeynep**, yapay zekâyla üretilen seslerdir; gerçek bir kişinin sesi değildir.
- Kaynak: **Seslen TTS**, Mehmet Veysel Delibaş — <https://huggingface.co/seslen-tr/seslen-tts>
- Lisans: **CC BY-SA 4.0** (tam metin: [LICENSE](LICENSE); <https://creativecommons.org/licenses/by-sa/4.0/deed.tr>)
- Değişiklik: Model ağırlıkları değiştirilmeden Apple Core ML'ye çevrildi. Stiller ikili biçime çevrildi ve doğal hız
  değerleri eklendi. Okunuş verisi (turkce_vurgu, MIT; Vikisözlük, CC BY-SA 4.0) pakettedir. Ayrıntılar paketin içindeki
  `ATIF.txt` dosyasında.
- Bu paketler de CC BY-SA 4.0 ile dağıtılır.

Seslen TTS'in kullanım koşulları geçerlidir: seslerin yapay zekâ sesi olduğu belirtilmeli; gerçek kişileri taklit etmek,
dolandırıcılık ve dezenformasyon için kullanmak yasaktır.

## Dosyalar

- `sesler.json`: paket kataloğu (ad, görünen ad, sürüm, indirme adresi, boyut, SHA-256, gereken en düşük Duru TTS sürümü).
- Paketler, bu deponun **Sürümler (Releases)** bölümünde zip dosyası olarak durur.
- `surum.json`: Duru TTS'in en son sürümü, kısa yayın notu, indirme sayfası ve gereken en düşük macOS sürümü. Duru TTS
  güncelleme denetiminde (açılışta günde en çok bir kez ya da Duru TTS > Güncellemeleri Denetle…) bu dosyayı okur.
  2.1'den beri isteğe bağlı `dmg_adresi`, `dmg_boyut` ve `dmg_sha256` alanları da var: üçü de varsa güncelleme penceresinde
  "İndir ve Kur" görünür; Duru TTS DMG'yi indirir, boyutunu, SHA-256 özetini ve imzasını doğrular, onayınızla kurar.
  2.2'den beri yalnız Duru TTS geliştiricisinin Developer ID imzasını (Ekip Kimliği T7293M54CB) taşıyan sürümü kurar.
  Siz basmadan hiçbir şey indirilmez ya da kurulmaz. Eski sürümler bu alanları görmezden gelir.
- Duru TTS'in kendisi (DMG) de bu deponun Sürümler bölümündedir (ör. `duru-tts-2.2.2`). Kaynak kodu burada yoktur.

# Duru TTS'i kurmak

DMG'yi Sürümler bölümünden indirin (en son: <https://github.com/nebikaban/duru-tts-sesler/releases/latest>). Kurmadan önce
VoiceOver sesini başka bir sese alın (rotordan); Duru TTS'i Uygulamalar klasörüne kopyalayın (DMG'de Duru TTS'i seçip
Command-C, Shift-Command-A ile Uygulamalar, Command-V; soru gelirse "Değiştir") ve oradan açın.

## İlk açılış

Duru TTS 2.2.1'den beri Apple onaylıdır (2.2'yi Finder ile kopyalayınca "hasar görmüş" deniyordu; 2.2.2'yi kullanın) (Developer ID ile imzalı ve Apple tarafından onaylı). İlk açılışta macOS "internetten
indirildi" diye sorarsa **Aç**'a basın. Terminal komutu ya da "Yine de Aç" gerekmez. Bunu yalnız bir kez görürsünüz; sonraki
sürümleri Duru TTS "İndir ve Kur" ile kendisi kurar.

## 2.1 ya da daha eski bir sürümden 2.2'ye geçerken (bir kez)

Güncelleme: Duru TTS > Güncellemeleri Denetle… > "İndir ve Kur" (2.1) ya da DMG'den elle kurulum. 2.2 ilk Apple imzalı sürüm
olduğu için, kurulumdan hemen sonra macOS iki kez sorar:
**"“Duru TTS: Ema”, önceden açılmış sürümlerinden farklı. Onu açmak istediğinizden emin misiniz?"** ve aynısı
**"“Duru TTS: Ayşe ve Zeynep”"** için. Düğmeler **Açma** ve **Yine de Aç**. İkisinde de **Yine de Aç**'a basın: seslerin eski
sürümden kalan kendi verilerini kullanmasına izin verir ve yalnız bir kez sorulur. Yanıtlanana kadar Ema, Ayşe ve Zeynep
konuşmaz; bu yüzden güncellemeden önce VoiceOver sesini rotordan başka bir sese (örneğin Yelda) alın. İlk kez kuranlara bu
soru gelmez.
