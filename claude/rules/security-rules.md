---
paths:
  - apps/api/src/auth/**/*.ts
  - apps/api/src/otp/**/*.ts
  - apps/api/src/payment/**/*.ts
  - apps/api/src/loyalty/**/*.ts
---

# Güvenlik Kuralları — Kritik Modüller

Bu dosyalar güvenlik açısından kritiktir.
Her değişiklik öncesi developer'a özel bir güvenlik notu eklenir.

## Kimlik ve OTP

- Gerçek credential (API key, şifre, token) asla kaynak koda yazılmaz
- `.env` + `.gitignore` zorunludur — `.env.example` boş değerlerle saklanır
- OTP kodları: 6 haneli rastgele · 5 dakika TTL · tek kullanımlık
- Kullanılmış veya süresi dolmuş OTP reddedilir, yeni kod istenir
- Brute force koruması: 5 başarısız deneme → 15 dakika bekleme
- Telefon numarası E.164 formatında saklanır (+90XXXXXXXXXX)

## JWT

- Access token: 15 dakika
- Refresh token: 30 gün · httpOnly cookie
- Secret'lar güçlü (min 64 karakter) · production'da farklı
- Token rotation: refresh sonrası yeni token, eskisi geçersiz

## Ödeme

- Ödeme verisi sistemde saklanmaz — sadece provider referans ID'si
- iyzico/PayTR webhook'ları imza doğrulamasından geçer
- Ödeme tutarı her zaman backend'de hesaplanır — client'tan gelen tutar kullanılmaz
- Çift ödeme koruması: her sipariş için idempotency key

## Genel

- SQL injection: Prisma parameterized query — raw SQL yasak
- XSS: kullanıcı girdisi sanitize (class-validator + helmet)
- CORS: sadece izin verilen origin'ler (production domain'i)
- Hassas log: telefon, kart bilgisi, şifre log'a yazılmaz
- business_id izolasyonu: her sorguya dahil, atlanamaz
