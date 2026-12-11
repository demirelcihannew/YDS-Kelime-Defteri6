# YDS-Kelime-Defteri6

## Dosyalar

Mevcut HTML dosyasını değiştirmeden bırakarak, son özellikleri içeren ayrı bir sürüm oluşturuldu: [YDS Kelime Defteri6-Yeni.html](./YDS%20Kelime%20Defteri6-Yeni.html). Yeni sürüm, yeni kelime listesini yüklemek için [yds-review-vocabulary-new.js](./yds-review-vocabulary-new.js) dosyasına ihtiyaç duyar; bu iki dosya aynı klasörde kalmalıdır.

## Tekrar programı

Uygulamadaki **Tekrar Planı** bölümü, mevcut **Kartlar** akışından bağımsız çalışır. Mevcut Gün 1–7 gruplarındaki 158 kelimenin ilk 7 gün için planlanan tekrarları plana geriye dönük eklenir ve bekleyen tekrarlar kuyruğa girer. [yds-review-vocabulary-new.js](./yds-review-vocabulary-new.js) içindeki yeni kelimeler mevcut gruplara dokunmadan **Gün 8**'den başlayarak günde 20'şer kelimelik gruplar hâlinde eklenir; yarım kalanlar sonraki günlerde kuyrukta kalır. Her kelimenin ilk çalışıldığı tarihten 1, 3, 7, 14, 30 ve 60 gün sonra normal tekrarı planlanır. Paylaşılan kelime metnindeki 288 ayrıntılı kayıttan uygulamadaki 8 tekrar ve 2 yinelenen başlık çıkarılarak 278 yeni kelime programa eklendi.

Kaynak listede Gün 8 ve sonrasındaki örnek cümlelerin Türkçe çevirileri boş, eş anlamlı alanları da eksikti. Yeni sürüm için örnek cümle çevirileri ve eş anlamlılar eklendi; örnek cümlesi bulunmayan *tempting* kelimesine de bir örnek eklendi.

- **Bildim:** Normal tekrar planı sürer.
- **Zor hatırladım:** Ertesi güne ek tekrar eklenir.
- **Bilemedim:** Ertesi güne, 3 gün sonraya ve 7 gün sonraya ek tekrar eklenir. Normal tekrarlar korunur.

Tekrar programının ilerlemesi ve tarihleri bu tarayıcının yerel saklama alanında, **Kartlar** bölümündeki işaretlemelerden ayrı tutulur.
