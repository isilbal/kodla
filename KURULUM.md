# Kodla Codey – Kurulum ve Kullanım

Okul öncesi çocuklar için resimli kartlarla Codey Rocky programlama ortamı. Hiç yazı okumadan kullanılır: çocuk kartları trene dizer, yeşil düğmeye basar. Ekrandaki halıda sanal robot programı oynatır; robot bağlıysa gerçek robot da aynı anda uygular.

Klasördeki dosyalar:

| Dosya | Görevi |
|---|---|
| `index.html` | Uygulamanın kendisi (tek dosya) |
| `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | Android'de "uygulama olarak yükle" için |
| `sw.js` | Uygulama bir kez açıldıktan sonra internetsiz de açılabilsin diye |

## 1. Uygulamayı bir https adresine koyun (bir kez, ücretsiz)

Tarayıcılar Bluetooth ve USB erişimine yalnızca **https://** ile açılan sayfalarda izin verir. Dosyayı çift tıklayıp açtığınızda sanal halı çalışır, robot bağlantısı çalışmaz.

**Yol A – GitHub Pages (kalıcı adres):**
1. github.com'da ücretsiz hesap açın.
2. Sağ üstteki **+ › New repository**; ad olarak örneğin `kodla` yazın, **Public** seçin, **Create** deyin.
3. Açılan sayfada **uploading an existing file** bağlantısına tıklayın; klasördeki 5 dosyayı sürükleyip bırakın, **Commit changes** deyin.
4. **Settings › Pages** bölümünde *Branch* olarak `main` ve `/ (root)` seçip **Save** deyin.
5. 1–2 dakika sonra adresiniz hazır olur: `https://KULLANICIADINIZ.github.io/kodla/`

**Yol B – Netlify Drop (en hızlısı):** app.netlify.com/drop adresine klasörü sürükleyip bırakın; size bir https adresi verir. Adresi kalıcı tutmak için ücretsiz hesap açmanız gerekir.

## 2. Android tablet veya telefon (Bluetooth)

1. Tablette **Chrome**'u açın, adresinizi girin.
2. Tabletin **Bluetooth**'u açık olsun. Android 11 ve öncesinde **Konum** da açık olmalı. Android 12 ve sonrasında Chrome "Yakındaki cihazlar" izni isterse verin.
3. Codey'yi açın. Telefonunuzdaki Makeblock veya mBlock uygulaması Codey'ye bağlıysa kapatın; Codey aynı anda tek bağlantı kabul eder.
4. Mavi **Bluetooth** düğmesine basın, listeden Codey'yi seçin (adı genellikle "Makeblock" ile başlar). Robot "merhaba" sesi çıkarıp gülen yüz gösterir; sağ üstteki etiket **Bluetooth hazır** olur.
5. Chrome menüsünden **Ana ekrana ekle** veya **Uygulamayı yükle** seçin. Uygulama tam ekran, kendi ikonuyla açılır.

Robot listede görünmüyorsa: dişli düğmesini basılı tutup ayarları açın, **Bluetooth listesinde bütün cihazları göster** kutusunu işaretleyin ve yeniden deneyin.

Gerçek bir APK dosyası isterseniz: adresinizi pwabuilder.com'a girip Android paketini indirebilirsiniz. Bu, aynı uygulamayı Play Store'a uygun bir pakete sarar; kod değişmez.

## 3. Bilgisayar (USB kablosu veya Bluetooth)

1. **Chrome** veya **Edge** kullanın (Firefox ve Safari desteklemez).
2. Codey'yi USB kablosuyla takın. **mBlock'u ve mLink'i kapatın**; açıksa portu meşgul eder.
3. **USB** düğmesine basın, listeden Codey'nin portunu seçin (Windows'ta "USB-SERIAL" / "COM3" gibi görünür).
4. Port listede yoksa sürücü eksiktir. mBlock 5 kurulumu sürücüyü de kurar; mBlock'u bir kez kurmanız yeterlidir.

Bilgisayarda Bluetooth 4.0 varsa mavi Bluetooth düğmesi de çalışır. Makeblock'un Bluetooth dongle'ı bilgisayarda seri port olarak göründüğü için USB düğmesiyle denenebilir.

