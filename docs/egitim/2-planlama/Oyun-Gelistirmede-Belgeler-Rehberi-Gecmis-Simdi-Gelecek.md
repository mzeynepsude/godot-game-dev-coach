# Oyun Geliştirmede Belgeler Rehberi

Geçmiş, şimdi ve gelecek: hangi bilgi hangi belgeye yazılır?

**Neden önemli?** Her belge tek bir zamanı anlatırsa aradığını hemen bulursun. Eski kural, yeni kural ve gelecek fikirleri aynı belgede durursa hangisinin geçerli olduğu karışır.

## 1. Hangi belge hangi soruyu cevaplar?

| Zaman | Belge | Cevapladığı soru |
| --- | --- | --- |
| **Geçmiş** | **Geliştirme günlüğü (devlog)** | Hangi gün ne yaptık? |
| **Geçmiş** | **Karar kaydı (decision log)** | Neyi, neden seçtik? Neden vazgeçtik? |
| **Geçmiş** | **Sürüm notları (changelog)** | Bu sürümde oyuncu için ne değişti? |
| **Şimdi** | **GDD, hikâye belgeleri** | Oyunun geçerli kuralları ne? |
| **Şimdi** | **Sprint, oturum notu** | Şu an ne yapıyoruz, nerede kaldık? |
| **Gelecek** | **Yol haritası (roadmap)** | Sırada hangi büyük aşamalar var? |
| **Gelecek** | **Backlog** | Belki sonra yapacağımız fikirler neler? |

## 2. Bir karar değişince ne yapılır?

- **GDD: yalnızca yeni kural.** “Oyuncu 1 kez zıplar.” Eski kuralı silersin; “eskiden 2 idi” yazmazsın.
- **Günlük: eskisi ve nedeni.** “Çift zıplama kaldırıldı (2 → 1). Neden: bölümler fazla kolaydı.” Üç ay sonra aynı fikir gelirse nedenini burada bulursun.

## 3. Klasör ağacı

| Zaman | Yer | Ne tutar? |
| --- | --- | --- |
| **Şimdi** | `production/session-state/active.md` | Nerede kaldık? |
| **Şimdi** | `docs/GDD.md` | Oyunun bugünkü kuralları |
| **Şimdi** | `docs/SPRINT_02.md` | Bu haftanın işleri |
| **Gelecek** | `docs/ROADMAP.md` | Gelecek aşamalar |
| **Gelecek** | `docs/BACKLOG.md` | Sonraya bırakılan fikirler |
| **Geçmiş** | `production/devlog.md` | Yapılanlar, kararlar, nedenleri |
| **Geçmiş** | `docs/history/sprints/` | Biten sprintler |

Tek kişilik oyunda geliştirme günlüğü ile karar kaydı tek dosyada durabilir: `devlog.md`. Her belgeyi ilk gün açma; ihtiyaç olunca aç.

## 4. Sürüm numarası ne anlatır? (bilgi için)

| Sürüm | Ne anlatır? |
| --- | --- |
| 0.1.0 | İlk oynanabilir deneme |
| 0.2.0 | Yeni özellik eklendi, örneğin envanter |
| 0.2.1 | Yalnızca hata düzeltildi |
| 1.0.0 | Oyunun ilk tam sürümü |
| 1.1.0 | Çıkıştan sonra yeni bölüm eklendi |

**Büyük değişiklik . yeni özellik . hata düzeltmesi.** Yaygın bir yöntemdir, stüdyolar farklı kullanabilir. Numaraya takılma: oyunu başkalarıyla paylaşana kadar gerekmez.

## Godot Game Dev Coach ile kullanım

**“Günü sonlandır”** deyince koç günün kaydını hazırlar ve eskiyen belgeleri güncellemeyi önerir. **“Devam et”** deyince planı ve son üç günlük kaydını okur, sıradaki adımı söyler.
