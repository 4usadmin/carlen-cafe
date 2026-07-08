---
paths:
  - apps/api/src/**/*.ts
  - packages/shared/src/**/*.ts
---

# API Geliştirme Kuralları

## Zorunlu

- Tüm endpoint'lere Zod veya class-validator ile input validasyonu
- Her route handler'da try/catch — ham hata asla client'a dönmez
- HTTP durum kodları tutarlı kullanılır (200/201/400/401/403/404/422/500)
- Tüm yeni endpoint'ler için NestJS swagger decorator ekle

## Güvenlik

- Rate limiting: OTP endpoint'i için maksimum 5 istek/dakika/IP
- Authentication gerektiren route'larda AuthGuard zorunlu
- İstekler arasında business_id izolasyonu — başka kafenin verisine erişim yok
- Hassas veri (telefon, ödeme) log'a yazılmaz

## Kod stili

- Controller sadece routing ve DTO dönüşümü yapar
- İş mantığı Service katmanında
- Veritabanı işlemleri Repository veya doğrudan Prisma Service'te
- Magic string yok — enum veya constant kullan

## Prisma

- Raw SQL yasak — her zaman Prisma client kullan
- Transaction gerektiren işlemler `prisma.$transaction` ile
- business_id her sorguya dahil edilir — hiçbir zaman atlanmaz
