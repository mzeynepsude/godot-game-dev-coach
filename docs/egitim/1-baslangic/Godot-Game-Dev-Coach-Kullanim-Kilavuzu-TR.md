# Godot Game Dev Coach — Hızlı Kullanım Kılavuzu

7 Koçluk Modu, Örnek Komutlar ve Tek Satırlık Kurulum • Google Antigravity & Claude Code

**Nasıl çalışır?** Mod numarası ezberlemene gerek yok — sohbette sadece **"Koç"** (veya **"Coach"**) diye seslen ya da ne yapmak istediğini normal Türkçe yaz. İlk açılışta koçluk isteyip istemediğini sorar; _Hayır_ dersen o sohbet boyunca uyku moduna geçip hiç karışmaz.

## Koçun 7 Temel Modu

| Mod | Ne Yapar? | Örnek Sohbet Cümlesi |
| --- | --- | --- |
| **Mod 1:** GDD & Modüler GDD Vault | 2–3 kısa soruyla oyun fikrini netleştirir; tek dosya `GDD.md` veya GameScrye ilhamlı modüler `docs/gdd/` Vault ve **MoSCoW** kapsam kalkanı çıkarır. | _"Sıfırdan bir 2D oyun tasarlayalım, bana sorular sorarak GDD çıkaralım."_ |
| **Mod 2:** Yol Haritası & Sprint | Oyunu 4 aşamaya (Greybox → Vertical Slice → Alpha → Beta) ve **P0 / P1 / P2** öncelikli 1–2 haftalık sprint görevlerine böler. | _"Haftada 6 saatim var, oyunum için yol haritası ve ilk sprint planını yap."_ |
| **Mod 3:** Senaryo & Canon Denetimi | `[CANON]` / `[DRAFT]` ayrımı yapar, karakter/evren kartı çıkarır ve yeni sahnelerde **4 boyutlu çelişki kontrolü** (❌ / ⚠️ / ✅) uygular. | _"Bu yeni diyaloğu mevcut lore dosyalarımla karşılaştır, çelişki var mı bak."_ |
| **Mod 4:** Adım Adım Godot 4 Geliştirme | Klasör/sahne ağacı (`snake_case` / `PascalCase`), tipli GDScript, _Call Down / Signal Up_, **F5** testi ve çalışan adımda **Git** yedeğiyle oyunu birlikte yapar. | _"Sprint 1'deki oyuncu hareketi sahnesini adım adım birlikte kuralım."_ |
| **Mod 5:** Hata Ayıklama & Oturum Notu | Hatanın nedenini öğreterek çözer, sprint durumunu günceller ve sohbet uzadığında kısa bir oturum notuyla (`active.md`) temiz devir yapar. | _"Karakter zıplarken hata veriyor, sebebini anlatıp düzeltelim."_ |
| **Mod 6:** Godot + AI Kurulum & Güncelleme | Eksik Node.js/Git, `godot-tools` (port `6005`), Godot MCP, 7 çekirdek Godot 4 skill'i ve Asset Store eklentilerini kurar; istenince kendini günceller. | _"Godot + AI kurulumumu yap" / "Koç eklentisini güncelle."_ |
| **Mod 7:** Playtest & İlk Yayın | Oynanabilir sürüm hazır olduğunda yaklaşık beş kişilik sessiz playtest, temel cila, Godot 4 export testi ve sade **itch.io** paylaşım listesinde rehberlik eder. | _"İlk prototipim bitti, export alıp itch.io'da nasıl paylaşabilirim?"_ |

**Kurulum ve güncelleme (Antigravity):** tek komutla kur veya en son sürüme güncelle:

```
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach
```

**Claude Code için kurulum:** evrensel Agent Skills CLI ile kur:

```
npx -y skills add mzeynepsude/godot-game-dev-coach --agent claude-code -g -y
```
