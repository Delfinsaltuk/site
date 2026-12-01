# Delfin Saltuk · Odam (NMED 3203, Assignment 2)

**Tek cümle:** Karanlık bir oda; hangi nesneye (projeye) dokunacağını sen seçersin, oda aydınlanır, rotanı hatırlar ve sen durursan yavaşça söner.

Site: https://delfinsaltuk.github.io/

## Etkileşim vaadi
Agency sayesinde ziyaretçi hangi projeye ve hangi sırayla dokunacağını seçebilir; Temporality sayesinde oda zamanla ve ziyaretle değişir (aydınlanır, söner, önceki ziyareti hatırlar). Bu da işlerimi, merak edene adım adım göstermeyi sevdiğimi gösteriyor.

## Premisler (kodda nerede)
- **Agency:** `OBJECTS` ve `openObj()` (`index.html`). Ziyaretçi rotayı seçer; nesneler klavyeyle (Tab, Enter) de açılır.
- **Temporality:** `localStorage` ile ziyaret hafızası (`state`, `STORAGE_KEY`), gezdikçe artan ışık (`baseGlow`) ve hareketsizlikte azalan ışık (`CONFIG.IDLE_*`).
- Tüm kural ve sayılar sayfanın altındaki `CONFIG` bölümünde toplanmıştır.

## Kütüphane
- Seçilen: GSAP 3.12.5 (cdnjs). Atlas kümesi: [başladığın kümenin adı].
- Değerlendirilip kullanılmayan: [kütüphane adı], çünkü [bir cümle neden].

## Projeler
- DON'T WAKE THE MOON!: https://delfinsaltuk.github.io/dont-wake-the-moon/
- Ghost Bargain Island: https://delfinsaltuk.github.io/GHOST-BARGAIN-/

## Süreç
`process/` klasöründe iki wireframe ve alt yazıları (`CAPTIONS.md`) var.

## Krediler
GSAP (gsap.com), NMED 3203 lab materyali (Agency ve Temporality premisleri), proje görselleri bu site için çizilmiş illüstrasyonlardır.

## AI notu
Bu projede yapay zekâ aracı (Claude, Anthropic) kullandım: site kodunun ilk sürümü, proje notu taslağı, wireframe'ler ve proje görselleri için. İçerikleri, proje seçimlerini ve kararları ben verdim, metinleri ve kodu gözden geçirip düzenledim.
Reddettiğim bir örnek: Önerilen ilk fikri ("tanışma çubuğu") beğenmedim ve "Oda" fikrini seçtim. Ayrıca hiçbir şey yapmayan bir kamera nesnesini odadan kaldırdım ve proje adlarını projelerimde yazdığı gibi düzelttim.
