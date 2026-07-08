# PRD.md — Carlen Cafe · Ürün Gereksinimleri Belgesi

> "Ne yapılıyor" sorusunun tek yetkili cevabı.
> Claude Code her feature oturumunda bunu okur.
> Güncelleme: yalnızca developer onayıyla.

---

## Ürün tanımı

**Carlen Cafe** için iki bileşenden oluşan entegre bir dijital platform:

**Bileşen A — Kurumsal Web Sitesi**
Carlen Cafe'yi tanıtan, SEO uyumlu, marka kimlikli statik/dinamik site.
Potansiyel müşterilere kafenin atmosferini, menüsünü ve konumunu sunar.

**Bileşen B — QR Sipariş, Ödeme ve Dijital Sadakat Sistemi**
Masadaki QR kodu okuyan müşterinin telefon üzerinden sipariş verip
ödeme yaptığı ve dijital sadakat programından yararlandığı sistem.
İşletme tarafında siparişler canlı takip edilir, raporlar görüntülenir.

---

## Kullanıcı tipleri

| Tip | Açıklama | Auth |
|-----|----------|------|
| Müşteri | Masadan QR okuyan ziyaretçi | Telefon + OTP |
| İşletme sahibi | Tüm yetkilere sahip | Email + şifre |
| Personel | Sipariş görebilir, sınırlı erişim | Email + şifre |

---

## Bileşen A — Web Sitesi özellikleri

### A1 — Ana sayfa
- Hero bölümü: marka mesajı + CTA ("Menüye Bak" veya "Sipariş Ver")
- Öne çıkan ürünler (3-4 ürün kartı)
- Kafe atmosferi görsel bölümü
- Sadakat programı tanıtımı (8 kahve → 2 hediye)
- İletişim ve konum özeti

### A2 — Menü sayfası
- Kategori bazlı filtreleme
- Her ürün: görsel · isim · açıklama · fiyat
- "Sipariş Ver" butonu → QR sistemi akışına yönlendirir

### A3 — Hakkımızda
- Kafe hikayesi ve değerleri
- Ekip (opsiyonel)
- Galeri

### A4 — İletişim
- Adres + harita embed
- Telefon · e-posta · çalışma saatleri
- İletişim formu (opsiyonel)

### A5 — Teknik gereksinimler
- Next.js App Router · SSG/SSR karışık
- SEO: meta tags · Open Graph · sitemap.xml · robots.txt
- Core Web Vitals: LCP < 2.5s · CLS < 0.1 · FID < 100ms
- Mobil öncelikli tasarım

---

## Bileşen B — QR Sipariş & Sadakat özellikleri

### B1 — Müşteri menü akışı
- QR okut → masaya özel URL açılır
- Menü kategorileri ve ürünler görüntülenir
- Ürün görseli · açıklaması · fiyatı görülür
- QR'dan menüye açılış süresi: ≤ 3 saniye

### B2 — Sipariş akışı
- Sepete ürün ekle / çıkar / adet güncelle
- Sipariş notu ekleyebilme (opsiyonel)
- Siparişi gönder
- Sipariş durumu takibi (bekliyor / hazırlanıyor / hazır / teslim)

### B3 — Ödeme
- Online ödeme: iyzico veya PayTR
- Kasa (nakit/kart) seçeneği de korunur
- 3D Secure · taksit desteği
- Ödeme başarı/hata durumu bildirim

### B4 — Müşteri kimliği ve sadakat
- Telefon numarası girişi
- SMS OTP doğrulama (Netgsm)
- Cihaz başına bir kere doğrulama — uzun ömürlü token
- Hediye kullanımında tekrar OTP
- Dijital damga kartı: 8 kahve → 2 hediye
- Müşteri kendi puan geçmişini görebilir

### B5 — Admin / işletme paneli
- Gelen siparişler canlı akış (WebSocket)
- Sipariş durumu güncelleme
- Mutfak ekranı (büyük yazı, kolay okunur)
- Menü kategori/ürün CRUD
- Ürün görseli yükleme (Cloudflare R2)
- Fiyat güncelleme
- QR kod üretme (masa bazlı)

### B6 — Raporlama (Faz 5)
- Günlük satış toplamı
- En çok satan ürünler
- Saatlik sipariş yoğunluğu
- Sadakat programı istatistikleri (toplam üye · aktif damga sayısı)

---

## Veri modeli (ana tablolar)

```
Business        → business_id (multi-tenant hazırlık)
StaffUser       → email · role (owner/staff) · business_id
Table           → slug · qr_code · business_id
MenuCategory    → name · order · business_id
MenuItem        → name · description · price · image_url · category_id · business_id
Order           → table_id · status · total · business_id
OrderItem       → order_id · menu_item_id · quantity · price
Customer        → phone · device_token · business_id
LoyaltyProgram  → rule (8 al 2 hediye) · business_id
LoyaltyAccount  → customer_id · stamp_count · business_id
Payment         → order_id · provider · status · amount
OtpCode         → phone · code · expires_at · used
```

---

## Tamamlanma kriterleri ("Definition of Done")

Bir özellik şu koşulların tamamı sağlandığında tamamlanmış sayılır:

1. Belirtilen davranış tüm senaryolarda doğru çalışıyor
2. Edge case'ler ele alınmış
3. Kritik iş mantığı (sadakat puanı · OTP · ödeme) birim test ile korunuyor
4. TypeScript hata yok · ESLint temiz
5. Mobil (375px) ve masaüstünde test edildi
6. Developer onayı alındı

---

## Başarı metrikleri (canlıya çıkış sonrası)

- QR → menü açılışı ≤ 3 saniye
- Müşteri sipariş tamamlama süresi ≤ 2 dakika
- Admin paneli sipariş bildirimi gecikmesi ≤ 1 saniye
- Sadakat puan hesaplama doğruluğu %100
