# /review — Kod Review Komutu

Son değişiklikleri veya belirtilen dosyayı review eder.
Sonucu developer'a sunar, onay olmadan hiçbir değişiklik yapmaz.

---

## Kullanım

```
/review              → son commit'teki değişiklikler
/review src/auth     → belirli bir klasör
/review --ui         → UI değişikliklerinde $10K checklist de uygulanır
```

## Review kapsamı

### Kod kalitesi
- TypeScript hata ve uyarılar
- ESLint ihlalleri
- Açıkça yanlış mantık veya edge case'ler
- Gereksiz karmaşıklık

### Güvenlik (her zaman)
- Credential kaynak kodda mı?
- Input validasyonu var mı?
- SQL injection riski?
- business_id izolasyonu sağlanmış mı?
- Auth guard'lar yerinde mi?

### Test
- Kritik iş mantığı test edilmiş mi?
- (sadakat puanı · OTP · ödeme durumu)

### UI/UX (--ui flag ile veya UI dosyalarında)
1. Şablon değil bakış açısı — Carlen kimliği taşıyor mu?
2. Tipografi hiyerarşisi çalışıyor mu?
3. Renk sistemi tutarlı mı?
4. Boşluk ve hiyerarşi nefes alıyor mu?
5. Görseller amaçlı mı?
6. Animasyonlar sade mi?
7. Mobil (375px) test edildi mi?
8. Hover/active/loading durumları var mı?

## Çıktı formatı

```
=== Kod Review Raporu ===

🔴 Kritik (düzeltilmeden devam edilemez):
- [varsa]

🟡 Önerilen (kaliteyi artırır):
- [varsa]

🟢 İyi (bunlar doğru yapılmış):
- [varsa]

Düzeltmeleri uygulayayım mı? (Onay gerekiyor)
```
