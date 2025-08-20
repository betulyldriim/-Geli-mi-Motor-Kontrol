Bu otomasyon projesi, aşağıdaki temel özellikleri sunar:

Çoklu Motor Kontrolü: Sekiz adede kadar motorun ayrı ayrı Başlatma/Durdurma kontrolü.

Acil Durdurma Fonksiyonu: Güvenlik için entegre acil durdurma (Emergency Stop) mekanizması.

Motor Durum İzleme: Motorların çalışma, durma ve aşırı yük durumlarını gösteren LED göstergeleri.

Aşırı Yük Koruması: Motor aşırı yük durumlarının tespiti ve koruma mekanizması ile motorların zarar görmesi önlenir.

Hız Ölçümü ve Hesaplama: Yakınlık sensörü kullanarak motor hızının (RPS - Saniyedeki Devir, RPM - Dakikadaki Devir, RPH - Saatteki Devir) gerçek zamanlı ölçümü ve hassas hesaplaması.

Kullanıcı Dostu HMI Arayüzü: Motor kontrolü ve hız verilerinin kolayca görselleştirilmesi için tasarlanmış sezgisel bir HMI ekranı.

Modüler Program Yapısı: Yeniden kullanılabilir fonksiyon blokları (FB) ve veri blokları (DB) kullanılarak düzenli ve ölçeklenebilir bir PLC program yapısı. Bu, projenin bakımını ve gelecekteki genişletmelerini kolaylaştırır.

Kullanılan Donanım ve Yazılım
PLC: Siemens SIMATIC S7-1500 (veya S7-1200) serisi PLC (örneğin, CPU 1513-1 PN veya CPU 1214C).

HMI: Siemens SIMATIC HMI Comfort Panel (örneğin, KTP700 Comfort veya TP900 Comfort).

Sensörler: Motor hızını algılamak için endüktif yakınlık sensörleri.

Yazılım: Siemens TIA Portal V16 (veya üstü). Tüm PLC programlama, HMI tasarımı ve donanım konfigürasyonu bu entegre geliştirme ortamında yapılmıştır.

Detaylı Çalışma Mantığı
Sistemin çalışma mantığı, giriş sinyallerinin alınmasından PLC'de işlenmesine ve HMI üzerinden görselleştirilmesine kadar uzanan entegre bir süreçtir.

1. Genel Sistem Akışı
Giriş Sinyalleri: Operatörden (HMI üzerinden) ve saha cihazlarından (yakınlık sensörü, aşırı yük rölesi) gelen sinyaller PLC'ye ulaşır.

PLC İşleme: PLC, bu girişleri tarar, programlanmış mantığa göre hız hesaplamalarını yapar ve motor kontrol algoritmalarını yürütür.

HMI Güncelleme: PLC'de işlenen tüm durum ve veri bilgileri, gerçek zamanlı olarak HMI paneline gönderilir ve operatöre sunulur.

Çıkış Kontrolü: PLC, işlenen mantığa göre motorun kontaktörlerini veya sürücülerini kontrol eden çıkış sinyallerini etkinleştirir veya devre dışı bırakır.

2. PLC Programının Çalışma Prensibi (Main [OB1])
PLC programı, her bir ağın belirli bir görevi yerine getirdiği modüler bir yaklaşımla tasarlanmıştır:

Hız Darbelerinin Algılanması ve Sayılması:

Bir yakınlık sensörü, motor milindeki veya bağlı olduğu bir dişlideki her bir dönüşü algılayarak PLC'ye hızlı darbe sinyalleri gönderir.

PLC'deki Main [OB1] bloğunun ilk ağında yer alan bir CTU (Up Counter) bloğu, "Speed_Detected" etiketine atanan bu darbe sinyallerini sayar. Bu sayıcı, motorun belirli bir zaman diliminde kaç tur attığını belirler.

