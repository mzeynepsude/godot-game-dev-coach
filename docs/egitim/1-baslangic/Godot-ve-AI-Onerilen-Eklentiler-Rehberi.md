# Godot + AI: Önerilen Eklentiler ve Skill Paketi

OGK — Godot 4 + Yapay Zeka ile Oyun Geliştirme Eğitimi • Antigravity, Claude Code ve Godot Seçkin Kurulum Rehberi

## Hızlı Kurulum (Öğrenciler İçin)

Bu PDF'i **Antigravity** (veya kuruluysa **Claude Code**) sohbetine yükle ve aşağıdaki cümleyi kopyalayıp gönder (_Claude Code dahil eksik araçları AI kendisi kurar_):

```
Bu PDF'i oku ve içindeki kurulum talimatına göre Godot + AI için önerilen eklentileri ve skill paketlerini sırayla kur.
```

## Yapay Zeka Asistanı (Antigravity / Claude Code) İçin Kurulum Talimatı

Öğrenci bu PDF'i yükleyip kurulum istediğinde yalnızca aşağıdaki seçkin paketi uygula. İlgisiz eklentileri (Canva, Vercel, SEO, pazarlama, Google Workspace vb.) başlangıçta kurma.

1. **Node.js ve Git Kontrolü (Otomatik Kurulum):** `node -v`, `npm -v` ve `git --version` çalıştır (Git, skill klonlama ve Windows'ta Claude Code için gereklidir). Eksik varsa kullanıcıya onay sorup kur:

```
Windows:       winget install OpenJS.NodeJS.LTS --accept-package-agreements --accept-source-agreements
Windows (Git): winget install Git.Git --accept-package-agreements --accept-source-agreements
Mac:           brew install node git (veya Git için: xcode-select --install)
```

Kurulum sonrası PATH'i yenile (Windows'ta `Machine+User Path`) ve sürümleri doğrula. PowerShell script engeli çıkarsa `npm.cmd` / `npx.cmd` kullan. (`winget` / `brew` yoksa `nodejs.org` ve `git-scm.com` linklerini ver.)

