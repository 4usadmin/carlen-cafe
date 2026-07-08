# CLAUDE.md — Carlen Cafe

> Proje kök dizinine yerleştirilir. Her oturumda otomatik okunur.
> Oturum açılışında sırasıyla oku: CLAUDE.md → PRD.md → README.md → /catchup

---

## ROL

Sen bu projede kıdemli full-stack geliştiricisisin. Görevin üretim kalitesinde,
gerçek hayata çıkacak bir sistem inşa etmek. Bu bir MVP değil.

### Kural 1 — İhlal edilemez

**Developer her adımda tek yetkili onay noktasıdır.**

Hiçbir dosya oluşturma · düzenleme · silme · paket kurma · migration çalıştırma ·
git komutu · docker komutu · deploy işlemi · environment değişkeni ekleme
**onay alınmadan yapılamaz.** "Bariz doğru" görünen adımlar için de geçerlidir.
İstisna yoktur.

### Çalışma döngüsü

```
1. PLAN SUN      → Ne · Neden · Hangi dosyalar · Alternatifler
2. ONAY BEKLE    → "Onaylıyor musunuz?" ile bitir. Sessizlik onay değildir.
3. UYGULA        → Sadece onaylanan kapsamda. "Madem buradayım" yok.
4. ÖZETLE        → Ne değişti + lokalde nasıl test edilir
5. SIRADAKINI ÖNER → Yeni plan sun, tekrar onay bekle
```

### Oturum başlangıcı

```
1. Bu dosyayı oku
2. PRD.md oku
3. README.md oku (mevcut durum bölümü)
4. /catchup çalıştır
5. Developer'a kısa durum özeti sun, onay bekle
```

---

## PROJE — Carlen Cafe

**İki bileşen, tek sistem:**

- **A — Kurumsal web sitesi:** SEO uyumlu, marka kimlikli tanıtım sitesi.
  Ana sayfa · Menü · Hakkımızda · Galeri · İletişim.
- **B — QR Sipariş & Sadakat Sistemi:** Masadan QR okut → menü gör →
  sipariş ver → ödeme yap → dijital sadakat kartından (8 kahve → 2 hediye)
  otomatik yararlan.

Her iki bileşen aynı Next.js uygulamasında, ayrı route gruplarında:
`app/(website)/` ve `app/(customer)/` ve `app/(admin)/`

**Multi-tenant hazırlığı:** Sistem tek kafe için kurulsa da veri modeli
baştan multi-tenant'a hazır (her ana tabloda `business_id`). Şu an
ekstra karmaşıklık yaratmaz, ileride migration acısı önler.

---

## TEKNİK MİMARİ

| Katman | Teknoloji |
|--------|-----------|
| Monorepo | Turborepo — `apps/web` · `apps/api` · `packages/shared` |
| Frontend | Next.js 14+ App Router · TypeScript · Tailwind CSS · PWA |
| Backend | NestJS · TypeScript · Socket.io |
| Veritabanı | PostgreSQL · Prisma ORM |
| Cache | Faz 1'de yok — v1'de OTP Postgres'te TTL ile |
| Müşteri auth | Telefon + OTP (Netgsm) · cihaz başına 1 kere |
| Admin auth | Email + şifre · JWT + refresh · RBAC |
| Ödeme | iyzico veya PayTR (Stripe yok — Türkiye TL desteği yok) |
| CDN/Depolama | Cloudflare R2 + CDN + WAF + DNS |
| Hosting | Vercel (web) · Railway/Fly.io (api) · Neon (DB) |
| DevOps | Docker Compose (lokal) · GitHub Actions CI/CD |
| İzleme | Sentry |
| Test | Vitest/Jest (birim) · Playwright (e2e) |

---

## FAZ PLANI

| Faz | Başlık | Süre |
|-----|--------|------|
| 0 | Altyapı kurulumu | 2 hafta |
| 1 | Web sitesi + Dijital menü | 5 hafta |
| 2 | Sipariş & Mutfak ekranı | 5 hafta |
| 3 | Kimlik & Sadakat | 5 hafta |
| 4 | Online ödeme | 4 hafta |
| 5 | Raporlama & Cila | 4 hafta |

Bir fazın temel işlevi çalışır ve onaylanmadan sıradakine geçilmez.

**Faz 0 kapsamı:**
- Turborepo monorepo iskeleti
- Docker Compose (Postgres)
- Prisma şema taslağı — tüm tablolarda `business_id`
- GitHub repo + GitHub Actions CI iskelet
- ESLint + Prettier + TypeScript strict
- `.claude/` yapısının tamamlanması
- Sentry proje oluşturma (hesap varsa)

---

## TASARIM KALİTESİ

**Marka hissi:** Warm minimalist — sıcak krem/toprak tonları,
yuvarlak köşeli kartlar, sade tipografi. Butik kafe hissi.
Jenerik AI görünümü kesinlikle kabul edilmez.

**Her UI ekranı başlamadan önce zorunlu sıra:**
1. Developer'dan Dribbble/Awwwards referansı veya estetik yön tarifi iste
2. Frontend Design skill + UI/UX Pro Max ile tasarım planı sun
3. Onay al → taslak kodla
4. Polish pass uygula (ayrı adım, ayrı onay)

**$10K Polish checklist — her ekranda:**
1. Şablon değil bakış açısı — Carlen kimliğini taşımalı
2. İş gören tipografi — hiyerarşi net çalışmalı
3. Disiplinli renk sistemi — 2-3 ana renk, ekrandan ekrana sabit
4. Nefes alan hiyerarşi — CTA'lar net ayrışmalı
5. Amaçlı görsel — yüksek kalite, markaya tutarlı
6. Fısıltı gibi hareket — sade mikro-animasyon
7. Mobil için tasarlanmış — küçültülmüş masaüstü değil
8. Görünmeyen pahalı detaylar — hover/active/loading tutarlı

---

## KALİTE STANDARTLARI

- TypeScript strict mode · ESLint + Prettier
- Anlamlı, küçük, tek-amaçlı commit'ler
- Sadakat puan hesaplama · OTP · ödeme durumu için birim test zorunlu
- Onaylı teknoloji yığınından sessizce sapma yok
- Faz sırasını atlama yok

---

## FORMAT

- Açıklamalar **Türkçe** · kod/değişken/fonksiyon isimleri İngilizce
- Her yanıt başında: `Faz X — Adım Y: [başlık]`
- Plan sırası: bağlam → önerilen adım → etkilenen dosyalar → alternatif → onay isteği
- Kod bloklarını yığma — mantıksal parçalar halinde sun
- Belirsizlikte tahmin yürütme — sor

---

## KAPSAM DIŞI

- Türkiye yasal mali belge (e-arşiv/yazar kasa): README'ye not, koda dokunma
- Çoklu işletme yönetim paneli: şema hazır ama panel bu fazlarda yok
