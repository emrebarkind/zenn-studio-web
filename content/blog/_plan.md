# Blog planı: anahtar kelimeler ve sıradaki yazılar

SEO ajanı (`.claude/skills/seo-blog`) her çalıştığında bu dosyayı okur, en üstteki
`sırada` satırını yazar ve yayına alır, satırı `yazıldı` olarak işaretler ve gerekirse
listeye yeni fikir ekler. Sıra elle değiştirilebilir; ajan sıraya uyar.

Arama hacimleri tahminidir. Google Search Console bağlandığında gerçek sorgular buraya
eklenecek ve sıra ona göre düzenlenecek.

## Hedef aramalar (önem sırasıyla)

| Arama | Niyet | Hangi sayfa karşılar |
| --- | --- | --- |
| tekirdağ pilates, süleymanpaşa pilates | stüdyo arıyor | ana sayfa, /branslar/mat-pilates |
| tekirdağ reformer pilates | stüdyo arıyor | /branslar/reformer-pilates |
| tekirdağ spor salonu, tekirdağ gym | antrenman yeri arıyor | ana sayfa, /branslar/fonksiyonel-antrenman |
| tekirdağ kickboks | kurs arıyor | /branslar/kickboks |
| tekirdağ spinning | grup dersi arıyor | /branslar/spinning |
| tekirdağ personal trainer, tekirdağ özel ders, tekirdağ özel pilates dersi | birebir arıyor | /branslar/fonksiyonel-antrenman, /branslar/mat-pilates |
| tekirdağ grup pilates dersi, tekirdağ pilates kursu | grup arıyor | /branslar/mat-pilates, /branslar/spinning |
| reformer pilates nedir, mat pilates mı reformer mı | bilgi | blog |
| pilatese nereden başlanır, ilk pilates dersi | bilgi | blog |
| kickboks yeni başlayan, kadınlar için kickboks | bilgi | blog |
| fonksiyonel antrenman nedir | bilgi | blog |
| spinning kaç kalori, spinning dersi nasıl | bilgi | blog |
| online pilates dersi | bilgi + hizmet | blog, /online |

## Yazılar

| Durum | Başlık fikri | Ana arama | Branş |
| --- | --- | --- | --- |
| yazıldı | Tekirdağ'da pilatese başlamak: mat mı, reformer mı? | tekirdağ pilates | reformer-pilates |
| yazıldı | Reformer pilates nedir? İlk derste neler olur | tekirdağ reformer pilates | reformer-pilates |
| yazıldı | Grup derslerimiz nasıl işliyor? Mat Pilates ve Spinning, 8 ve 12 derslik paketler, sabah ve akşam grupları | tekirdağ grup pilates dersi | mat-pilates |
| yazıldı | Bireysel derslerimiz: tek başına ya da 6 kişiye kadar (Mat ve Reformer Pilates, Kickboks, Fonksiyonel antrenman) | tekirdağ özel ders | fonksiyonel-antrenman |
| yazıldı | Tekirdağ'da spor salonu mu, stüdyo mu? Sana uygun antrenmanı seçmek | tekirdağ spor salonu | fonksiyonel-antrenman |
| yazıldı | Kickboksa yeni başlayanlar: ilk ayda neler öğrenirsin | tekirdağ kickboks | kickboks |
| yazıldı | Spinning dersi nasıl geçer? Yeni başlayanlar için rehber | tekirdağ spinning | spinning |
| yazıldı | Fonksiyonel antrenman nedir, kimlere uygun? | tekirdağ personal trainer | fonksiyonel-antrenman |
| yazıldı | Evden online mat pilates: nasıl hazırlanılır | online pilates dersi | mat-pilates |
| yazıldı | Haftada kaç gün antrenman? Yeni başlayanlar için gerçekçi bir plan | tekirdağ spor | fonksiyonel-antrenman |
| yazıldı | Haftada kaç gün pilates ve spinning? Dersleri birlikte planlamak | tekirdağ pilates spinning | spinning |
| yazıldı | Pilates ve kickboks için ilk dersten önce: yanına ne alırsın, ne yersin, nasıl hazırlanırsın? | tekirdağ ilk ders | mat-pilates |
| yazıldı | Ders sonrası ve dinlenme günü: kaslar ağrırsa ne yapmalı? Yeni başlayan için sade rehber | kas ağrısı spor sonrası | fonksiyonel-antrenman |
| yazıldı | Antrenör nasıl seçilir? İlk görüşmede sorabileceğin 5 soru | tekirdağ antrenör | fonksiyonel-antrenman |
| yazıldı | Sabah mı akşam mı antrenman? Ders saatini seçerken nelere bakmalı | tekirdağ sabah antrenmanı | fonksiyonel-antrenman |
| yazıldı | Pilates için nasıl bir kıyafet ve ayakkabı? Mat, Reformer ve Spinning için sade liste | tekirdağ pilates kıyafet | mat-pilates |
| yazıldı | Spor yaparken motivasyon düştüğünde ne yapılır? Dersi aksatmamak için üç küçük numara | spor motivasyonu | fonksiyonel-antrenman |
| yazıldı | Düzenli spor alışkanlığı nasıl kurulur? İlk 4 haftada işe yarayan beş küçük adım | spor alışkanlığı kazanmak | fonksiyonel-antrenman |
| sırada | Pilates sonrası boyun ve omuz gerginliği: nefes ve duruş için üç basit alışkanlık | pilates nefes nasıl alınır | mat-pilates |
| sırada | Spinning'de ilk ay: sele, direnç ve tempo ayarı nasıl öğrenilir? | spinning ayar nasıl yapılır | spinning |
| sırada | Pilatese yeni başlayanlar için 5 temel kavram: nefes, merkez, nötr omurga, akış, kontrol | pilates terimleri | mat-pilates |
| sırada | Kickboks dersinde ilk kez torbaya vurmak: duruş, el pozisyonu ve ilk yedi vuruş | kickboks duruşu nasıl olmalı | kickboks |
| sırada | Haftalık ders planı yaparken en sık yapılan 5 hata: yeni başlayanlar için kontrol listesi | spor programı hataları | fonksiyonel-antrenman |

## Eksik bilgiler

Ajanın yazarken ihtiyaç duyup sitede bulamadığı bilgiler. Doldurulursa (src/content/site.ts)
yazılarda kullanılabilir.

- Otopark ya da ulaşım bilgisi
- Soyunma odası, duş ve dolap var mı? Mat Pilates için mat stüdyoda mı veriliyor, yoksa üye kendi matını mı getiriyor?
- Spinning için özel bisiklet ayakkabısı gerekiyor mu, yoksa spor ayakkabı yeterli mi?
- Bir üye aynı pakette hem Mat Pilates hem Spinning derslerini karıştırabiliyor mu (paket bir branşa mı bağlı)?
