# Oyun Geliştirmede Önceliklendirme Rehberi

Oyun Sektörü Standartları: MoSCoW (GDD & Milestone) ve P0 / P1 / P2 (Sprint & Bug Takibi)

**Neden önemli?** Oyun geliştirirken en sık yapılan hata her fikri aynı anda yapmaya çalışmaktır (_scope creep_). Profesyonel indie ve AAA stüdyolar (Jira, HacknPlan, Linear vb.) kapsamı yönetmek için iki sade standart kullanır: **MoSCoW** ve **P0 / P1 / P2**.

## 1. GDD ve Milestone Kapsamı İçin: MoSCoW Yöntemi

| Seviye | Ne Anlama Gelir? | Godot 4 Oyun Örneği |
| --- | --- | --- |
| **Must-Have** | Olmazsa oyun veya o milestone **çalışmaz**. İlk oynanabilir sürüm (MVP) için şarttır. | Oyuncu hareketi (`CharacterBody2D`), temel zıplama/saldırı, 1 test sahnesi ve kazanma/kaybetme döngüsü. |
| **Should-Have** | Önemlidir ama süre yetmezse oyunu bozmadan bir sonraki sprinte kayabilir. | Basit HUD (can/skor barı), temel ses efektleri, duraklatma (Pause) menüsü. |
| **Could-Have** | Vakit kalırsa eklenen cila ve ekstra keyif detaylarıdır. | Ekran sarsıntısı (screen shake), parçacık efektleri, ekstra karakter rengi. |
| **Won't-Have** (bu fazda) | Kapsam taşmasını önlemek için **bilinçli olarak** bu aşamada dışarıda bırakılan fikirler (Backlog'a alınır). | Çok oyunculu (multiplayer), 10 farklı boss, kozmetik mağazası, devasa yetenek ağacı. |

## 2. Sprint Görevleri ve Bug Takibi İçin: P0 / P1 / P2

| Öncelik | Ne Anlama Gelir? | Örnek Görev / Hata |
| --- | --- | --- |
| **P0 • Blocker** | **Kritik:** Oyunu kıran, çökerten hata veya çekirdek döngüyü engelleyen görev. Her şeyden önce çözülür. | `F5` ile açınca oyun çöküyor; oyuncu zeminden aşağı düşüyor; ana mekanik çalışmıyor. |
| **P1 • Yüksek** | Bu sprintin ana hedefi olan görevler. Sprint bitiminde tamamlanması beklenir. | İlk gri kutu bölümün (`test_arena.tscn`) ve düşman devriye hareketinin eklenmesi. |
| **P2 • Normal** | Cila, küçük iyileştirme veya kozmetik işler. Vakit kalırsa yapılır, yoksa sonraki sprinte aktarılır. | Kamera yumuşatma ayarı, buton üzerine gelince ses çalması, küçük görsel hizalama. |

## Hangisini ne zaman kullanmalı?

- **Büyük resim, GDD, milestone planlarken:** `MoSCoW`
- **Haftalık sprint görevlerinde ve bug listesinde:** `P0 / P1 / P2`

## Altın kural (ilk oyun için)

Önce tüm **Must-Have** ve **P0** işleri bitirip `F5` ile oynanabilir bir çekirdek çıkar. Cila (`Could-Have` / `P2`) her zaman sonra gelir!

## Godot Game Dev Coach ile Otomatik Kullanım

**Godot Game Dev Coach** eklentisi GDD oluştururken otomatik **MoSCoW** kapsam kalkanı, haftalık sprint planlarken de **P0 / P1 / P2** öncelik etiketleri kullanır.

Kurulum: `agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach`
