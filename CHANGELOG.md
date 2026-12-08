# Değişiklik günlüğü

## 2.2 · Aralık 2026

Oynanış dengesine (vardiyalar, puanlama, fizik, bot) dokunulmadı; eski kayıtlar olduğu gibi açılır.

### Düzeltmeler
- **Kayıt güvenliği:** `?auto` ve `?capture` koşuları artık `localStorage` üzerindeki oyuncu kaydını (`arena.vapur.save`, görevler, ayarlar) ezmez.
- **Ses ve duraklatma:** duraklatılmış oyunda (veya portal reklamı sırasında) başka sekmeden dönünce ses kendiliğinden açılmaz; üst çubuk ses düğmesi (`#bSound`) ile `X`/`M` kısayolları tutarlı çalışır; legacy 6 argümanlı `AUD.update` uyumluluğu düzeltildi.
- **Dümen suyu şeridi:** şerit noktalarının erken yaşlanıp sönümlenme hatası giderildi ve yeni seferde eski şerit temizlenir.
- **Dokunmatik + klavye:** dokunmatik açık cihazlarda `A`/`D` tuşları bırakılınca dümen artık merkeze döner.
- **Güvenlik:** Kaptan defteri (`renderLog`) `innerHTML` yerine güvenli DOM (`textContent`) üretimine geçirildi; kullanılmayan SRI'sız `RoomEnvironment` CDN isteği ve `three/addons/` import map kaydı kaldırıldı.

### İyileştirmeler
- **Dokunmatik ergonomi:** dümen simidi 60 fps akıcı döner; gaz kolunda ortak iki makine bölgesi genişletildi (%56 merkez, %22'şer kenar) ve aktif kol vurgusu eklendi; kompakt üst çubuk düğmeleri 42×42 px'e hizalandı (`body.compact` CSS çakışması giderildi).
- **Tam TR/EN ve erişilebilirlik:** bilet üst şeritleri, makine kolu etiketleri, `#nextCard` etiketi ve dokunmatik `aria-label` metinleri TR/EN yerelleştirildi; Arena-Kit erişilebilirlik yazı boyutu (`--arena-text-scale`) artık oyun kartlarına uygulanır.
- **Performans ve bellek:** opak menü ekranlarında (`#sTitle`, `#sIntro`) gizli 3D sahne çizimi durduruldu; yağmur/ışık/baş dalgası yokken boş GPU buffer yüklemeleri ve gereksiz `updateProjectionMatrix` çağrıları kesildi; `StereoPannerNode` düğümleri ses bitince ayrılır; kullanılmayan 2 Google Font, `#logo` ve `#paperGrain` temizlendi.

## 2.1 · Kasım 2026

Oynanışa (vardiyalar, puanlama, fizik, bot) dokunulmadı; eski kayıtlar olduğu gibi açılır.

### Yeni
- **Kaptan defteri:** yıldızla biten en iyi 5 sefer (puan, yıldız, tarih, yolcu) bu cihazda tutulur. Ana menü, Yenilikler, Kaptan defteri sekmesi. Yeni yerel anahtar: `arena.vapur.log`. Veri tarayıcıdan çıkmaz; `?auto` ve `?nosave` koşularında yazılmaz.
- **3 yıldızlı seferde kutlama:** sonuç kartında kısa konfeti. Kit ayarlarında "hareketi azalt" açıksa gösterilmez.
- **Sürüm etiketi ve Yenilikler penceresi:** ana menüde "v2.1 · Kasım 2026", "Yenilikler" düğmesi (yeni sürümde kırmızı nokta, `arena.vapur.seenver`), Esc ile kapanır, TR/EN.
- **Ana menüde "Diğer oyunlar" bağlantısı** (daha önce yalnız sonuç ekranındaydı).

### Sayfa
- Türkçe `<title>` ve `description` (öncekiler İngilizceydi, sayfa `lang="tr"`); `og:title`, `og:locale`, `og:site_name`, `og:image:alt`, `canonical`.
- Eksik Twitter kartı eklendi (`twitter:title/description/image/image:alt`); paylaşım görseli `docs/card.jpg`.
- `404.html` eklendi (TR/EN, oyuna ve merkez sayfaya dönüş).

### Bakım
- `test/duman.mjs`: sayfa açılışı, konsol/ağ hatası, vardiya başlatma ve gazla ilerleme, duraklatma, sonuç ekranı, eski kayıtla açılış, 390x844 ve 1366x768'de taşma, HUD hedef boyutları, yeni özellikler. Bağımlılık depoya eklenmez (`playwright-core` dışarıdan).
- `project-meta.json`: sürüm 2.1.0, test ve changelog yolları.

## 2.0.0 · Kasım 2026
- "Vapur Bileti" arayüz yenilemesi, altın saat ışığı, pastel yalılar, rütbe ve görevler, günlük meydan okuma, Sis Seferi.
