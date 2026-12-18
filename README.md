# Türkçe Shorts otomasyonu

Kaynak dosyaları için [youtube-shorts-otomasyonu.zip](./youtube-shorts-otomasyonu.zip) arşivini indirip çıkarın.

Hazırlanmış içerik dosyalarını Türkçe ses, şematik çizimler ve altyazılarla 1080 × 1920 MP4 videoya dönüştürür. `--yukle` seçildiğinde aynı işlem YouTube yüklemesiyle devam eder. Harici ücretli yapay zekâ API'si veya sunucu aboneliği kullanmaz; bilgisayarın, elektriğin ve internetin gerekir.

Yüklemeden önce `ayarlar.json` içindeki `expected_channel_id` değerine kendi YouTube kanal kimliğinizi yazın. Varsayılan görünürlük gizlidir.

Google bağlantı dosyaları `baglanti/` altında 600 dosya izinleriyle saklanır. Bunları paylaşma. Yeni bir video için **Baslat.command → 3** yeterlidir; sistem kuyruktaki sonraki içeriği üretir ve aynı gizlilik ayarıyla yükler.

## Kullanım

Bu Mac'te FFmpeg, eSpeak NG ve Python bağımlılıkları kuruldu; ayrıca macOS'un ücretsiz Türkçe Yelda sesi kullanılabilir. **Baslat.command** dosyasını çift tıkla. Klasör başka bir konuma veya bilgisayara taşınır ve yerel `.venv` bulunamazsa başlatıcı kurulumu otomatik çalıştırır.

1. **Sıradaki videoyu hazırla:** Henüz üretilmemiş içeriği işler. Sonuçlar `uretilen/konu-adi/` altında.
2. **YouTube hesabını bağla:** Aşağıdaki Google kurulumu sonrası tarayıcıdan kanalınla giriş yapar. Video yüklemez.
3. **Hazırla ve yükle:** Kuyruktan bir içerik üretir ve yükler. İlk ayar `private` yani gizlidir.
4. **Sıradaki uzun videoyu hazırla:** `uzun_icerikler/` kuyruğundan 1920 × 1080 yatay ve 10–15 dakikalık video üretir.
5. **Uzun videoyu hazırla ve yükle:** Sıradaki uzun videoyu üretir ve aynı YouTube bağlantısıyla yükler. İlk ayar yine `private` yani gizlidir.
6. **Güncel stoku göster:** Toplam, yüklenen ve kalan Shorts ile uzun video sayılarını; günlük 2 Shorts + 1 uzun video planının kaç gün karşılandığını hesaplar.

Önizleme `video.mp4`, kapak `kapak.png`, yükleme bilgileri `youtube.json`, altyazı `altyazi.srt` olarak kaydedilir. Altyazı videoya da işlenmiştir; cümle içindeki küçük parçaların zamanları ses süresine göre yaklaşık dağıtılır, kelime düzeyinde hizalama yapılmaz.

Shorts ve uzun videolar üretilirken içerik sahneleri değiştirilmeden videonun başına ve sonuna kısa bir abonelik hatırlatması otomatik eklenir. Başlangıçta yeni eğitim videolarını kaçırmamak, bitişte yeni derslerde yeniden görüşmek için kanala abone olma çağrısı sesli ve yazılı olarak gösterilir. Bu hatırlatma kaynak JSON dosyalarına eklenmediği için bütün mevcut ve gelecekteki içeriklerde aynı biçimde uygulanır.

Terminalde, kurulum klasöründen:

```sh
.venv/bin/python shorts.py --siradaki
.venv/bin/python shorts.py --siradaki --yukle
.venv/bin/python shorts.py --icerik icerikler/01-gokyuzu-neden-mavi.json
```

Python ortamı klasörün içindeki `.venv` dizinindedir. Başlatıcı eski klasör yollarına bağlı değildir; yukarıdaki komutlar her konumda aynı şekilde çalışır.

## Uzun video modu

Shorts ve uzun videolar ayrı kuyruklarda tutulur. Shorts kaynakları `icerikler/`, uzun video kaynakları `uzun_icerikler/` altındadır. Uzun videolar `uzun_uretilen/konu-adi/` klasörüne yazılır; burada yatay `video.mp4`, ayrı `kapak.png`, `altyazi.srt` ve `youtube.json` bulunur.

