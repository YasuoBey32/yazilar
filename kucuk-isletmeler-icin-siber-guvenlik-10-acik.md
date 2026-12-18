# Küçük İşletmeler İçin Siber Güvenlik: Esnafın En Sık Gözden Kaçırdığı 10 Açık

Afyon'da küçük işletmelere web sitesi ve uygulama geliştiriyorum. Bu işi yaparken bir şeyi çok net gördüm: esnafın çoğu "Bizden ne çalacaklar ki?" diye düşünüyor. Oysa saldırganlar için küçük işletme kolay hedef demek. Büyük şirketlerin güvenlik ekibi var; mahalledeki kuaförün, kafenin, emlakçının yok.

Bu yazıda sahada en sık karşılaştığım 10 açığı ve her birinin basit çözümünü yazdım. Hiçbiri pahalı değil, çoğu bir öğleden sonra hallolur.

## 1. Modem şifresi hâlâ fabrika ayarında

Modemin altındaki etikette yazan yönetici şifresi değiştirilmemişse, ağa giren herkes modem ayarlarına da girebilir.
**Çözüm:** Yönetici paneli şifresini değiştirin, WPS'i kapatın, Wi-Fi'ı WPA2/WPA3 yapın.

## 2. Müşteri Wi-Fi'ı ile kasa aynı ağda

Kafede müşterinin bağlandığı ağ ile POS cihazının, kameranın, muhasebe bilgisayarının ağı aynıysa, müşteri ağındaki biri diğer cihazları görebilir.
**Çözüm:** Modemlerin çoğunda "Misafir Ağı" özelliği var. Müşterileri oraya alın.

## 3. Kamera kaydedicisi internete açık

DVR/NVR cihazları çoğu zaman varsayılan şifreyle ve dışarıdan erişilebilir halde kuruluyor.
**Çözüm:** Varsayılan şifreyi değiştirin, uzaktan erişimi sadece üreticinin güvenli uygulaması üzerinden yapın, cihazın yazılımını güncelleyin.

## 4. Herkes aynı şifreyi kullanıyor

Instagram, e-posta, e-fatura, banka... hepsinde aynı şifre. Biri sızarsa hepsi düşer.
**Çözüm:** Bir şifre yöneticisi kullanın ve her hesaba ayrı şifre verin.

## 5. İki adımlı doğrulama kapalı

İşletme Instagram hesabı ya da Google hesabı çalınınca müşteriye ulaşmanın tek yolu gidiyor.
**Çözüm:** E-posta, sosyal medya ve banka hesaplarında iki adımlı doğrulamayı açın. SMS yerine mümkünse doğrulama uygulaması kullanın.

## 6. Web sitesi yıllardır güncellenmedi

Eski bir WordPress, eski eklentiler, terk edilmiş bir tema... Otomatik tarayıcılar bunları dakikalar içinde bulur.
**Çözüm:** Çekirdek ve eklenti güncellemelerini açın, kullanılmayan eklentileri silin, yönetici panelinin adresini ve şifresini güçlendirin.

## 7. Yedek yok (ya da var ama aynı bilgisayarda)

Fidye yazılımı bulaştığında yedek aynı diskteyse o da şifrelenir.
**Çözüm:** 3-2-1 kuralı: 3 kopya, 2 farklı ortam, 1 tanesi işletme dışında (bulut ya da harici disk).

## 8. "Acil ödeme" mesajlarına inanılıyor

"Tedarikçinizim, IBAN'ımız değişti" diye gelen bir e-posta ya da WhatsApp mesajı, sahte fatura dolandırıcılığının klasik başlangıcıdır.
**Çözüm:** Hesap bilgisi değişikliğini her zaman daha önce kullandığınız bir telefon numarasından arayarak teyit edin.

## 9. Müşteri verisi rastgele yerlerde

Müşteri telefonları, adresleri, kimlik fotokopileri WhatsApp galerisinde ya da masaüstündeki Excel'de duruyor. Bu hem güvenlik hem KVKK açısından risk.
**Çözüm:** Kişisel veriyi tek yerde toplayın, erişimi sınırlayın, gerekmeyeni silin.

## 10. Çalışan ayrıldı, hesap açık kaldı

Eski çalışanın e-posta ya da panel erişimi kapatılmamışsa kapı açık kalmış demektir.
**Çözüm:** Basit bir liste tutun: kimde hangi hesap var? Ayrılan kişinin erişimini aynı gün kapatın.

## Sonuç

Siber güvenlik büyük şirketlerin lüksü değil. Küçük bir işletme için bir saldırı, birkaç günlük iş kaybı ya da müşteri güveninin gitmesi demek. Yukarıdaki on maddenin yarısını bile yapmak, işletmenizi otomatik saldırıların büyük kısmından korur.

Bu konularda yardım ya da web sitesi için bana ulaşabilirsiniz.

**Yusuf Alper** · [yusufalper.com.tr](https://yusufalper.com.tr) · [GitHub](https://github.com/YasuoBey32) · [LinkedIn](https://www.linkedin.com/in/yusuf-alper-810a90212)

*Not: Bu yazıdaki kontrolleri sadece kendi işletmenizde ya da yetkili olduğunuz sistemlerde uygulayın.*
