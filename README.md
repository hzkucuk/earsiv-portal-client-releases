<p align="center"><img src="docs/simge.png" width="120" alt="Program simgesi: mavi çekmece"></p>

# e-Arşiv Portal Client

GİB e-Arşiv Portal'ında fatura kesen küçük işletmeler için Mac programı. Faturayı programda hazırlarsın, portala taslak olarak kaydedilir, SMS koduyla imzalarsın. Müşteri ve ürün kartları, cari hesap, tahsilat ve fatura arşivi aynı yerdedir.

> Bu depoda yalnız kurulum ve güncelleme dosyaları bulunur: [Releases](../../releases).
>
> Bu program GİB'in resmî uygulaması değildir. Portala senin kullanıcı kodun ve şifrenle, senin adına girer.

**İçindekiler:** [Neden?](#neden) · [Özellikler](#özellikler) · [Kurulum](#kurulum) · [İlk faturan](#ilk-faturan) · [Nasıl yapılır ve senaryolar](docs/KULLANIM.md) · [Verilerin nerede?](#verilerin-nerede) · [Neler yapamaz?](#neler-yapamaz) · [Destek](#destek)

![Yeni fatura ekranı: müşteri bilgileri, iki satır, iskonto ve ödenecek tutar](docs/resim/yeni-fatura.png)

*Resimlerdeki kayıtlar uydurmadır; kişi ve firma bilgileri ayrıca bulanıklaştırılmıştır.*

## Neden?

Portal faturayı keser. Müşteriyi tanımak, borcu takip etmek, belgeyi saklamak sana kalır. Program bunları ekler:

- **Bir kez yaz:** Müşteri ve ürün kartta durur, faturada birkaç harfle bulursun.
- **Kim ne kadar borçlu, bil:** İmzalı fatura borca, tahsilat alacağa yazılır; bakiye hazırdır.
- **Uzun aralığı tek seferde gör:** Portal bir seferde en çok 7 günlük liste verir; program aralığı haftalara bölüp sırayla sorar.
- **Belgeyi ararken vakit kaybetme:** **Arşivle**'ye basınca PDF ve zip, vergi numarası, yıl ve ay klasörüne iner.

## Özellikler

**Fatura**
- Satış, iade, tevkifat, tevkifat iade, istisna, özel matrah ve ihraç kayıtlı (701, 702) fatura
- Satır satır KDV (%1, %10, %20); iskonto oranı ve tutarı birbirini hesaplar
- Tutarlar portalın kendi hesap yöntemiyle bulunur
- Birden çok taslağı tek SMS koduyla imzalama
- Aynı müşteriye aynı gün aynı tutarda ikinci fatura kesilirken uyarı
- İptal ve itiraz talebi gönderme, gelen talebe cevap verme
- Tedarikçinin PDF'inden ya da fotoğrafından satır okuma, barkod, proforma

**Cari hesap**
- Müşteri bakiyesi, ekstre, açılış fişi
- Dekont ekleyerek tahsilat girişi; okunabilen dekonttan tutar, tarih ve müşteri önerisi
- Logolu ekstreyi yazdırma, PDF kaydetme, e-postayla gönderme

![Ekstre ekranı: fatura borca, havale alacağa yazılmış, bakiye hesaplanmış](docs/resim/ekstre.png)

**Arşiv ve güvenlik**
- İmzalı faturayı PDF ve zip olarak düzenli klasörlere indirme
- Şifreli kayıt, parolalı yedek, kendiliğinden ekran kilidi
- Portalı yormayan istek sınırları

**Kullanım**
- Üç görünüm (Kâğıt, Defter, Gece), klavye kısayolları, her alanda ipucu, arama yapılabilen yardım

## Kurulum

Gerekenler: macOS 12 ya da sonrası, Apple işlemcili (M serisi) Mac, e-Arşiv Portal kullanıcı kodu ve şifresi, portalda kayıtlı cep telefonu.

İndirip kuracağın kurulum programı hazırlanıyor. Kurulu programlar yeni sürümü kendisi bulur: ekranın üstünde çıkan şeritte **Güncelle**'ye bas.

## İlk faturan

1. Portal kullanıcı kodunu ve şifreni yaz.
2. Sol menüden **Yeni fatura**'yı aç, müşteriyi seç ya da VKN/TCKN yazıp **Getir**'e bas.
3. Ürünü, miktarı ve KDV hariç fiyatı gir. Sağ alttaki **Ödenecek** tutarını kontrol et.
4. **Portala kaydet**'e bas. Fatura portalda taslak olur.
5. **Kestiklerim**'de faturayı işaretle, **SMS ile imzala**'ya bas, gelen kodu yaz.

İmzalanana kadar resmî fatura sayılmaz. İmzalanan fatura düzeltilemez ve silinemez.

Ayrıntılı anlatım ve örnek senaryolar: [docs/KULLANIM.md](docs/KULLANIM.md)

## Verilerin nerede?

- Müşteri, ürün ve cari kayıtların yalnız senin Mac'inde, şifreli veritabanında durur. Bize gönderilmez.
- Portal ve e-posta şifrelerin macOS Anahtar Zinciri'ndedir.
- Program portala doğrudan bağlanır. E-postayı senin kendi posta hesabından gönderir. Yeni sürüm olup olmadığına GitHub'dan bakar.

## Neler yapamaz?

- Döviz cinsinden fatura, ÖTV, konaklama vergisi, yatırım teşvik, 703 ve 704 kodlu ihraç kayıtlı satış yoktur. Bunları portaldan kes.
- Bana kesilen faturaya iptal ya da itiraz talebi açılamaz, gelen talebe cevap verilebilir.
- Bana kesilen faturanın içini gösteremez, portal yalnız listesini verir.
- Windows, Linux ve telefon sürümü henüz yoktur.

Program mali müşavirlik hizmeti vermez. Fatura tipi, KDV oranı ve istisna için mali müşavirine danış.

## Destek

Programda **Yardım › Destek ve tavsiye** ya da hzkucuk@zaferbilgisayar.com. Ne yaptığını ve çıkan yazıyı ekle; şifreni ve müşteri bilgilerini yazma.