Uzun video kuyruğunda **60 ayrı eğitim dersi** bulunur. Konular İngilizce, matematik, bilim, coğrafya ve yaşam bilgisi arasında dağılır. Her derste konuya özel anlatım, günlük örnekler, uygulama soruları, ara tekrar ve mini sınav bulunur. Tam sıra için `UZUN-ICERIK-TAKVIMI.md` dosyasına bak. Üretim süresini 10–15 dakika aralığında tutmak için uzun videoların ses ayarı `ayarlar.json` içindeki bağımsız `long_tts` bölümünden okunur.

Terminalden kullanım:

```sh
.venv/bin/python uzun_video.py --siradaki
.venv/bin/python uzun_video.py --siradaki --yukle
.venv/bin/python uzun_video.py --icerik uzun_icerikler/01-ingilizce-alfabe-a-z.json
```

Uzun video yükleme kaydı Shorts kayıtlarından ayrıdır. Böylece bir uzun videonun hazırlanması veya yüklenmesi günlük Shorts sırasını değiştirmez.

## Google bağlantısı

Kanal bağlantısı yükleme yetkisi sağlamaz. Bir defalık OAuth bağlantısı gerekir; şifreni bu projeye veya sohbete yazma.

Bağlantı bu Mac'te kurulmuştur. Aşağıdaki adımlar yalnızca bağlantıyı yeniden kurmak veya klasörü başka bilgisayara taşımak gerektiğinde kullanılır.

