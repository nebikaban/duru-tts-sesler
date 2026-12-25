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
  güncelleme denetiminde (açılışta günde en çok bir kez ya da Duru TTS > Güncellemeleri Denetle…) bu dosyayı okur;
  kendiliğinden bir şey indirmez ya da kurmaz.
