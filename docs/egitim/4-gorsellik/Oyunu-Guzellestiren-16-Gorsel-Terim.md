# Oyunu Güzelleştiren 16 Görsel Terim

“Oyunum çok basit duruyor” dediğinde neyin eksik olduğunu bulmak için

**Neden terimleri bilmelisin?** “Gerçekçi yap” demek neyin eksik olduğunu söylemez. Her terim tek bir sorunu çözer. Adını bilirsen tam istediğini söylersin.

**Hepsi gerekli mi?** Hayır. Oyununa bak, eksik olanı seç, tek tek uygula.

## 1. Biçim: sahnede ne var?

| Terim | Ne yapar? | Ne zaman gerekir? | Godot'da |
| --- | --- | --- | --- |
| **1. Displacement** (yüzey kabartma) | Yüzeyi gerçekten oynatır: su dalgalanır, zemin engebeli olur | Su ya da zemin kâğıt gibi düzse | Vertex shader |
| **2. 3B model** (Blender) | Kutuların yerine gerçek biçim koyar | Nesnenin ne olduğu uzaktan anlaşılmıyorsa | `.glb` dosyası |
| **3. Instancing** (çoğaltma) | Aynı ağacı ya da kayayı az maliyetle çok sayıda çizer | Sahne boşsa | `MultiMeshInstance3D` |

## 2. Malzeme: neyden yapılmış?

| Terim | Ne yapar? | Ne zaman gerekir? | Godot'da |
| --- | --- | --- | --- |
| **4. Procedural texture** (formülle üretilen doku) | Resim dosyası olmadan leke, damar, pürüz deseni üretir | Yol, duvar ya da zemin tek düz renkse | `NoiseTexture2D` ya da shader |
| **5. Normal map** (normal haritası) | Modeli değiştirmeden çatlak, pul, kumaş dokusu varmış gibi gösterir | Yüzeyler plastik gibi pürüzsüzse | `StandardMaterial3D` → Normal Map |
| **6. PBR** (fiziksel tabanlı malzeme) | Işığın yüzeyde nasıl davranacağını belirler: roughness matlık, metallic metal olup olmadığı | Taş, kumaş ve metal aynı görünüyorsa | `StandardMaterial3D` → Roughness, Metallic |

## 3. Işık: nasıl aydınlanıyor?

| Terim | Ne yapar? | Ne zaman gerekir? | Godot'da |
| --- | --- | --- | --- |
| **7. Shadow map** (gölge) | Işığın gölgesini düşürür, nesneler yere basar | Nesneler havada duruyor gibiyse | `DirectionalLight3D` → Shadow |
| **8. Ambient occlusion** (köşe gölgesi) | Köşeleri ve nesnelerin değdiği yerleri hafifçe karartır | Köşeler fazla aydınlıksa | `WorldEnvironment` → SSAO |
| **9. HDRI** (360° gökyüzü görüntüsü) | Hem gökyüzü olur hem sahneyi aydınlatır | Gökyüzü tek renkse, ışık yapaysa | `WorldEnvironment` → Sky |
| **10. Emissive** (kendinden parlama) | Pencere, tabela, kristal gibi yüzeyleri karanlıkta parlatır | Gece sahnesinde ışık kaynakları sönükse | `StandardMaterial3D` → Emission |
| **11. Reflection** (yansıma) | Işıkları ve nesneleri suda, ıslak yolda, metalde gösterir | Islak ya da parlak zemin mat duruyorsa | `ReflectionProbe` ya da `WorldEnvironment` → SSR |

## 4. Hava ve son rötuş

| Terim | Ne yapar? | Ne zaman gerekir? | Godot'da |
| --- | --- | --- | --- |
| **12. Atmospheric scattering** (uzaklık pusu) | Uzaktakileri gökyüzü rengine karıştırır, derinlik verir | Uzak dağ yakındaki taş kadar netse | `WorldEnvironment` → Fog |
| **13. Volumetric fog** (hacimli sis) | Havada asılı sis yapar, içinden geçen ışık huzme gibi görünür | Fener ya da pencere ışığı havada iz bırakmıyorsa | `WorldEnvironment` → Volumetric Fog |
| **14. Particle system** (parçacıklar) | Toz, kıvılcım, su sıçraması yapar | Hareket iz bırakmıyorsa | `GPUParticles3D` |
| **15. Bloom** (ışık taşması) | Parlak ışıkların çevresine hale ekler | Lamba ve güneş sönük duruyorsa | `WorldEnvironment` → Glow |
| **16. Color grading** (renk ayarı) | Bütün görüntünün rengini ve kontrastını birlikte ayarlar | Her şey yerinde ama renkler uyumsuzsa | `WorldEnvironment` → Adjustments |

## 5. Birbirine karışanlar

- **Displacement mı, normal map mi?** Displacement biçimi gerçekten değiştirir. Normal map yalnızca ışıkla kandırır, yandan bakınca yüzey yine düzdür.
- **Gölge mi, ambient occlusion mı?** Gölge bir ışıktan düşer ve yönü vardır. Ambient occlusion köşelerdeki hafif karartıdır, yönü yoktur.
- **Emissive mi, bloom mu?** Emissive yüzeyin kendisini parlatır. Bloom çevresine hale ekler. Emissive tek başına yanındaki duvarı aydınlatmaz: yanına bir ışık koy.
- **Uzaklık pusu mu, volumetric fog mu?** Pus uzaktakileri soldurur. Volumetric fog ışık huzmelerini gösterir.
- **Bloom mu, color grading mi?** Bloom yalnızca parlak yerleri etkiler. Color grading bütün görüntüyü etkiler.

## 6. Sırayı koruyan kurallar

- **Önce eğlence.** Oyun gri kutularla eğlenceli değilse güzel görüntü onu kurtarmaz.
- **Önce biçim, en son renk.** Bloom ve renk ayarı, boş sahneyi ya da kötü modeli gizlemez.
- **Her seferinde tek adım.** Aynı kameradan önce ve sonra görüntüsü al, karşılaştır.
- **Hızı ölç.** Oyun yavaşladıysa o adımı hafiflet.
- **Tarzını seç.** Low-poly ya da çizgi film tarzında normal map çoğu zaman gerekmez.

## 7. Her yerde çalışır mı?

Godot görüntüyü üç yöntemden (renderer) biriyle çizer. Web oyunları her zaman Compatibility kullanır.

| Özellik | Forward+ | Mobile | Compatibility |
| --- | --- | --- | --- |
| **Ambient occlusion (SSAO)** | Var | Yok | Var, sade hâli |
| **Volumetric Fog, SSR** | Var | Yok | Yok |
| **ReflectionProbe** | Var | Var, model başına en çok 8 | Var, model başına en çok 2 |
| **Fog, Adjustments** | Var | Var | Var |
| **Glow (bloom)** | Var | Var, farklı görünür | Var, ayarı daha az |

## Godot Game Dev Coach ile kullanım

**“Oyunum çok basit duruyor”** deyince koç eksik olan adımı bulmana yardım eder.

**“Normal map ne demek?”** deyince terimi kendi oyunundan bir örnekle anlatır.

*Godot 4.8 belgeleriyle kontrol edildi. Terimler ve sıra, [@cizirt](https://www.instagram.com/cizirt/) ve [@dablabs.ai](https://www.instagram.com/dablabs.ai/) hesaplarının Instagram videolarından esinlenildi.*
