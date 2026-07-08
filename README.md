# Carlen Cafe — QR Sipariş & Dijital Sadakat Sistemi

Carlen Cafe için kurumsal web sitesi + QR sipariş, ödeme ve dijital sadakat platformu.

---

## Teknoloji yığını

Next.js · NestJS · PostgreSQL · Prisma · Socket.io · Tailwind CSS · TypeScript · Cloudflare R2 · Vercel · Railway

---

## Mevcut durum

```
Aktif faz   : Faz 0 — Altyapı kurulumu
Son adım    : Başlanmadı
Tarih       : Temmuz 2025
```

## Faz ilerlemesi

| Faz | Başlık | Durum | Notlar |
|-----|--------|-------|--------|
| 0 | Altyapı | ⬜ Bekliyor | — |
| 1 | Web sitesi + Menü | ⬜ Bekliyor | — |
| 2 | Sipariş & Mutfak | ⬜ Bekliyor | — |
| 3 | Kimlik & Sadakat | ⬜ Bekliyor | iyzico/PayTR başvurusu Faz 3'te açılmalı |
| 4 | Online ödeme | ⬜ Bekliyor | — |
| 5 | Raporlama & Cila | ⬜ Bekliyor | — |

---

## Ortam bağlantıları

| Servis | URL | Durum |
|--------|-----|-------|
| GitHub | — | — |
| Vercel (production) | — | — |
| Vercel (staging) | — | — |
| Railway (api) | — | — |
| Neon (DB) | — | — |
| Cloudflare | — | — |
| Sentry | — | — |

> Credential bilgileri `.env` dosyasında, buraya yazılmaz.

---

## Açık kararlar

- [ ] iyzico mu, PayTR mi? (Faz 4 başlamadan karar verilmeli)
- [ ] Carlen Cafe logo/marka rehberi mevcut mu?
- [ ] Kaç masa var?
- [ ] Menüde kaç kategori/ürün var?
- [ ] Sadakat kuralı: 8 kahve → 2 hediye mi, farklı mı?

---

## Yerel kurulum

```bash
# Henüz kurulmadı — Faz 0 tamamlandığında burası güncellenecek
```

---

## Önemli notlar

- Türkiye'de her satış için yasal mali belge (yazar kasa/e-arşiv) zorunluluğu
  mevcuttur. Bu sistem ödeme alır ancak sertifikalı kayıt cihazı değildir.
  İşletmenin mevcut POS/muhasebe süreciyle koordine edilmesi gerekir.
- iyzico/PayTR başvurusu onay süreçleri haftalarca sürebilir. Faz 3 başında
  paralelde başlatılmalıdır.
