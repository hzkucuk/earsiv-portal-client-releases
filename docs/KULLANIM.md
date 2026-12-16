# Nasıl yapılır ve senaryolar

Programdaki **Yardım** (F1) ekranının kısa hâlidir. Örneklerdeki kişi ve firmalar uydurmadır; resimlerde kişi ve firma bilgileri ayrıca bulanıklaştırılmıştır.

**Nasıl yapılır:** [Fatura kesme](#fatura-kesme) · [İskonto](#iskonto) · [İmza](#sms-ile-imza) · [İade](#iade-faturası) · [İptal talebi](#iptal-talebi) · [Tahsilat ve ekstre](#tahsilat-ve-ekstre) · [E-posta](#e-postayla-gönderme) · [Yedek](#yedek)
**Senaryolar:** [1](#1-tamirci-her-gün-birkaç-küçük-fatura) · [2](#2-toptancı-veresiye-çalışan-müşteriler) · [3](#3-temizlik-firması-tevkifatlı-fatura) · [4](#4-yanlış-fatura-imzalandı) · [5](#5-yeni-macbooka-geçiş)

## Nasıl yapılır

### Fatura kesme
1. **Yeni fatura**'yı aç. **Müşteri** kutusuna adından birkaç harf yaz, listeden seç. Yeni müşteride VKN ya da TCKN yaz, **Getir**'e bas.
2. Ürünü koduyla ya da adıyla bul. Miktarı ve KDV hariç fiyatı gir, **Enter** ile ilerle.
3. **Ödenecek** tutarını kontrol et, **Portala kaydet**'e bas.

Küsuru virgülle yaz (2,5). Taslağı düzeltmek için **Kestiklerim › Düzenle**, silmek için **Diğer › Sil**.

![Yeni fatura ekranı](resim/yeni-fatura.png)

Aynı müşteriye aynı tarihte aynı tutarda fatura varsa program kaydetmeden önce uyarır. Aynı satışsa **Vazgeç**, ayrı bir satışsa **Yine de kaydet**.

![Aynı fatura uyarısı](resim/ayni-fatura.png)

### İskonto
Her satırda **İskonto oranı** ve **İskonto tutarı** vardır. Birini yaz, öbürü hesaplanır. Son yazdığın esas alınır: fiyat ya da miktar değişirse o sabit kalır.

### SMS ile imza
1. **Kestiklerim**'de imzasız taslakları işaretle.
2. **SMS ile imzala › Kod gönder**. Kod 3 dakika geçerlidir.
3. Kodu yaz, **İmzala**'ya bas. Durumun **İmzalı** olduğunu gör.

Program sonucu doğrulayamadığını söylerse yeni kod isteme; önce listeyi yenile.

![Kestiklerim: imzasız taslak ve imzalı faturalar](resim/kestiklerim.png)

### İade faturası
Aldığın malı satıcıya geri gönderirken kesersin. Tipi **İade** yap, satıcının sana kestiği faturanın numarasını ve tarihini yaz, yalnız geri giden malları gir. Fiyat ve KDV oranı alış faturasındakiyle aynı olsun.

### İptal talebi
**Kestiklerim**'de imzalı faturanın satırında **Diğer › İptal talebi…**. Gerekçeyi yaz, uyarıyı onayla, gönder. Talep göndermek faturayı iptal etmez, karşı tarafın kabulü gerekir. Süresi 8 gündür ve faturanın alıcıya iletildiği gün başlar (GİB iptal/itiraz kılavuzu, Ocak 2025). Talep geri çekilemez; önce mali müşavirine sor.

### Tahsilat ve ekstre
1. **Cari hesaplar › Faturaları portaldan al** ile imzalı faturaları borca yaz.
2. Para gelince **Tahsilat gir**. Dekontu pencereye sürükle, önerilen bilgileri kontrol et, kaydet.
3. Müşterinin **Ekstre**'sini aç, tarih aralığını seç, **Paylaş**'a bas.

![Cari hesaplar: müşteri bakiyeleri](resim/cari-hesaplar.png)

![Ekstre](resim/ekstre.png)

Programdan önceki bakiyeyi **Açılış fişi** ile yaz.

### E-postayla gönderme
**Ayarlar › E-posta ayarları**'na kendi posta hesabını gir. Gmail için normal şifre değil uygulama şifresi gerekir. Yalnız imzalı fatura gönderilir.

### Yedek
**Ayarlar › Yedek al**'a en az 8 karakterlik parola yaz. Dosyayı başka bir diske de kopyala. Parolayı unutursan yedek açılamaz. Arşiv klasöründeki fatura dosyaları yedekte değildir, onu ayrıca kopyala.

## Senaryolar

### 1. Tamirci: her gün birkaç küçük fatura
Ahmet Usta günde beş altı fatura kesiyor, müşterilerinin çoğu aynı.
- Sık kullandığı parça ve işçilik için ürün kartı açar; faturada kodunu yazınca fiyat ve KDV gelir.
- Gün içinde faturaları taslak olarak kaydeder.
- Akşam **Kestiklerim**'de hepsini işaretleyip tek SMS koduyla imzalar.

Fatura, malın teslimi ya da işin yapılmasından itibaren en geç 7 gün içinde düzenlenir (VUK 231/5). Taslak fatura sayılmaz, bekletme.

### 2. Toptancı: veresiye çalışan müşteriler
Deniz Gıda müşterilerine ay boyu mal veriyor, ödemeler parça parça geliyor.
- Başlangıçta her müşterinin eski bakiyesini **Açılış fişi** ile yazar.
- Havale geldikçe dekontu sürükleyip tahsilat girer; dekont harekete ekli kalır.
- Ay sonunda ekstreyi logosuyla e-postalar. Müşteri "ben bunu ödedim" derse dekont elinin altındadır.

### 3. Temizlik firması: tevkifatlı fatura
Pırıl Temizlik bir kuruma hizmet veriyor, KDV'nin bir kısmını alıcı yatıracak.
- Tipi **Tevkifat** yapar, satırda işe uyan kodu seçer.
- Sağ altta **Tevkif edilen KDV**'yi ve düşülmüş **Ödenecek** tutarını görür.

Tevkifatın uygulanıp uygulanmayacağı işe, alıcıya ve o yılın alt sınırına bağlıdır. İlk faturadan önce mali müşavirine sor.

### 4. Yanlış fatura imzalandı
Tutar yanlış yazılmış, fatura da imzalanmış.
- İmzalı fatura düzeltilemez. Vakit geçirmeden mali müşavirine danışır.
- Uygunsa **Diğer › İptal talebi…** ile talep açar, alıcıyı arayıp kabul etmesini ister.
- Durum **İptal: kabul edildi** olunca doğru faturayı keser. Fatura cariye yazıldıysa **Cariden çıkar**'a basar.

### 5. Yeni MacBook'a geçiş
- Eski Mac'te **Yedek al**, yedek dosyasını ve arşiv klasörünü harici diske kopyala.
- Yeni Mac'te programı kur, portal bilgilerini gir.
- **Ayarlar › Yedekten geri yükle** ile yedeği aç. E-posta şifresini ve arşiv klasörünü yeniden seç; bunlar yedekte yoktur.
