[English](README.md) | [Türkçe](README.tr.md)

# Mobil AI Test Otomasyonu — Mimari Vaka Çalışması

![Rol](https://img.shields.io/badge/Rol-Staff%20%2F%20Senior%20QA%20Mimar%C4%B1-0F172A?style=flat-square)
![Odak](https://img.shields.io/badge/Odak-AI%20Test%20G%C3%BCvenilirli%C4%9Fi%20%26%20Koruma%20Katmanlar%C4%B1-6B46C1?style=flat-square)
![Teknolojiler](https://img.shields.io/badge/Y%C4%B1%C4%9F%C4%B1n-Maestro%20%7C%20Appium%202.x%20%7C%20Python%20%7C%20PowerShell-2563EB?style=flat-square)
![Depo Türü](https://img.shields.io/badge/Depo%20T%C3%BCr%C3%BC-Herkese%20A%C3%A7%C4%B1k%20Mimari%20Vaka%20%C3%87al%C4%B1%C5%9Fmas%C4%B1-059669?style=flat-square)

> **Kapsam ve Fikri Mülkiyet Notu:** Bu herkese açık depo, yalnızca mimari kararları ve mühendislik çözümlerini anlatan bir vaka çalışmasıdır (case study). Kurumsal özel mülkiyet olan çekirdek prompt/erişilebilirlik motoru (`framework/`), kaynak kodlar ve müşteri uygulamalarına ait test içerikleri gizlilik ve fikri mülkiyet kuralları gereği hariç tutulmuştur.

---

## 1. Problem Tanımı

Yapay zeka ajanları Maestro ve Appium tabanlı mobil arayüz testlerini saniyeler içinde üretebiliyor; ancak koruma katmanı olmadan üretilen senaryolar gerçek QA süreçlerinde üç temel noktada kırılıyor:

1. **Yalancı PASS (Yeşil Görünen Boş Testler):** AI tarafından yazılan bir akış uygulamayı açıp ekranlar arasında geçiş yapabiliyor, ancak anlamlı bir assertion içermeyebiliyor, açılış animasyonu sırasında siyah/boş ekran görüntüsü yakalayabiliyor veya mükerrer kontrollerle CI'da çıkış kodu `0` döndürüp aslında hiçbir şeyi doğrulamayabiliyor.
2. **Kırılgan ve Tıklanamayan Seçiciler:** Görsel kaydediciler ve LLM'ler çoğu zaman `clickable=false` etiketler üzerinde `text:` + `index:` seçicisi veya sabit yüzde koordinatı (`point: "X%,Y%"`) üretiyor. Gerçek cihazlarda tıklanamayan bir başlık düğmesine basılması sessizce başarısız oluyor ve ekran yüksekliği değiştikçe görünüm dışında kalan butonlar kırılıyor.
3. **Proje ve Gizli Bilgi İzolasyonu Eksikliği:** Birden fazla mobil ürünü tek bir paylaşımlı klasörde toplamak uygulama kimliklerinin karışmasına, gizli anahtar sızıntısına ve Windows/macOS makinelerde tutarsız kurulumlara yol açıyor.

Bu vaka çalışması; söz konusu üç problemi uçtan uca çözmek için kurgulanan koruma kurallarını, iki katmanlı yalancı-PASS denetim hattını, çoklu proje repo fabrikasını ve Windows/Android koşum sertleştirmelerini özetler.

---

## 2. Mimari

<!-- TODO: Mimari diyagram buraya eklenecektir -->

> _Mimari diyagram: yer tutucu (placeholder) — bir sonraki adımda birlikte eklenecektir._

---

## 3. Temel Mühendislik Kararları

| Karar Alanı | Seçilen Yaklaşım | Reddedilen Alternatif | Mühendislik Gerekçesi |
| :--- | :--- | :--- | :--- |
| **Explore ve Verify Sözleşmesi** | `flows/explore/` (self-healing açık) ve `flows/verify/` (self-healing yasak) arasında kesin ayrım | Regresyon koşumu sırasında AI ajanının kırılan seçiciyi otomatik yamaması | Regresyon hatası ürün veya sözleşme bulgusudur; koşum ortasında seçici değiştirmek gerçek hatayı sahte bir yeşil sonucun arkasına gizler. |
| **İki Katmanlı Yalancı-PASS Kapısı** | Katman 1 deterministik statik + Pillow piksel kontrolü ve Katman 2 salt-okunur görsel ajan denetimi (`--mutate` opsiyonlu) | Yalnızca `maestro test` çıkış kodu `0` sonucuna güvenmek | Statik kurallar yapısal eksikleri (`0` assertion, `point:` kullanımı, siyah kare) anında yakalar; görsel inceleme gerçek arayüz uyumunu kanıtlar. |
| **Seçici Öncelik Standardı** | `clickable=true` kapsayıcılar üzerinde `id:` + `text:` ve gerektiğinde `scrollUntilVisible` kullanımı | Varsayılan `text:`/`index:` araç önerilerini olduğu gibi kabul etmek | `id:` ve beklenen metin birlikteliği, düzen/dil kaymalarına karşı dayanıklılık sağlar ve tıklanamayan metin öğelerine basılmasını engeller. |
| **Çoklu Proje Repo Fabrikası** | Her talep için `TODO(<key>)` secret izolasyonlu bağımsız `<key>-ai-automation` reposu üreten çapraz-platform şablon üreticisi | Tüm ürünleri tek bir paylaşımlı monorepo içinde tutmak | Ürünler arası veri ve kimlik sınırlarını korur; her ekip üyesine saniyeler içinde klonlanıp ayağa kaldırılabilir ortam sunar. |
| **Manuel Opt-In Denetim** | Yeni yazılan veya güncellenen akışlarda `-Audit` / `/verify-run` ile isteğe bağlı tetiklenen denetim | Her rutin regresyon koşumunun sonuna tam denetim yükü eklemek | Günlük regresyon hızını korurken, AI tarafından üretilen her yeni akışı onay kapısından geçirir. |
| **Windows / Android Sertleştirme** | API 35 `QA_API_35` + `-gpu host` + `window.scale = -1`, akıllı USB/emülatör seçici, Maestro oturum kilidi temizleyici | Varsayılan API 37 yazılım render'ı ve filtresiz `adb` cihaz seçimi | CPU %100 kilitlenmesini, HiDPI siyah kesme hatasını, ağdaki Android TV'lerin yanlışlıkla seçilmesini ve Windows Java dosya kilidi çökmelerini önler. |

---

## 4. Derinlemesine İnceleme: İki Katmanlı Yalancı-PASS Önleme

Testi yazan ajanın kendi çıktısını onaylamasını engellemek için doğrulama süreci iki bağımsız katmana ayrılmıştır.

### Katman 1 — Statik YAML ve Piksel Bütünlüğü Denetimi (`audit-flow.py`)

Harici YAML kütüphanesi gerektirmeden (`utf-8-sig` uyumlu) çalışır ve `verify` akışlarını yapısal kurallara göre tarar:

* Deterministik başlangıç durumu (`clearState: true`) kontrolü yapar.
* Hiç assertion (`assertVisible` / `extendedWaitUntil`) içermeyen akışları reddeder.
* Ardışık mükerrer `assertVisible` satırlarını ve sabit yüzde koordinatlı (`point: "X%,Y%"`) tıklamaları tespit eder.
* Seçici kataloğunu sütun bazlı ayrıştırarak not sütunundan yanlış alarm üretmeden `clickable=false` öğeye tıklanmasını yakalar.
* Yakalanan PNG karelerini Pillow ile inceleyerek geçiş ekranlarında oluşan siyah/boş görüntüleri tespit eder.

#### Örnek Başarılı Denetim Çıktısı

```text
$ python scripts/audit-flow.py demo/flows/verify/sample-catalog.yaml --no-screenshots

[VERIFIED] demo/flows/verify/sample-catalog.yaml
  Tüm statik kurallar ve kanıtlar temiz.
```

#### Örnek Hatalı Denetim Çıktısı (Yalancı PASS Yakalama)

```text
$ python scripts/audit-flow.py shopapp/flows/verify/checkout-smoke.yaml

[FAILED_AUDIT] shopapp/flows/verify/checkout-smoke.yaml
  - Assertion eksik: akış hiç assertVisible veya extendedWaitUntil kontrolü olmadan 0 ile bitiyor.
  - Kırılgan seçici: tapOn sabit koordinat kullanıyor -> point: "52%,84%".
  - Siyah/boş ekran karesi tespit edildi: shopapp/test-results/screenshots/step1_cart.png (stddev=0.00).
```

### Katman 2 — Bağımsız Salt-Okunur Görsel ve Mutasyon Denetçisi (`/verify-run`)

`/verify-run` denetçisi akış dosyalarına müdahale etmez. Son koşuma ait ekran görüntülerini YAML iddiaları ve manuel test senaryosu beklenen sonuçlarıyla karşılaştırır. İstendiğinde `--mutate` parametresiyle **geçici bir kopya** üzerinde beklenen değeri `"__INVALID__"` ile değiştirip çalıştırarak assertion'ın gerçek hata üretebildiğini kanıtlar.

```text
=== /verify-run Denetim Kararı ===
Hedef  : shopapp/flows/verify/catalog-to-cart.yaml
Katman 1: [VERIFIED] 0 statik veya siyah kare bulgusu
Katman 2: step1..step4 ekran görüntüleri doğrulanan ID, metin ve sepet adedi ("1") ile uyumlu
Mutasyon: Beklenen değer "__INVALID__" yapıldığında geçici kopya beklendiği gibi FAIL verdi
Sonuç  : CONFIRMED PASS
```

Üretilebilecek kararlar yalnızca dört sabitle sınırlıdır: `CONFIRMED PASS`, `FALSE PASS RISK`, `FAIL` ve `UNVERIFIED`.

---

## 5. Derinlemesine İnceleme: Seçici Güvenilirliği ve Saha Bulguları

Hem fiziksel Android cihazlarda hem emülatörlerde yürütülen doğrulama koşumları, seçici standardını şekillendiren somut bulgular ortaya çıkardı:

* **Tıklanamayan Metin Yerine Tıklanabilir Kapsayıcı:** Ürün kartlarında `titleTV` öğesinin `clickable=false`, buna karşılık kardeş görsel kapsayıcısı `productIV`'nin `clickable=true` olduğu görüldü. Başlık metnine tıklamak hata vermeden detay ekranına geçmiyordu; katalogda `clickable=true` doğrulaması zorunlu tutularak sessiz kırılma giderildi.
* **Ekran Altında Kalan Butonlar:** Büyük ürün görseli olan detay ekranlarında `Add to cart` (`cartBt`) butonu ilk görünümün (fold) altında kaldığı için doğrudan `assertVisible` çağrısı başarısız oluyordu. Etkileşim öncesi `scrollUntilVisible` zorunluluğu akışı ekran boyutundan bağımsız hale getirdi.
* **Maestro Studio Varsayılanları ve Standart Seçiciler:** Görsel araçlar sıklıkla `index: 1` içeren ham erişilebilirlik metni önerir. Çalışma zamanında doğrulanmış `id:` + `text:` standardı, eleman sırası değiştiğinde veya dil güncellendiğinde akışların ayakta kalmasını sağlar.
* **Deterministik Durum ve Uçtan Uca Sepet Kanıtı:** Mükerrer kontroller temizlenip `clearState: true`, sepet rozeti kontrolü (`cartTV` == `"1"`) ve sepet içi doğrulama (`My Cart`, ürün başlığı, adet `1`) eklenerek sahte doğrulama boşlukları kapatıldı.

---

## 6. Derinlemesine İnceleme: Windows ve Android Koşum Sertleştirmesi

Windows iş istasyonlarında Maestro ve Android emülatörlerini kararlı çalıştırmak için platforma özgü dört teknik engel çözüldü:

* **Emülatör Render Kararlılığı ve HiDPI Kesmesi:** API 37 imajları 16 GB RAM uyarılarına ve yazılım tabanlı SwiftShader render'ının CPU'yu %100 kilitlemesine yol açtı; harici HiDPI ölçekleme bayrakları ise ekranın sağ ve alt kısmında %20 siyah kesmeye neden oldu. **API 35 (`QA_API_35`)** üzerinde `-gpu host`, `showDeviceFrame = no` ve `window.scale = -1` ayarlarıyla akıcı ve tam ekran görüntü sağlandı.
* **Akıllı Cihaz Seçimi (`IP:PORT` Filtreleme):** Yerel ağda kablosuz ADB üzerinden bağlı cihazlar (ör. Android TV kutuları `192.168.x.x:5555`) `adb devices` listesinde göründüğünde testlerin yanlış cihaza gitmesini engellemek için koşucu yalnızca `emulator-*` ve USB fiziksel cihazları seçer.
* **Maestro Oturum Kilidi Kurtarma:** Arka planda açık kalan `maestro mcp` Java süreçleri `~/.maestro/sessions` dosyasında Windows dosya kilidi bırakıp `java.io.IOException` hatasına yol açabiliyordu. Koşum öncesi otomatik kilit temizleme adımı ile tek komutla kararlı çalıştırma sağlandı.
* **PowerShell 5.1 ve Windows Git Temizliği:** Tüm `.ps1` betikleri Windows PowerShell 5.1 CP1254 karakter bozulmasını önlemek için UTF-8 BOM (`utf-8-sig`) ile üretilir; repo üreticisi ise `--force` temizliğinde salt-okunur `.git/objects` dosyalarını Python 3.9–3.12+ uyumlu şekilde (`stat.S_IWRITE`) kaldırır.

---

## 7. Çoklu Proje Repo Fabrikası

Yeni gelen her ürün için ana şablonun içine klasör yığmak yerine, çapraz-platform repo üreticisi bağımsız bir `<key>-ai-automation` deposu kurar:

* **Sıkı İzolasyon:** Örnek demo veya başka ürün klasörlerini yeni repoya taşımaz.
* **Hazır Ekip Ortamı:** Windows (`setup-env.ps1`, UTF-8 BOM) ve macOS/Linux (`setup-env.sh`, LF) kurulum betikleri, ortam doğrulayıcı (`check-setup.sh`), başlangıç `smoke-launch.yaml` akışı ve VS Code görev kısayollarıyla birlikte üretilir.
* **Gizli Bilgi Hijyeni:** Eksik Jira Xray, Deque Axe ve test hesabı alanlarını `TODO(<key>)` yer tutucularıyla işaretleyerek gerçek kimlik bilgilerinin ana şablona karışmasını engeller.

---

## 8. Ekran Görüntüleri ve Görsel Kanıtlar

<!-- Anonimleştirilmiş ekran görüntülerini assets/ altına ekleyip aşağıda referans verebilirsiniz -->

* `assets/` — Anonimleştirilmiş görsel kanıtlar için hazır yer tutucu klasörü:
  * `assets/emulator-run.png` *(yer tutucu — Android API 35 emülatörü üzerinde doğrulanmış katalog akışı)*
  * `assets/studio-vs-id-locator.png` *(yer tutucu — çalışma zamanı hiyerarşisi ve `id:` + `text:` seçici doğrulaması)*
  * `assets/audit-report.png` *(yer tutucu — `audit-flow.py` ve `/verify-run` denetim raporu çıktısı)*
  * `assets/repo-factory.png` *(yer tutucu — izole `<key>-ai-automation` repo üretim çıktısı)*

---

## Geliştirici

**Murat Puralıgil**
Senior / Staff QA & Mobil Test Otomasyon Mühendisi