1. [Google Cloud Console](https://console.cloud.google.com/) içinde Shorts için bir proje kullan.
2. API Library'den **YouTube Data API v3** hizmetini etkinleştir.
3. Google Auth Platform'da uygulama adı, destek e-postası ve geliştirici iletişim bilgilerini kendi bilgilerinle doldur. Kişisel Gmail için hedef kitle **External** olur; test kullanıcısına kendi hesabını ekle.
4. OAuth Client oluştururken **Desktop app** seç. İndirilen JSON'u `baglanti/credentials.json` olarak kaydet. API anahtarı veya service account dosyası bu iş için uygun değildir.
5. Baslat.command → **2**. Hedef YouTube kanalını seç. İstenen izinler: video yükleme ve doğru kanalı doğrulamak için YouTube salt okuma. Kod hedef kanal kimliği uyuşmazsa yüklemeyi durdurur.
6. Baslat.command → **3**. Her çalıştırma bir video yükler.

`baglanti` klasörü yerel erişim bilgilerini ve yinelenen yüklemeyi önleyen kayıtları tutar. Paylaşma veya Git'e ekleme. `token.json` yenileme bilgisi içerir ve 600 dosya izinleriyle saklanır.

### Otomatik herkese açık yayın

YouTube, 28 Temmuz 2020 sonrasında açılmış ve denetlenmemiş API projelerinin yüklemelerini **gizli** olarak sınırlar. Proje denetimi yapılmadan `public` seçimi herkese açık yayın garantisi vermez. OAuth uygulama doğrulaması ile YouTube API denetimi farklı işlemlerdir. [Resmî açıklama](https://developers.google.com/youtube/v3/docs/videos/insert)

Denetim tamamlandığında `ayarlar.json` → `upload.privacy` değerini `public` yapabilirsin. Sistem sonuçtaki gerçek gizlilik durumunu bildirir. Google OAuth test modunda yetki yenileme belirli süre sonra yeniden giriş gerektirebilir; günlük sürekli çalışmayı kurarken bu ayar da ele alınmalıdır. [Google OAuth belgesi](https://developers.google.com/identity/protocols/oauth2#expiration)

Bu sürüm kendiliğinden zamanlanmış günlük görev kurmaz. Menü veya komut çağrıldığında bir içerik işler. Yayın saati ve günlük adet belirlendikten, bağlantı doğrulandıktan sonra zamanlama eklenebilir.

## İçerik ve ses

Kuyrukta 122 özgün Türkçe içerik bulunur. İlk üç konu gökyüzünün rengi, ahtapot kalpleri ve Venüs'ün dönüşüdür; 04–45 arasında uzay, fizik, okyanus, hayvanlar ve doğa konuları yer alır. 46–71 arasındaki videolar İngilizce A–Z harflerini, 72–81 arasındaki videolar 1–10 sayılarını öğretir. 82–122 arasında İngilizce, matematik, bilim ve yaşam bilgisini hızlı sorular, mini sınavlar ve kutlama sahneleriyle anlatan 41 canlı Shorts bulunur. Günlük sıra ve durum için `ICERIK-TAKVIMI.md` dosyasına bak. **Baslat.command → 3** her çalıştırıldığında henüz yüklenmemiş ilk içeriği seçer; daha önce üretilmiş fakat yüklenmemiş videoları tekrar üretmeden kullanır.

`icerikler/` altındaki JSON dosyalarını örnek alarak yenilerini ekleyebilirsin. Bu sürüm sonsuz yeni konu/metin üretmez; hazırlanmış içerik kuyruğunu otomatik işler.

Her dosya özgün bir `id`, başlık, açıklama, kaynaklar ve sahneler içerir. Her sahnede `label`, `narration`, `visual` bulunur. Görsel seçenekleri `sky`, `sun`, `space`, `earth`, `water`, `abstract` ve `learning`; `learning` sahnelerinde isteğe bağlı `symbol` alanı büyük harf veya sayıyı ekranda gösterir.

`made_for_kids` ve `contains_synthetic_media` değerlerini içeriğe göre açıkça seç. Genel bilim videolarında `made_for_kids` değeri `false`; çocuklara doğrudan hitap eden A–Z ve 1–10 eğitim serilerinde `true` olarak ayarlanmıştır. Şematik çizimler ile kimseyi taklit etmeyen sentetik anlatım gerçekçi sahte kişi veya olay oluşturmadığı için `contains_synthetic_media` değeri `false` kalır. [YouTube sentetik içerik açıklaması](https://support.google.com/youtube/answer/14328491)

Shorts videolarında ücretsiz ve yerel macOS **Yelda** Türkçe sesi kullanılır. Bu ses önceki eSpeak anlatımından daha doğal ve canlıdır; internet veya ücretli API gerektirmez. Uzun videolar ayrı `long_tts` ayarıyla eSpeak NG kullanmaya devam eder. Otomasyon başka bir işletim sistemine taşınırsa Shorts sesi için `ayarlar.json` içindeki motor yeniden seçilmelidir. [eSpeak NG](https://github.com/espeak-ng/espeak-ng)

Daha doğal ses için `tts.py` içinde isteğe bağlı Chatterbox Multilingual desteği var; bu büyük model kurulmadı ve burada çalıştırılarak doğrulanmadı. Python 3.11, ayrı bağımlılıklar ve model indirmesi gerekir. Türkçe desteği ve MIT lisansı yayıncının [resmî deposunda](https://github.com/resemble-ai/chatterbox) açıklanır. Varsayılan akış buna bağlı değildir.

Kendi sesini kullanmak için **her sahneye ayrı** `narration_wav` ekle; yol içerik JSON'una göre çözülür. Ses metinle eşleşmeli ve sıkıştırılmamış PCM WAV olmalı. Örneğin `"narration_wav": "sesler/sahne-01.wav"`. Dosyanın içeriği değişince video yeniden üretilir.

Şematik çizimler kodla üretilir; başka kanallardan video indirilmez. Kaynaklı ve farklı açıklamalar üretmeye devam et: YouTube seri üretilen, birbirinin aynısı veya düşük değerli içerikleri para kazanmaya uygun görmeyebilir. [YouTube politikası](https://support.google.com/youtube/answer/1311392?hl=tr)

## Yükleme hataları

Aynı MP4 daha önce yüklendiyse kod yeniden yüklemek yerine önceki bağlantıyı döndürür. Yükleme sırasında bağlantı kesilip sonuç belirsiz kalırsa otomatik tekrar durdurulur. Önce YouTube Studio'yu kontrol et; ardından `youtube_upload.py resolve --help` ile mevcut videoyu kayda bağla veya yüklenmediğini doğrula. Bu davranış aynı videonun iki kez yayımlanmasını önlemek içindir.

Canlı yükleme doğru kanalda gizli video oluşturarak doğrulandı. Otomatik herkese açık yayın, API proje denetimi yapılana kadar Google tarafından kısıtlanabilir.
