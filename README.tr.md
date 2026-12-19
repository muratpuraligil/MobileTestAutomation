[🇬🇧 English](README.md) | [🇹🇷 Türkçe](README.tr.md)

---

# 📱 Mobil AI Test Otomasyonu — Ana Rehber ve Mimari
> **Maestro + Appium 2.x + AI Ajanı Tabanlı Mobil Test Otomasyon Çatısı**

[![Yığın: Maestro | Appium 2.x | Python | PowerShell](https://img.shields.io/badge/Y%C4%B1%C4%9F%C4%B1n-Maestro%20%7C%20Appium%202.x%20%7C%20Python%20%7C%20PowerShell-2563EB?style=flat-square)](#)
[![Standart: ISTQB CTFL](https://img.shields.io/badge/Standart-ISTQB%C2%AE%20CTFL-0F766E?style=flat-square)](#)
[![Tür: Dokümantasyon ve Mimari Rehberi](https://img.shields.io/badge/T%C3%BCr-Dok%C3%BCmantasyon%20ve%20Mimari%20Rehberi-059669?style=flat-square)](#)
[![Kod Tabanı: Özel Mülkiyet / Talep Üzerine Demo](https://img.shields.io/badge/Kod%20Taban%C4%B1-%C3%96zel%20M%C3%BClkiyet%20%2F%20Talep%20%C3%9Czerine%20Demo-0F172A?style=flat-square)](#)

Android ve iOS mobil uygulamalar için **Maestro + Appium + AI Ajanı** tabanlı test otomasyon ana şablonudur. Çekirdek motor `framework/` alt modülünde yer alır; bu yapı, yeni mobil projeler için izole test otomasyon repoları üretmek ve test akışlarını deterministik, seçici açısından dayanıklı ve doğrulanabilir biçimde yönetmek üzere tasarlanmıştır.

Kurulum doğrulaması için hazır bir **Demo Uygulama (SauceLabs My Demo App)** senaryosu içerir.

> **Kapsam ve Fikri Mülkiyet Notu:** Bu herkese açık depo, çalışma alanının mimari rehberi ve dokümantasyon vitrinidir. Kaynak betikler ve kurumsal çekirdek motor (`framework/`) özel depolarda tutulmaktadır; talep üzerine teknik mülakatlarda canlı inceleme (walkthrough) yapılabilir.

---

## 1. Çalışma Prensipleri ve Kapsam

* **Analiz, APK/IPA ve Test Verisiyle Otomasyon:** Jira/Xray analiz kayıtları, kabul kriterleri, APK/IPA paketi ve `docs/data.md` verileri okunarak cihazda/emülatörde test koşulur ve tekrar kullanılabilir Maestro `.yaml` senaryoları üretilir.
* **Otomasyon Öncesi Ön Eleme:** Jira/Xray CSV çıktılarında otomasyona uygun olan ve olmayan (manuel/ortam bağımlı) senaryolar ayrıştırılır (`/qa-manual-review`, `tc-convert.py`).
* **Canlı Seçici (Locator) Keşfi:** Ekranda gezinirken `collect` tetikleyicisiyle `id`, `text` ve ilişkisel seçiciler çıkarılıp `docs/ui-testing-catalog.md` kataloğuna kaydedilir.
* **Keşif (Explore) vs. Kararlı Regresyon (Verify):** `flows/explore/` altında self-healing ile akış keşfi yapılır; `flows/verify/` altındaki regresyon akışlarında kırılan adım gizlenmez, ekran görüntüsüyle bulgu olarak raporlanır.
* **Tasarım Karşılaştırması:** Analiz dokümanındaki Figma bağlantılarıyla canlı uygulama ekran görüntüleri karşılaştırılır.
* **Erişilebilirlik (WCAG / a11y) Denetimi:** Tek Appium oturumunda Deque Axe kuralları + erişilebilirlik ağacı denetimi (`/a11y-full-appium`) ve canlı TalkBack doğrulaması (`/a11y-talkback-appium`) yürütülür.
* **Kanıtlı Raporlama:** Ekran görüntülü Markdown özetleri, **Allure HTML** raporları (`/allure-report`) ve **Xray Cloud JSON** çıktıları (`/generate-xray-result`) üretilir.

### Motor Paylaşımı (Maestro vs. Appium)

* **Maestro:** Günlük UI ve fonksiyonel regresyon testlerini yürütür *(normal UI testlerinde Appium çalıştırılması gerekmez)*.
* **Appium 2:** Erişilebilirlik (WCAG / Axe / erişilebilirlik ağacı / canlı TalkBack) taramaları ve `page_source` incelemesi için kullanılır.

### Seçici (Locator) Kuralı

* **Öncelik:** `id:` → `text:` (erişilebilirlik etiketi) → ilişkisel (`below:`, `rightOf:`) → son çare `point:`.
* **Kullanım:** Tıklamada (`tapOn`) `clickable=true` olan elemanın `id:` değeri *(dil/metin değişiminden etkilenmez)*, doğrulamada (`assertVisible`) **`id:` + `text:`** birlikte kullanılır *(doğru alan + doğru değer)*. Bu standart akış yazımının ilk adımında `.claude/skills/locator-standards/SKILL.md` ile uygulanır.

### Koşum Doğrulama (Yalancı PASS Kontrolü)

* **Statik Denetim (`test:audit ▶` veya `scripts/audit-flow.py`):** Her koşum sonunda otomatik çalışmaz (koşum süresini uzatmamak için). Yeni oluşturulan veya güncellenen case'lerin ilk koşumlarında manuel olarak `test:audit ▶`, `.\scripts\run-test.ps1 -Audit` veya `python scripts/audit-flow.py <hedef>` ile tetiklenir; assertion eksikliği, mükerrer kontrol, kırılgan seçici ve siyah/boş ekran görüntüsü denetimi yapar.
* **AI Görsel Denetimi (`/verify-run`):** `.claude/skills/verify-run/SKILL.md` ile ekran görüntüleri, YAML doğrulamaları ve varsa test case beklenen sonuçları salt-okunur karşılaştırılır; `CONFIRMED PASS`, `FALSE PASS RISK`, `FAIL` veya `UNVERIFIED` kararı üretilir.

### Kapsam Dışı ve Koşulamayan Senaryolar

* **Donanım, Güvenlik ve Harici Sistemler (`Manual-Only`):** NFC, gerçek biyometrik (parmak izi / Face ID), Bluetooth, canlı kamera/KYC *(mock kamera yoksa)*, `FLAG_SECURE` ekranları *(ekran görüntüsü siyah çıkar)*, CAPTCHA/anti-bot, gerçek SIM SMS OTP *(test OTP/API yoksa)*, harici 3D Secure/e-Devlet onayları ve ses/titreşim kalitesi.
* **Mock / Veri Gerektirenler (`Likely Blocked`):** Mock veya proxy olmadan tetiklenemeyen backend hata durumları (500, timeout, özel boş ekran), anlık spinner/loading kontrolleri ve UI üzerinden üretilemeyen ön koşul verileri *(blokeli hesap, özel limit vb.)*.
* **Kapsam Dışı Test Türleri:** Canvas/WebGL/3D oyun çizimleri, hem `id` hem erişilebilirlik etiketi boş elemanlar, performans/yük/pil/güvenlik (pentest) testleri ve doğrudan API/veritabanı doğrulamaları.
* **Ortam ve Araç Kısıtları:**
  * **iOS test koşumu:** Doğrudan Windows üzerinden (fiziksel iPhone bağlı olsa bile) yapılamaz; Apple'ın Xcode gereksinimi nedeniyle macOS, CI Mac runner veya bulut cihaz (Maestro Cloud / BrowserStack vb.) gerekir. *(Windows'ta yalnızca iOS proje yapısı ve `.yaml` akışları hazırlanabilir.)*
  * **Cihaz ekranı:** Ekran kilidi kapalı veya uyku modundaki cihazlarda test koşulamaz; cihazın kilidi açık olmalıdır.
  * **Tasarım karşılaştırması:** Mevcut kurulumda otomatik karşılaştırma yalnızca Figma üzerinden desteklenir; Zeplin ekranları için harici bir API/MCP köprüsü eklenmedikçe otomatik karşılaştırma yapılmaz *(ekran görüntüsü indirip manuel karşılaştırma yapılabilir)*.

> Koşum öncesinde `/qa-manual-review <csv>` çalıştırılarak bu kapsama giren senaryolar otomatik olarak `Manual-Only` veya `Likely Blocked` şeklinde ayrıştırılır.

---

## 2. Mimari Akış, Klasör Yapısı ve Temel Kurallar

```mermaid
flowchart TB
    subgraph Factory["1. Çoklu Proje Repo Fabrikası"]
        TPL["📦 Ana Otomasyon Şablonu"] --> GEN["🏗️ Çapraz-Platform Repo Üreticisi (create-project.py)"]
        GEN --> ISO["🔒 İzole Proje Reposu (TODO Yer Tutucular + Kurulum Betikleri)"]
    end

    subgraph Exec["2. Senaryo Üretimi ve Cihaz Koşumu"]
        ISO --> CAT["🗂️ Çalışma Zamanı Seçici Kataloğu (clickable=true üzerinde id: + text:)"]
        CAT --> LLM_AUTH["🤖 AI / LLM: Akış Yazımı (Explore ve Verify Sözleşmesi)"]
        LLM_AUTH --> RUN["📱 Cihaz Koşucusu (API 35 GPU Host + Akıllı ADB Filtresi + Kilit Temizleyici)"]
        RUN --> ART["📸 Ekran Görüntüleri + JUnit XML + UI Hiyerarşisi"]
    end

    subgraph Gate["3. İki Katmanlı Yalancı-PASS Önleme Kapısı"]
        ART --> L1["🛡️ Katman 1: Deterministik Statik ve Pillow Piksel Denetimi (audit-flow.py)"]
        L1 -- "0 Bulgu" --> L2["🧠 AI / LLM: Katman 2 Salt-Okunur Görsel Denetim (/verify-run)"]
        L1 -- "Statik / Siyah Kare Hatası" --> REJ["🚫 FAILED_AUDIT"]
        L2 -- "CONFIRMED PASS" --> RPT["📊 Allure HTML ve Xray Cloud JSON Çıktıları"]
        L2 -- "FALSE PASS RISK / FAIL" --> REJ
    end

    classDef aiNode fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0f172a
    class LLM_AUTH,L2 aiNode
```

*Not: Mavi ile vurgulanan düğümler (`AI / LLM: Akış Yazımı` ve `AI / LLM: Katman 2 Salt-Okunur Görsel Denetim`) yapay zeka destekli aşamaları; diğer düğümler ise deterministik repo izolasyonu, cihaz koşum sertleştirmesi, statik/piksel kuralları ve yapılandırılmış test raporlama katmanlarını temsil eder.*

```text
mobile-test-automation/
├── framework/                        # Salt-okunur Git submodule (çekirdek prompt ve a11y motoru)
│   ├── prompts/                      # AI ajanının çalıştırdığı 13 ana görev şablonu
│   ├── scripts/                      # Raporlama, a11y ağacı ve ekran işaretleme betikleri
│   └── PROVIDER.md                   # AI açılış kuralları
├── demo/                             # Hazır demo uygulama (SauceLabs My Demo App)
│   ├── package/mda-2.3.0-27.apk      # Kuruluma hazır test APK'sı (SauceLabs Releases)
│   ├── flows/verify/                 # Örnek çalışan akış (sample-catalog.yaml)
│   └── docs/                         # Demo seçici kataloğu (ui-testing-catalog.md)
├── <uygulama-adiniz>/                # Hedef uygulama klasörü (örn. shopapp/)
│   ├── package/                      # Uygulamanın APK / IPA paketleri
│   ├── docs/                         # ui-testing-catalog.md, ui-testid-helper.md, data.md, figma.md
│   ├── flows/                        # verify/ (kararlı regresyon) ve explore/ (keşif) akışları
│   ├── test-cases/                   # Xray'den çekilen senaryo tanımları
│   └── test-results/                 # Raporlar, ekran görüntüleri, Allure ve Xray çıktıları
├── .claude/
│   ├── skills/                       # demo/SKILL.md, locator-standards/SKILL.md, verify-run/SKILL.md
│   └── commands/                     # /ui-test-maestro, /orch-maestro, /new-project, /verify-run vb.
├── scripts/
│   ├── create-project.py             # Ana şablondan izole yeni proje reposu üreten betik
│   ├── new-project.ps1               # Windows için etkileşimli yeni proje sihirbazı
│   ├── start-emulator.ps1            # Android emülatörü ekran içi ve kararlı ayarlarla başlatır
│   ├── run-test.ps1                  # Cihazı/APK'yı algılayarak Maestro akışlarını koşar
│   ├── audit-flow.py                 # YAML kuralları ve ekran görüntüsü kanıtlarını denetler
│   └── check-setup.sh                # Ortam gereksinimlerini doğrulayan betik
├── tc-convert.py                     # Jira/Xray CSV çıktılarını adım-bazlı düz CSV'ye çevirir
├── CLAUDE.md                         # AI ajan kuralları, locator ve yeni proje standartları
├── SETUP.md                          # Windows ve macOS makine kurulum kılavuzu
└── WORKFLOW.md                       # Ekip içi branch, test koşumu ve PR süreci
```

> **Kritik Kural:** `framework/` klasörü ortak alt modüldür. Bu klasör içinde doğrudan değişiklik veya commit yapılmaz; güncellemeler `git submodule update --remote --merge` ile alınır.

---

## 3. Hızlı Başlangıç (QA Kurulumu)

### 3.1. Repoyu Klonlayın ve Python Ortamını Kurun

```bash
git clone --recursive <repo-url>
# Alt modül boşsa:
git submodule update --init --recursive
```

* **Windows (PowerShell):**
  ```powershell
  python -m venv venv
  .\venv\Scripts\Activate.ps1
  pip install -r requirements.txt
  ```
* **macOS / Linux:**
  ```bash
  python3 -m venv venv
  source venv/bin/activate
  pip install -r requirements.txt
  ```

### 3.2. AI Komut Stub'larını Üretin ve Ortamı Doğrulayın

```bash
bash framework/generate-provider-prompts.sh CLAUDE .claude/commands/
scripts/check-setup.sh
```

* Çıktı `0` ise ortam hazırdır. Eksikler varsa ekrandaki komutları veya `SETUP.md` adımlarını izleyin.

---

## 4. Demo Proje ve Test Adımları

Kurulum doğrulaması için **SauceLabs My Demo App** (`com.saucelabs.mydemoapp.android`) projeye dahildir:

* **APK Paketi:** [SauceLabs Releases](https://github.com/saucelabs/my-demo-app-android/releases) sayfasından `mda-2.3.0-27.apk` paketini indirip `demo/package/mda-2.3.0-27.apk` altına yerleştirin
* **Doğrulanmış Örnek Akış:** `demo/flows/verify/sample-catalog.yaml`
* **Seçici Kataloğu:** `demo/docs/ui-testing-catalog.md`
* **Uygulama Bağlamı (Skill):** `.claude/skills/demo/SKILL.md`

### 4.1. Cihaz Bağlantısı

* **Gerçek Android Telefon:**
  1. Kablo çıkarılıyken *Ayarlar > Telefon Hakkında > Derleme Numarası*'na 7 kez dokunup **Geliştirici Seçenekleri**'ni açın.
  2. **USB Hata Ayıklama (USB Debugging)** ve test sırasında ekranın kapanmaması için **Uyanık kal (Stay awake)** seçeneklerini açın.
  3. Ekran kilidi açıkken kabloyu takın, bildirim çubuğundan USB modunu **Fotoğraf Aktarımı (PTP)** (veya MTP) seçip izin penceresini onaylayın *(Windows'ta cihaz görünmüyorsa üretici USB/ADB sürücüsünü kurun)*.
* **Emülatör (Windows):** Sol panelden **NPM SCRIPTS → `emu:start` ▶** (veya `Ctrl+Shift+B`) ile hazır emülatörü başlatın.
* **Bağlantıyı Doğrulayın (kök dizinden):**
  ```bash
  adb devices        # Çıktıda "<seri-no>  device" görünmeli
  maestro --version
  ```

### 4.2. Demo Uygulama Kurulumu

> Tüm komutları **proje kök dizininden** (`mobile-test-automation`) çalıştırın; `demo/` klasörünün içine `cd` yapmayın.

```bash
adb install -r demo/package/mda-2.3.0-27.apk
```

### 4.3. Test Komutları

* **Tek tıkla çalıştırma (Windows):** Sol panelde **NPM SCRIPTS → `demo:run` ▶** (veya terminalden `.\scripts\run-test.ps1`).
* **Doğrudan CLI ile çalıştırma:**
  ```bash
  maestro test demo/flows/verify/sample-catalog.yaml
  ```
* **AI asistanı üzerinden çalıştırma:**
  ```text
  /demo
  /ui-test-maestro sample-catalog
  ```
* **Canlı ekrandan seçici toplama:** `/demo` ardından `/collect-locators-maestro` çalıştırıp ekranda gezinerek `collect` komutuyla kataloğu güncelleyin.

### 4.4. Örnek Akışın (`sample-catalog.yaml`) Test Ettiği Adımlar

| Adım | Yapılan İşlem | Doğrulanan Kontrol | Ekran Görüntüsü |
| :--- | :--- | :--- | :--- |
| **Başlatma** | Uygulama temiz durumla açılır (`clearState: true`) | `"Products"` başlığı görünür | `step1_products_catalog` |
| **Ürün Seçimi** | İlk ürün görseline (`productIV`, `index: 0`) tıklanır | Ürün detay sayfası açılır | — |
| **Detay & Kaydırma** | `"Sauce Labs Backpack"` başlığı görülür, aşağı kaydırılır | `cartBt` (`Add to cart`) görünür | `step2_product_detail` |
| **Sepete Ekle** | `cartBt` butonuna tıklanır | Üst bardaki `cartTV` sayacı **`1`** olur | `step3_added_to_cart` |
| **Sepet Doğrulama** | Sepet ikonuna (`cartRL`) tıklanır | `My Cart` (`productTV`), `Sauce Labs Backpack` (`titleTV`) ve adet **`1`** (`noTV`) görünür | `step4_cart_verified` |

> Koşum sonrası ekran görüntüleri ve debug hiyerarşi dosyaları `~/.maestro/tests/<son-koşum>/` altında saklanır.

### 4.5. Doğrulanmış Koşum Ekran Görüntüsü

Android API 35 (`QA_API_35`) üzerinde çalışan uçtan uca `sample-catalog.yaml` koşumu: `id:` + `text:` seçicili Maestro akışı, tümü geçen terminal doğrulamaları ve sepette adet `1` olarak doğrulanan `My Cart` ekranı.

![Android API 35 emülatöründe doğrulanmış katalog koşumu](assets/emulator-run.png)

### 4.6. Otomatik HTML Test Raporu

Her koşum sonrasında `scripts/run-test.ps1` üzerinden `<app>/test-results/reports/` altına tarih/saat damgalı olarak kaydedilen adım adım HTML rapor (genel sonuç, akış sayaçları, toplam süre ve adım bazlı süreler).

![Otomatik HTML test koşum raporu](assets/html-report.png)

---

## 5. Yeni Proje Reposu Oluşturma (İzole Repo Modeli)

Yeni bir mobil proje talebi geldiğinde mevcut ana repoya klasör eklemek yerine, bu şablondan bağımsız bir `<key>-ai-automation` reposu üretilir. Mevcut `demo/` ve mevcut uygulama klasörleri yeni repoya taşınmaz (`--include-demo` verilmedikçe); `framework/` alt modülü ve `.claude/skills/locator-standards/` kuralı korunur.

* **Zorunlu 3 Bilgi:**
  1. `key` (`$APP_KEY`): Küçük harf, rakam, `-` veya `_` (örn. `shopapp`)
  2. `name` (`$APP_NAME`): Uygulamanın görünen adı (örn. `ShopApp Mobil`)
  3. `app-id` (`$APP_ID`): Android package name veya iOS bundle ID (örn. `com.example.shopapp`)
* **Opsiyonel Bilgiler:** `platform` (`android`/`ios`/`both`, varsayılan `android`), `ios-bundle-id`, `wcag` (`A`/`AA`/`AAA`, varsayılan `AA`), `apk`/`ipa` dosya yolu, `remote` (Git URL), `xray-client-id`/`secret`, `axe-project-id`.

### Repo Üretim Yöntemleri

* **AI Asistanı ile:** `/new-project`
* **Windows Sihirbazı ile:** `.\scripts\new-project.ps1`
* **CLI ile:**
  ```bash
  python scripts/create-project.py --key shopapp --name "ShopApp Mobil" --app-id com.example.shopapp --platform android --wcag AA
  ```

### Yeni Repoyu Alan QA Adımları

1. Yeni repoyu klonlayın: `git clone --recursive <yeni-repo-url>`
2. Hazır ortam kurulum betiğini çalıştırın:
   * Windows: `.\scripts\setup-env.ps1`
   * macOS / Linux: `bash scripts/setup-env.sh`
3. `.claude/skills/<key>/SKILL.md` ve `<key>/docs/data.md` içindeki `TODO(<key>)` alanlarını doldurun.
4. AI asistanında `/<key>` ile bağlamı açıp ilk smoke testi çalıştırın (`maestro test <key>/flows/verify/smoke-launch.yaml`).

### Alternatif: Mevcut Repo İçine Manuel Uygulama Ekleme

Aynı depo altında birden fazla uygulama barındırılacaksa:

1. Klasörler açılır: `mkdir -p <app-name>/flows/verify <app-name>/docs <app-name>/test-results/screenshots`
2. `.claude/skills/<app-name>/SKILL.md` dosyasında `$APP_KEY` ve `$APP_ID` değerleri tanımlanır.
3. `/<app-name>` ile bağlam aktif edilip `/ui-test-maestro <test-case-key>` çalıştırılır.

---

## 6. Otomasyon Komutları Sözlüğü

| Komut | Kullanım Amacı |
| :--- | :--- |
| `/new-project` | Ana şablondan yeni bir uygulama için izole `<key>-ai-automation` reposu ve hazır kurulum ortamı üretir. |
| `/verify-run [hedef]` | Hazırlanan YAML case'lerini ve son koşum ekran görüntülerini salt-okunur denetleyip yalancı PASS riskini raporlar. |
| `/<app-adi>` | **Zorunlu İlk Adım:** İlgili uygulamanın bağlamını (`$APP_KEY`, `$APP_ID`) yükler (örn. `/demo`). |
| `/ui-test-maestro <KEY>` | Tek bir test senaryosunu (Xray key veya YAML adı) adım adım cihazda koşturur ve raporlar. |
| `/orch-maestro [--analysis <DOC>]` | Tüm test suite'ini alt ajanlara dağıtarak koşturur ve toplu rapor üretir. |
| `/collect-locators-maestro` | Ekranda gezinirken `collect` komutuyla ekranın seçicilerini kataloğa ekler. |
| `/qa-manual-review <csv>` | Koşum öncesi CSV'deki otomasyona uygun olmayan senaryoları filtreler. |
| `/a11y-full-appium` | Tek oturumda Axe + Erişilebilirlik Ağacı (WCAG) denetimlerini yapıp birleşik rapor üretir. |
| `/a11y-talkback-appium` | Canlı TalkBack ekran okuyucusuyla odak sırasını ve sesli okunuşları doğrular. |
| `/allure-report` | JUnit XML sonuçlarından görsel Allure HTML raporu üretir. |
| `/generate-xray-result` | Test sonuçlarını ve ekran görüntülerini Jira Xray Cloud import JSON dosyasına dönüştürür. |

---

## 7. Gerekli Temel Araçlar ve İlgili Dokümanlar

| Araç | Ne İçin Gerekli? | Windows Kurulum | macOS Kurulum |
| :--- | :--- | :--- | :--- |
| **Java JDK (17+ / 21 LTS)** | Maestro CLI & MCP, Appium MCP | `winget install Microsoft.OpenJDK.21` | `brew install openjdk@21` |
| **Python (3.9+)** | Tüm framework betikleri ve raporlama | `winget install Python.Python.3.12` | `brew install python` |
| **Node.js (18+ / 24 LTS)** | MCP sunucuları ve Appium | `winget install OpenJS.NodeJS.LTS` | `brew install node` |
| **ADB Platform-Tools** | Android cihaz iletişimi | `winget install Google.PlatformTools` | `brew install android-platform-tools` |
| **Maestro CLI** | Tüm UI akış testleri | *Resmi ZIP / PATH* | `curl -fsSL get.maestro.mobile.dev \| bash` |
| **Appium 2 + MCP** | Erişilebilirlik (a11y) taramaları | `npm install -g appium@2 appium-mcp` | `npm install -g appium@2 appium-mcp` |
| **Allure CLI & jq** | Görsel HTML ve JSON raporlar | `winget install jqlang.jq` | `brew install allure jq` |

* Detaylı makine ve ortam kurulumu: `SETUP.md`
* Ekip içi branch, test koşumu ve PR süreci: `WORKFLOW.md`
* AI ajan çalışma ve seçici kuralları: `CLAUDE.md`

---

## 8. Sık Karşılaşılan Sorunlar ve Çözümleri

* **`adb devices` boş görünüyor:** Kablo çıkarılıyken USB Hata Ayıklama'yı kapatıp açın, kabloyu ekran açıkken takıp USB modunu **PTP** seçin; Windows'ta hâlâ görünmüyorsa cihazın USB/ADB sürücüsünü kurun.
* **Test ekranı siyah veya kilit ekranında kalıyor:** Telefonun kilidini açın ve *Geliştirici Seçenekleri > Uyanık kal (Stay awake)* ayarını etkinleştirin.
* **`Flow path does not exist` hatası:** `demo/` klasörünün içine `cd` yapmayın; `maestro test demo/flows/...` komutunu doğrudan proje kök dizininden çalıştırın.
* **`JAVA_HOME` hatası:** Terminale `$env:JAVA_HOME` (Windows) / `echo $JAVA_HOME` (macOS) yazarak JDK dizininin tanımlı olduğunu doğrulayın.
* **`Başka bir işlem dosyanın bir bölümünü kilitlediğinden...` (`IOException`):** Açık Maestro Studio veya arka plandaki `maestro` Java süreçlerini kapatıp `%USERPROFILE%\.maestro\sessions` dosyasını silin (veya `.\scripts\run-test.ps1` / `demo:run ▶` kullanın).
* **Seçici (Locator) ekranda bulunamıyor:** `<app>/docs/ui-testing-catalog.md` dosyasını kontrol edin. Flutter uygulamalarında `id:` yerine `text:` erişilebilirlik etiketlerini veya ilişkisel (`below:`, `rightOf:`) seçicileri kullanın.
* **`framework/` klasöründe değişiklik görünüyor:** `git restore framework/` komutuyla alt modülü temiz tutun.

---

## Güncel Durum ve Ölçekleme Yol Haritası

| Alan | Bugün | Sonraki adım |
| :--- | :--- | :--- |
| **Ekip kullanımı** | Tek bir iş istasyonunda geliştirildi ve doğrulandı. Tek komutlu kurulum ve izole repo üreticisi ekip kullanımı için tasarlandı; henüz ortak bir ekipte denenmedi. | 2–3 QA mühendisiyle pilot yapıp kurulum süresi geri bildirimi toplamak. |
| **CI** | Statik akış denetimi ve üretici duman testi her push ve pull request'te çalışır. Cihazlı koşumlar CI'da yok. | CI runner üzerinde gece emülatör koşumu, HTML raporlarının artifact olarak arşivlenmesi. |
| **Kapsam** | Herkese açık bir demo uygulamada 3 verify akışı: 2 pozitif, 1 negatif. | Daha fazla negatif ve sınır senaryosu; iOS için macOS runner gerekir. |
| **Koşucu taşınabilirliği** | Windows PowerShell koşucusu. | Windows, macOS ve Linux için ortak Python tabanlı koşucu. |
| **Test case üretimi** | Elle yazım ve ardından iki katmanlı denetim. | Yerel panelden LLM test case üretim akışını tetikleyip seçilen case'leri otomasyona göndermek. |

---

## 👤 Yazar ve Canlı Demo Talebi

**Murat Puralıgil** — Staff Software QA Engineer | ISTQB® CTFL | Test & Business Analysis | AI Agents & Automation

- **E-posta:** [muratpuraligil@gmail.com](mailto:muratpuraligil@gmail.com)
- **LinkedIn:** [linkedin.com/in/murat-puralıgil-720aa132](https://www.linkedin.com/in/murat-pural%C4%B1gil-720aa132)
- **GitHub:** [github.com/muratpuraligil](https://github.com/muratpuraligil)

> **Fikri Mülkiyet Bildirimi:** © 2026 Murat Puralıgil. Tüm Hakları Saklıdır. Bu depo yalnızca portföy ve teknik mülakat incelemesi amacıyla mimari dokümantasyon ve anonimleştirilmiş rehber içeriği sunar. Özel betikler, koşucu yapılandırmaları ve çekirdek motorlar talep üzerine canlı inceleme (walkthrough) kapsamında paylaşılabilir.