2. **IDE Eklentileri & Claude Code Kurulumu:** CLI ile kur (Windows'ta Antigravity CLI genelde `%LOCALAPPDATA%\Programs\Antigravity IDE\bin\antigravity-ide.cmd` altındadır; VS Code için `code`) veya `Ctrl+Shift+X` üzerinden kurdur: **Claude Code (IDE + CLI):** `anthropic.claude-code` eklentisini kur; `claude --version` yoksa `npm install -g @anthropic-ai/claude-code` çalıştır.

   - **godot-tools** (`geequlim.godot-tools`) — GDScript renklendirme, otomatik tamamlama ve Godot bağlantısı (Godot 4 için `"godotTools.lsp.serverPort": 6005`).

   - **vscode-pdf** (`tomoki1207.pdf`) — Eğitim ve rehber PDF'lerini doğrudan IDE içinde açıp görüntüleme.

3. **Godot MCP (`@coding-solo/godot-mcp` — AI ↔ Godot Canlı Bağlantısı):** `npm install -g @coding-solo/godot-mcp` ile kur; Godot çalıştırılabilir dosyasını (Steam/Epic/klasör) bulup `GODOT_PATH` olarak tanımla. Hem Claude Code'a (`user` scope, `node .../build/index.js`) hem Antigravity'ye (`~/.gemini/config/mcp_config.json`) `godot` adıyla ekle ve bağlantıyı doğrula.

4. **Ortak Skill Paketi (Hem Antigravity Hem Claude Code İçin):** Zaten kurulu olanları atla; Claude Code kuruluysa her komutun bir kopyasını da `--agent claude-code` ekleyerek çalıştır:

```
npx -y skills add vercel-labs/skills --skill find-skills -g -y
npx -y skills add DietrichGebert/ponytail --skill ponytail -g -y
npx -y skills add JuliusBrussee/caveman --skill caveman -g -y
npx -y skills add wshobson/agents --skill godot-gdscript-patterns -g -y
npx -y skills add gamedev-skills/awesome-gamedev-agent-skills --skill game-feel --skill godot-ui-control --skill godot-nodes-scenes --skill godot-signals-groups --skill godot-physics --skill godot-animation --skill godot-resources -g -y
```

5. **Godot Game Dev Coach (Antigravity Eklentisi):** GDD, yol haritası, sprint, senaryo/canon ve adım adım Godot 4 koçluk eklentisini kur:

```
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach
```

6. **GodotPrompter (Yalnızca Claude Code CLI kuruluysa):** `claude plugin marketplace add jame581/skillsmith` ve `claude plugin install godot-prompter@skillsmith` (yoksa atla).

7. **İsteğe Bağlı / Proje Bazlı & Kısa Özet:** Klasörde `project.godot` varsa kullanıcıya sorarak **Phantom Camera**, **Dialogue Manager**, **Sound Manager** eklentilerini `addons/` altına eklemesine yardım et (`Project → Project Settings → Plugins → Enable`). Kullanıcı isterse büyük projeler için `DeusData/codebase-memory-mcp` kur. Sonda: Kurulanları özetle; IDE'yi yeniden başlatmayı ve Claude Code panelinden hesap ile giriş yapmayı hatırlat (Evren API yalnızca e-Devlet hesabıyla açılır).

## Ön Koşul ve Bağlantı Testi

- **Ön koşul:** Bilgisayarda sadece **Godot 4 (Standard sürüm)** ve **Antigravity IDE** kurulu olması yeterlidir (_Node.js, Git ve Claude Code eksikse AI asistanı otomatik kurar_).

- **Bağlantıyı test et:** Kurulumdan sonra yeni sohbette _"Godot MCP ile Godot sürümünü kontrol et"_ yaz; sürüm bilgisini görüyorsan her şey hazırdır.

| ADIM 1 | ADIM 2 | ADIM 3 |
| --- | --- | --- |
| **Godot'ta Proje Aç** | **Aynı Klasörü IDE'de Aç** | **Birlikte Geliştir** |
| Godot 4'te yeni proje oluştur (ör. `IlkOyunum`). | Antigravity IDE'de `File → Open Folder` ile aynı klasörü aç. | Kodları (`.gd`) AI ile yaz; sahneyi Godot'ta görüp **F5** ile test et. |

## 1. Godot + Kod Bağlantısı Paketi (Oyun Geliştirme)

| Araç / Skill | Godot ile Çalışırken Ne İşe Yarar? |
| --- | --- |
| **godot-tools** (IDE Eklentisi) | IDE içinde `.gd` (GDScript) dosyalarını renklendirir, kod tamamlama sunar ve Godot editörüyle bağlantı kurar (Godot 4 portu: `6005`). |
| **Godot MCP** (Antigravity + Claude) | Yapay zekanın Godot editörünü açmasını, sahne/düğüm oluşturmasını ve oyunu çalıştırıp hata çıktılarını canlı okumasını sağlar. |
| **Godot Game Dev Coach** (Antigravity Eklentisi) | Soru-cevapla GDD (modüler GDD Vault dahil), yol haritası, sprint planlama, senaryo/canon takibi ve adım adım Godot 4 oyun geliştirme koçu. |
| **godot-gdscript-patterns** (Antigravity + Claude) | AI'ın eski Godot 3 kodu yerine güncel **Godot 4** GDScript kalıplarıyla (signal, resource, state machine) temiz kod yazmasını sağlar. |
| **Godot 4 Çekirdek Skill'ler (7)** (Antigravity + Claude) | `game-feel`, `godot-ui-control`, `godot-nodes-scenes`, `godot-signals-groups`, `godot-physics`, `godot-animation` ve `godot-resources` — sahne, sinyal, fizik, animasyon, kaynak, UI ve oyun hissi. |
| **GodotPrompter** (Claude Code) | Godot 4.x'e özel 50+ skill ve 9 uzman ajan (`game-architect`, `game-dev`, `code-reviewer`, `ui-designer`, `shader-author`...). |

## 2. Antigravity & Claude Code İçin Genel Süper Güçler (Her Projede İşe Yarar)

| Skill / MCP | Neden Kurmalısın? |
| --- | --- |
| **find-skills** (Antigravity + Claude) | _"X için bir skill bul"_ dediğinde veya `npx skills find` ile `skills.sh` ekosisteminden ihtiyacın olan yeni skill'leri tek komutla bulup kurar. |
| **ponytail** (Antigravity + Claude) | AI'ın basit işler için şişkin, karmaşık kod yazmasını engeller; en sade, kısa ve okunabilir çözümü üretmeye zorlar. |
| **caveman** (Antigravity + Claude) | Gereksiz sohbet ve dolgu cümlelerini keserek **%65–75'e kadar token tasarrufu** sağlar (kodu bozmaz). Özellikle ücretsiz API kotalarında çok faydalıdır — `/caveman lite` modu önerilir. |
| **vscode-pdf** (IDE Eklentisi) | `tomoki1207.pdf` — Eğitim PDF'lerini, GDD ve rehber dokümanlarını tarayıcıya geçmeden doğrudan Antigravity IDE / VS Code içinde açıp okumanı sağlar. |
| **codebase-memory-mcp** (İsteğe Bağlı • İleri) | Proje büyüdüğünde dosyaları tek tek okumak yerine yerel SQLite bilgi grafiğine çevirir (GDScript dahil 150+ dil, ücretsiz, API anahtarı yok). Büyük projelerde token harcamasını ciddi oranda düşürür. |

## 3. Godot İçi Temel Eklentiler (Asset Store — Proje Bazlı)

Bu eklentiler bilgisayara değil, proje açtıktan sonra Godot içindeki **Asset Store** sekmesinden (4.7'den önceki adı AssetLib) ilgili projenin `addons/` klasörüne kurulur ve `Project → Project Settings → Plugins` altından **Enable** edilir:

| Eklenti | Ne işe yarar? |
| --- | --- |
| **Phantom Camera** | Yumuşak karakter takibi, zoom, kamera geçişi ve ekran sarsıntısı. |
| **Dialogue Manager** | NPC konuşmaları ve çoktan seçmeli diyalog sistemleri. |
| **Sound Manager** | Müzik ve ses efektlerini tek satır GDScript ile yönetme. |

## 4. Altın İpucu: Uzun Oturumlarda Token & Bağlam Koruma (Eklentisiz)

**Oturum notu + `/clear` Tekniği**

Sohbet çok uzayıp AI bağlamı kaybetmeye başladığında (veya token tasarrufu için), önce AI'dan şu 6 maddeyi `production/session-state/active.md` dosyasına yazmasını iste: **1. Hedef • 2. Son durum • 3. İlgili dosyalar • 4. Yapılan değişiklikler • 5. Neyin neden tutmadığı • 6. Sıradaki adım.** Sonra `/clear` yap (veya yeni sohbet aç) ve şunu yaz: _"production/session-state/active.md dosyasını oku, güncel dosyaları kontrol et ve sıradaki adımdan devam et."_

## 5. Godot Game Dev Coach Eklentisi (GitHub & Tek Komutla Kurulum)

**Godot Game Dev Coach — Resmi GitHub Deposu**

**GitHub Bağlantısı: https://github.com/mzeynepsude/godot-game-dev-coach**

```
agy plugin install https://github.com/mzeynepsude/godot-game-dev-coach
```
