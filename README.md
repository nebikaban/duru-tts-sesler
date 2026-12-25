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
  Siz basmadan hiçbir şey indirilmez ya da kurulmaz. Eski sürümler bu alanları görmezden gelir.
- Duru TTS'in kendisi (DMG) de bu deponun Sürümler bölümündedir (ör. `duru-tts-2.1`). Kaynak kodu burada yoktur.

# Duru TTS'i kurmak

DMG'yi Sürümler bölümünden indirin (en son: <https://github.com/nebikaban/duru-tts-sesler/releases/latest>). Kurmadan önce
VoiceOver sesini başka bir sese alın (rotordan); Duru TTS'i Uygulamalar klasörüne kopyalayıp oradan açın.

## İlk açılış: macOS Duru TTS'i engellerse

Duru TTS Apple'a ücretli geliştirici hesabıyla onaylatılmadığı için (ad hoc imzalı) macOS ilk açılışta şu uyarıyı gösterebilir:
**"“Duru TTS.app” Açılmadı. Apple, “Duru TTS.app” öğesinin Mac’inize zarar verebilecek veya gizliliğinizi ihlal edebilecek bir kötü amaçlı yazılım içermediğini doğrulayamadı."**
Düğmeler yalnız **"Çöp Sepeti’ne Taşı"** ve **"Bitti"**dir. "Çöp Sepeti’ne Taşı"ya basmayın; **"Bitti"**ye basın. Finder'da sağ tıklayıp (VoiceOver'da VO-Shift-M) "Aç" demek macOS 15'ten beri işe yaramaz; aynı uyarı gelir.

Bunu yalnız bir kez yaparsınız: 2.1'den sonraki sürümleri Duru TTS "İndir ve Kur" ile kendisi kurar ve onları macOS engellemez.

### Yol 1 (önerilen): Terminal'de tek satır

Her zaman çalışır, parola istemez. Yalnız Duru TTS'ten "internetten indirildi" işaretini kaldırır; başka hiçbir ayarı değiştirmez.

```
xattr -dr com.apple.quarantine "/Applications/Duru TTS.app"
```

1. Önce Duru TTS'i Uygulamalar klasörüne kopyalayın (DMG'de Duru TTS'i seçip Command-C, Shift-Command-A ile Uygulamalar, Command-V; soru gelirse "Değiştir").
2. Satırı kopyalayın. GitHub'da: VoiceOver ile yukarıdaki kod kutusuna gidin ve kutunun hemen yanındaki "Kopyala" (Copy) düğmesine basın. DMG'deki Beni Oku'da: satıra gidin, Command-Sol ok, Shift-Command-Sağ ok, Command-C.
3. Terminal'i açın: Command-Boşluk, "Terminal" yazın, Return.
4. Command-V, sonra Return. Terminal hiçbir şey yazmazsa iş tamamdır.
5. Terminal'den çıkın (Command-Q) ve Duru TTS'i Uygulamalar'dan normal biçimde açın.

### Yol 2: "Yine de Aç"

Bu düğme yalnız en son engellenen öğe için görünür; arada başka indirilmiş bir şey açarsanız ya da Duru TTS'i disk görüntüsünün içinden açtıysanız kaybolabilir.

1. Duru TTS'i **Uygulamalar klasöründen** açın (DMG'nin içinden değil). Uyarı gelince **Bitti**.
2. Apple menüsü > Sistem Ayarları… > soldaki listede **Gizlilik ve Güvenlik**.
3. Sağdaki sayfa uzundur; aradığınız yer en alta yakındır. VoiceOver'da **VO-Command-H** ile **"Güvenlik"** başlığına gidin. Altında önce "Şuradan uygulamalara izin ver" açılır menüsü, hemen ardından **"“Duru TTS.app”, Mac’inizi korumak için engellendi."** metni ve **"Yine de Aç"** düğmesi gelir.
4. **Yine de Aç**, istenirse parola ya da Touch ID. Duru TTS'i yeniden açın; macOS bir kez daha sorarsa yine **Yine de Aç**.

"Güvenlik" başlığının altında Duru TTS'i anan satır yoksa 1. adımı yineleyin ya da Yol 1'i kullanın.
