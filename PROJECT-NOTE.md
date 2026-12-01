# Proje notu: Odam

## Vaat
Sitem karanlık bir oda sunuyor ve ışığı ziyaretçi yakıyor. Her nesne işlerimden birinin kapısı. Hangisine, hangi sırayla dokunulacağına ziyaretçi karar veriyor; oda aydınlanıyor, rotayı ve önceki ziyareti hatırlıyor. Hiçbir şey yapılmazsa ışık azalıyor. Ziyaretçi bunu açıklama olmadan, ilk nesneye dokunduğu anda keşfediyor. Böylece işlerimi merak edene, adım adım göstermeyi sevdiğimi anlatmak istiyorum.

## Premisler ve kuram
Agency ve Temporality birbirine bağlı çalışıyor: seçim ışığı artırıyor, zaman azaltıyor, bu yüzden oda ancak ziyaretçi seçmeye devam ederse aydınlık kalıyor. Agency için Shneiderman'dan (1983) doğrudan manipülasyonu aldım: kullanıcı nesneye doğrudan etki etmeli ve sonucu hemen görmeli. Bu yüzden nesneler tek dokunuşla açılıyor ve ışık yaklaşık bir saniyede değişiyor (`GLOW_SECONDS`). Sınırı: çok nesne ortamı kalabalıklaştırır, ben beş nesneyle yetindim. Temporality için Hallnäs ve Redström'den (2001) yavaş teknolojiyi aldım: teknoloji hız yerine düşünmeye ve zamanla fark edilmeye alan bırakabilir. Işığın hareketsizlikte azalması (`IDLE_SECONDS`) ve ziyaretin hatırlanması bu fikre dayanıyor. Karşı nokta: yavaşlık sabırsız ziyaretçiyi yorabilir; bu yüzden içerik sayfanın altında düz duruyor ve oda sıfırlanabiliyor.

## Kütüphane ve kararlar
Atlas'ta animasyon kümesinden başladım. [Karşılaştırıp bıraktığın kütüphaneyi ve nedenini yaz.] GSAP'ı seçtim, çünkü CSS değişkenini tek satırda geçişli değiştirebiliyor ve kodu canlı demoda açıklayıp değiştirebileceğim kadar kısa kalıyor. Savunacağım karar: tüm kuralları ve sayıları `CONFIG` içinde topladım, böylece bir davranışı değiştirmek tek satır.

## Test bana ne öğretti
[~50 kelime: siteyi hiç görmemiş birine açıklamadan göster. Ne yaptı? Seni şaşırtan tek şey neydi? Buna göre neyi değiştirdin? Kendi gözleminle yaz.]

## Kaynaklar
- Shneiderman, B. (1983). Direct Manipulation: A Step Beyond Programming Languages. *IEEE Computer*, 16(8). https://doi.org/10.1109/MC.1983.1654471
- Hallnäs, L., & Redström, J. (2001). Slow Technology: Designing for Reflection. *Personal and Ubiquitous Computing*, 5(3). https://doi.org/10.1007/PL00000019