## 4. mBlock ile kullanım (yedek yol)

Dişli düğmesini basılı tutun ve **mBlock için Python kodu** bölümüne inin. Çocukların dizdiği program burada Python olarak hazırdır. mBlock 5'te Codey'yi seçin, Python moduna geçin, kodu yapıştırıp **Yükle** deyin. Robot artık bilgisayarsız çalışır: açıldığında ve **A** düğmesine basıldığında programı oynatır.

## 5. Sınıfta kullanım

| Düğme / kart | Ne yapar |
|---|---|
| Üstteki renkli sekmeler | Kart kutusunu değiştirir: mavi hareket, sarı yüzler, turuncu ışıklar, mor sesler, yeşil bekle |
| Kart kutusundaki bir karta dokunmak | Kartı trenin sonuna ekler (en fazla 24 kart) |
| Trendeki bir karta dokunmak | Menü açar: 1-2-3 nokta = kaç kez yapılacağı, oklar = kartı sola/sağa taşı, kırmızı çöp = kartı sil |
| Yeşil üçgen | Programı başlatır; çalışan kart sarı çerçeveyle parlar |
| Kırmızı kare | Robotu hemen durdurur |
| Kıvrık ok | Son kartı geri alır |
| Çöp kutusu | İki kez art arda dokununca bütün kartları siler |
| Halıda bir kare | Yıldızı oraya taşır; robot programın sonunda yıldızın üstüne varırsa konfeti yağar |
| Dişli (1 saniye basılı tut) | Öğretmen ayarları; çocuklar yanlışlıkla açamaz |

Kartlar ve robotta karşılıkları:

| Kart | Robot komutu |
|---|---|
| İleri / geri oku | Bir adım ileri/geri (`rocky.forward` / `rocky.backward`) |
| Sola / sağa dönen ok | 90° dönüş (`rocky.turn_left_by_degree` / `turn_right_by_degree`) |
| Daire ok | Kendi çevresinde tam tur |
| Yüzler | Gülen, üzgün, şaşkın, kalp, ekranı kapat (`codey.display.show_image`) |
| Ampuller | Kırmızı, yeşil, mavi, sarı ışık, söndür (`codey.led.show`) |
| Sesler | Merhaba, kedi, gülme, yaşasın sesleri ve do-re-mi notaları |
| Kum saati | 1 saniye bekle |

Öğretmen ayarlarında bir adımın süresi, hız ve dönüş biçimi değiştirilebilir. Robotun bir adımını, sınıftaki halının kare boyuna denk gelecek şekilde ayarlayabilirsiniz (örneğin 15 cm'lik kareler için adım süresini deneyerek bulun).

## 6. Sorun giderme

Bu uygulama, mBlock'un "Canlı" modda kullandığı Makeblock iletişim kuralıyla (F3…F4 çerçeveleri içinde Python komutları) robotla konuşur. Bu kural Makeblock'un resmî `makeblock` Python paketinden alınmıştır; aynı ailedeki HaloCode ve CyberPi kartlarında belgelenmiştir. Codey Rocky'de henüz gerçek cihazla denenmedi. İlk bağlantıda şunlara bakın:

- **Dişli › Bağlantı testi:** Robot mavi ışık yakıp kalp gösterirse her şey çalışıyor demektir.
- **Kayıt** bölümü robota giden (→) ve robottan gelen (←) her şeyi gösterir. Bir sorun olursa **Kaydı kopyala** ile kaydı saklayın.
- Komutlar gidiyor ama robot hiç cevap vermiyorsa **Her komuttan sonra robotun cevabını bekle** kutusunu kapatın; uygulama sürelere göre ilerler.
- Robot hiç tepki vermiyorsa Codey'nin yazılımı eski olabilir: mBlock 5'te Codey'yi bağlayıp **Canlı** moda geçin ve önerilen güncellemeyi yapın.
- Robotun yüzü baş aşağı görünüyorsa **Robotun yüzü ters görünüyorsa çevir** kutusunu işaretleyin.
- Dönüşler 90°'den az ya da çok oluyorsa **Dönüş biçimi › Süreyle** seçip süreyi ayarlayın.
- Bağlantı hiç kurulamazsa 4. bölümdeki mBlock yolu her durumda çalışır.
