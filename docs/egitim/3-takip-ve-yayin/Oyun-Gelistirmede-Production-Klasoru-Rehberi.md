# Production Klasörü Rehberi

Oyunun kendisi değil, oyunu yapma işinin takibi

**Production ne demek?** Oyunun nasıl ve ne zaman yapılacağını yöneten iş alanı. Sorumlusuna **producer (yapımcı)** denir. Tek kişilik ekipte producer da sensin.

**Klasör zorunlu mu?** Hayır, ilk devlog kaydı ya da oturum notuyla açılır. Ama devlog tutuyorsan yeri her projede aynıdır: `production/devlog.md`

## 1. Producer neyi takip eder?

| Ne takip edilir? | Nerede durur? | Cevapladığı soru |
| --- | --- | --- |
| **Yapılacak işler ve öncelikleri** | `yapilacaklar.md` | Sırada ne var, hangisi önce? |
| **Büyük iş paketleri (epic)** | `epics/` | Hangi büyük parçayı yapıyoruz? |
| **Test sonuçları ve kanıtları** | `qa/` | Çalıştığını nereden biliyoruz? |
| **Yapılanlar ve kararlar** | `devlog.md` | Ne yaptık, neden? |
| **Oturum notu** | `session-state/` | Nerede kaldık? |

## 2. Hangi klasör ne için?

| Klasör | Cevapladığı soru |
| --- | --- |
| `design/` | Oyun nasıl olacak? |
| `scripts/` `scenes/` `assets/` | Oyunun kendisi |
| `production/` | Bu işi nasıl yürütüyoruz? |
| `archive/` | Eski sürümler nasıldı? |

## 3. Hangi belge nerede durur?

**Claude Code Game Studios (CCGS)**, büyük oyunlar için hazır bir stüdyo düzenidir. Kullanıyorsan bazı belgelerin yeri değişir; devlog'unki ve oturum notununki değişmez.

| Belge | CCGS yoksa | CCGS varsa |
| --- | --- | --- |
| **Devlog** | `production/devlog.md` | `production/devlog.md` |
| **Nerede kaldık notu** | `production/session-state/active.md` | `production/session-state/active.md` |
| **Oyunun kuralları (GDD)** | `docs/GDD.md` | `design/gdd/` |
| **Bu haftanın işi (sprint)** | `docs/SPRINT_02.md` | `production/sprints/` |
| **Yol haritası** | `docs/ROADMAP.md` | `production/milestones/`, `production/epics/` |

## 4. Düzeni koruyan kurallar

- **Her dosya tek soruyu cevaplar.** İki soruya cevap vermeye başlarsa böl.
- **Görevler göreve, devlog zamana göre ayrılır.** Uzun projede devlog'u aylara böl: `devlog/2026-12.md`
- **Boş klasör açma.** Küçük oyunda `devlog.md` tek başına yeter; öbürleri iş büyüdükçe gelir.
- `.gdignore` **ekle.** Godot bu klasörü içe aktarmaya çalışmaz.

## 5. Bu bir sektör standardı mı?

Hayır. Takip işi her ekipte vardır, ama klasör adı ortak bir kural değildir. Birçok ekip bunun için Jira, Trello ya da Notion kullanır. Buradaki düzen, takibi oyunla birlikte Git'te tutmak isteyenler için bir öneridir.

**“Production” başka ne demek?** Oyunda ön yapımdan sonraki **yapım aşaması**; web dünyasında ise kullanıcıların gördüğü **canlı sürüm**.

## Godot Game Dev Coach ile kullanım

**“Günü sonlandır”** deyince koç devlog'a o günün kaydını ekler.

**“Devam et”** deyince planı ve son kayıtları okur, sıradaki adımı söyler.
