# Posta Takvimi bilgi deposu

Uygulama bu depodaki `bilgi.json` dosyasını günde birkaç kez kontrol eder. Burada yaptığın değişiklik telefonlara kendiliğinden gider.

## Kurulum (bir kez)
1. github.com'da `aygulmm` hesabınla giriş yap.
2. **New repository** de, adını `posta-takvimi-veri` yaz, **Public** seç, oluştur. Uygulamanın okuyabilmesi için herkese açık olmalı; buraya kişisel bilgi veya imza anahtarı koyma.
3. **uploading an existing file** bağlantısına tıkla ve bu klasörün içindekileri sürükle. `.github` klasörü gizli görünebilir, onu da yükle.
4. **Settings > Actions > General > Workflow permissions** bölümünde **Read and write permissions** seç.
5. **Actions** sekmesinde "Kaynakları izle"yi aç ve **Run workflow** ile bir kez çalıştır.
6. Bu kadar. Uygulama 2.1.0 bu depoya hazır bağlı gelir. Kontrol: Ayarlar > Bilgi ve yedek > Şimdi kontrol et.

## Bilgi değiştirme
`bilgi.json` dosyasını aç, kalem simgesine dokun, düzenle, **rev değerini 1 artır**, **Commit changes** de. Actions sekmesinde yeşil işaret çıkarsa tamamdır. Kırmızıysa içine gir, neyin hatalı olduğu Türkçe yazar.

| Alan | Ne işe yarar |
|---|---|
| `duyurular` | Yeni duyuru: `{"id":"benzersiz","tarih":"2027-01-05","baslik":"…","metin":"…"}` |
| `ozel` | Ek özel gün: `{"gun":"2027-04-10","baslik":"…","tur":"itfaiye","sahne":"arac"}` |
| `teskilat` | Şube, bölge, grup ve istasyon ağacı |
| `iletisim` | İstasyon: `[ilçe, adres, telefon]` |
| `dini` | Hicrî yıla göre: muharrem, aşure, mevlid, recep, miraç, berat, ramazan, kadir, ramazan bayramı, kurban bayramı |
| `diniKesinYil` | Diyanet takvimiyle kesinleşen son yıl. Sonrası uygulamada "tahminî" görünür |
| `surum` | Yeni APK çıkınca `kod`, `ad` ve `url` değerlerini güncelle |

## Yeni sürüm yayımlama
**Releases > Draft a new release** ile APK'yı yükle, sonra `bilgi.json` içindeki `surum` alanını ve `rev` değerini artır.

## Kaynak izleme
Her sabah resmî sayfalar kontrol edilir. Metin değişirse **Issues** bölümüne farkı gösteren bir kayıt açılır ve e-posta gelir. Bilgi kendiliğinden değişmez, sen onaylayıp düzenlersin. Bir sayfa 7 gün okunamazsa o da bildirilir. Adresler `araclar/kaynaklar.json` dosyasındadır.
