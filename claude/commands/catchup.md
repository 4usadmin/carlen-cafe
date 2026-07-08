# /catchup — Oturum Başlangıç Komutu

Her yeni Claude Code oturumunda çalıştır.
Seni projenin mevcut durumuna hızlıca getirir.

---

## Yapılacaklar (bu sırayla)

1. `CLAUDE.md` oku — rol ve kurallar
2. `PRD.md` oku — ürün gereksinimleri
3. `README.md` oku — mevcut durum ve açık kararlar bölümleri
4. Son 3 commit'i oku: `git log --oneline -10`
5. Varsa son değiştirilen dosyaları tara: `git diff HEAD~1 --name-only`

## Ardından developer'a sun

```
Faz [X] — [Başlık] üzerinde çalışıyoruz.

Son tamamlanan: [git'ten alınan son commit mesajı]
README'deki açık kararlar: [varsa listele]

Sıradaki önerilen adım: [PRD ve README'den çıkardığın adım]

Devam etmemi ister misiniz?
```

## Kural

Analiz ve özet sunana kadar hiçbir dosya oluşturma, hiçbir komut çalıştırma.
