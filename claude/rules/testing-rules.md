---
paths:
  - "**/*.spec.ts"
  - "**/*.test.ts"
  - "**/test/**/*.ts"
  - "**/__tests__/**/*.ts"
---

# Test Kuralları

## Kritik — birim test zorunlu

Şu iş mantıkları için birim test yazılmadan o adım tamamlanmış sayılmaz:

- `LoyaltyService` — puan/damga hesaplama (8 al → 2 hediye eşiği)
- `OtpService` — kod üretme · TTL kontrolü · kullanılmış kod reddi
- `PaymentService` — ödeme durumu güncelleme · sipariş eşleştirme
- `OrderService` — sipariş toplam hesaplama · stok/durum geçişleri

## Test yazım kuralları

- Her test tek bir davranışı test eder
- Test ismi: "should [davranış] when [koşul]" formatında
- Arrange → Act → Assert yapısı
- Gerçek Prisma yerine mock — test veritabanı kirletilmez
- Her edge case için ayrı test: null/undefined/sınır değerleri

## E2E testler (Playwright)

Zorunlu akışlar:
- Müşteri: QR → menü → sepet → sipariş ver
- Admin: sipariş al → durum güncelle
- Sadakat: 8. kahvede hediye tetiklen

## Komutlar

```bash
pnpm test          # tüm birim testler
pnpm test:e2e      # playwright
pnpm test:cov      # coverage raporu
```
