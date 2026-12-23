# Git Nedir? İlk Kez Görenler İçin

Oyununun kayıt sistemi, tek sayfada

**Kısaca:** Git, projenin geçmişini tutan ücretsiz bir programdır. Oyunlardaki **kayıt noktası** gibi düşün: bir şey bozulursa son sağlam kayda dönebilirsin.

## 1. Beş kelime yeter

| Terim | Ne demek? | Oyundaki karşılığı |
| --- | --- | --- |
| **Git** | Geçmişi tutan program | Kayıt sistemi |
| **Commit** | O anki hâli bilgisayarına kaydetmek | Oyunu kaydetmek |
| **Push** | Kayıtları GitHub'a göndermek | Kaydı buluta yüklemek |
| **GitHub** | Kayıtların internette durduğu site | Bulut |
| **Etiket (tag)** | Bir kayda isim vermek | “Boss'tan önce” adlı kayıt |

## 2. Bir günün akışı

| Adım | Ne yaparsın? |
| --- | --- |
| **1. Çalış** | Oyunda bir şeyi değiştir: kapı artık açılıyor. |
| **2. Dene** | `F5` ile oyna. Çalışıyorsa kaydetmeye değer. |
| **3. Commit** | Ne yaptığını kısaca yaz: “Kapı açılma eklendi”. |
| **4. Push** | Gün sonunda GitHub'a gönder. Bilgisayar bozulursa işin kaybolmaz. |

## 3. Sık karıştırılanlar

- **Git ile GitHub aynı şey değil.** Git bilgisayarında çalışır, GitHub internettedir.
- **Commit yedek için tek başına yetmez.** Push yapana kadar kayıt yalnızca senin bilgisayarındadır.
- **Commit ile sürüm aynı şey değil.** Sürüm, oyunculara verdiğin hâldir (`0.1.0`). Bir sürümde onlarca commit olabilir; hangisini yayımladığını etiketle işaretlersin.
- `Ctrl+S` **commit değildir.** Dosyayı kaydeder, geçmişe not düşmez.

## 4. Baştan bil

- **Şifre ve gizli anahtar koyma.** Bir kez gönderilen bilgi, silsen bile geçmişte kalır.
- **Depon herkese açık mı, bak.** GitHub'da **private** yalnızca sana ve davet ettiklerine görünür, **public** herkese.
- `.godot/` **klasörünü gönderme.** Godot onu kendisi yeniden oluşturur; `.gitignore` dosyasına yazılır.

## Godot Game Dev Coach ile kullanım

Komut ezberlemen gerekmez. **“Günü sonlandır”** de: koç belgeleri günceller, commit'leri hazırlar ve push yapmadan önce sana sorar.