Bir TON (On-Delay Timer) bloğu, sürekli ("AlwaysTRUE") aktif bir bit ile her 180 milisaniyede bir (PT=T#180ms) bir "bellek 4" bitini tetikler. Bu zamanlayıcı, hız hesaplamalarının belirli aralıklarla güncellenmesi için bir zaman referansı sağlar.

Hız Birimlerinin Hesaplanması:

Sayacıdan gelen anlık darbe sayısı ("Actual_Counting"), doğrudan "RPS" (Saniyedeki Devir) olarak kabul edilir. Bu, sensörün bir saniyede kaç darbe ürettiğini gösterir.

MUL (Multiply) komutları kullanılarak, "RPS" değeri önce 60 ile çarpılarak "RPM" (Dakikadaki Devir) değerine dönüştürülür.

Ardından, "RPM" değeri tekrar 60 ile çarpılarak "RPH" (Saatteki Devir) değerine dönüştürülür. Bu matematiksel işlemler, operatörün farklı zaman birimlerinde hızı anlamasını kolaylaştırır.

Motor Başlatma/Durdurma ve Durum Kontrolü:

Motorun başlatılması ve durdurulması için klasik bir mandallama (latch) devresi kullanılır.

HMI'dan gelen "Start" butonu sinyali, motoru çalıştıran "Pump" çıkışını aktif hale getirir. "Pump" çıkışı, kendi kontağı üzerinden devreyi kilitleyerek Start butonu bırakılsa bile motorun çalışmaya devam etmesini sağlar.

HMI'dan gelen "Stop" butonu sinyali, devreyi keserek "Pump" çıkışını pasif hale getirir ve motoru durdurur.

Ek olarak, her motor için aşırı yük durumunu izleyen bir mantık bulunur. Aşırı yük algılandığında, ilgili motor otomatik olarak durdurulur ve HMI üzerinde bir aşırı yük alarmı veya göstergesi aktif hale gelir.

3. HMI Arayüzünün Çalışma Prensibi
HMI paneli, operatör ile PLC arasındaki köprü görevi görür ve sistemin durumunu görselleştirerek kontrol imkanı sunar:

Veri Görüntüleme: PLC'den gelen anlık "RPS", "RPM" ve "RPH" değerleri, HMI ekranındaki ilgili sayısal gösterge alanlarına yansıtılır. Bu sayede operatör, motorun hızını sürekli olarak takip edebilir.

Kontrol Butonları: HMI üzerindeki 'Start' ve 'Stop' butonları, PLC'deki ilgili bellek bitlerine (örneğin, %M0.0 ve %M0.1) doğrudan bağlıdır. Operatör bu butonlara dokunduğunda, PLC'ye sinyal gönderilir ve motor kontrol mantığı tetiklenir.

Durum Göstergeleri: Motorların çalışma, durma ve aşırı yük durumlarını gösteren görsel LED'ler veya renkli alanlar HMI üzerinde bulunur. Bu, operatörün sistemin genel durumunu bir bakışta anlamasını sağlar.

Alarm Yönetimi: Aşırı yük gibi kritik durumlar için HMI üzerinde görsel ve/veya sesli alarmlar tetiklenebilir, bu da operatörün hızlı müdahalesini sağlar.

Proje Yapısı ve Dosyalar
Depo, TIA Portal projesinin yanı sıra projenin farklı aşamalarını ve arayüzlerini gösteren ekran görüntülerini de içermektedir. Tipik bir TIA Portal projesi aşağıdaki ana bileşenleri içerir:

PLC Programı: Program blocks altında ana organizasyon bloğu (OB1), fonksiyon blokları (FB'ler - örneğin, her bir motor için kontrol mantığı), fonksiyonlar (FC'ler) ve veri blokları (DB'ler - örneğin, motor parametreleri ve hız verileri için) bulunur.

HMI Projesi: HMI_1 altında ekranlar (Screens), bağlantılar (Connections), etiketler (Tags) ve alarmlar gibi HMI arayüzü bileşenleri yer alır.

Donanım Konfigürasyonu: PLC ve HMI'ın fiziksel bağlantıları ve modül konfigürasyonları.
