# Gazete Vatan'da: Cebe Sığan RF Güvenlik Analiz Cihazım Haber Oldu

Afyon Kocatepe Üniversitesi'nde okurken boş zamanlarımda geliştirdiğim taşınabilir RF güvenlik analiz cihazı, 17 Aralık 2026'da Gazete Vatan'da "19 yaşında, Afyon'da geliştirdi: Cebe sığıyor, güvenlik açıklarını tespit ediyor" başlığıyla haber oldu.

Haberin tamamı: https://www.gazetevatan.com/galeri/19-yasinda-afyonda-gelistirdi-cebe-sigiyor-guvenlik-aciklarini-tespit-ediyor-2477629

## Cihaz ne yapıyor?

Cihaz bir ESP32-S3 (LilyGO T-Display S3) kartı, bir CC1101 ve bir NRF24L01+PA+LNA modülünden oluşan çift bantlı bir RF güvenlik analiz cihazı:

- **2,4 GHz tarafı (NRF24L01+PA+LNA):** 2,400–2,525 GHz arasındaki 126 kanalı tarıyor, kanal yoğunluğunu ekranda anlık spektrum grafiği olarak gösteriyor. Wi-Fi, Bluetooth, kablosuz klavye ve farelerin kullandığı bant burası.
- **Sub-GHz tarafı (CC1101):** 300–928 MHz aralığında garaj kumandası, kapı zili, alarm sensörü gibi IoT cihazlarının yayınını ve sinyal gücünü inceliyor.

İki modül aynı SPI hattını paylaşacak şekilde tasarlandı, böylece tek bir cep cihazıyla iki farklı bant incelenebiliyor.

## En zor kısım: güç

Radyo modülü iletim sırasında anlık yüksek akım çekince cihaz yeniden başlıyor, paketler kayboluyordu. Sorunun yazılımda değil güç beslemesinde olduğunu bulup devreye kondansatör desteği ekledim; cihaz bundan sonra kararlı çalıştı.

## İlke

Tüm testlerimi yalnızca kendi cihazlarımda ve kontrollü ortamda yapıyorum. Amaç, etrafımızdaki görünmeyen kablosuz trafiğe dikkat çekmek ve bu cihazların sanıldığı kadar güvenli olmadığını göstermek.

Haberi yapan Gazete Vatan'a teşekkür ederim.

Proje sayfası ve diğer çalışmalarım: https://yusufalper.com.tr

— Yusuf Alper
