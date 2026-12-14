# 03 — Aşık Atışmaları Protokolü: Sözlü Geleneğin Durum Makinesi

> *"Sözlü gelenekte doğaçlama mutlak bir başıboşluk değil; katı kuralların, ayak kilitlerinin ve geleneksel etiketin içinde sergilenen en yüksek zeka ve hafıza akrobasisidir."*

Anadolu aşıklık geleneğinde (özellikle Erzurum, Kars, Artvin, Çukurova ve Sivas meclislerinde) iki ya da daha fazla aşığın dinleyici huzurunda saz eşliğinde gerçekleştirdiği **fasıl ve atışma**, dışarıdan bakıldığında serbest bir sohbet gibi görünse de gerçekte son derece disiplinli bir **durum makinesi (state machine)** ve **iletişim protokolü** ile çalışır.

Bu modülün makine-okunur tanımı için bkz: [schemas/asik_fasli_state_machine.json](../schemas/asik_fasli_state_machine.json).

---

## 1. Tarihsel Kökler: Ozan-Baksıdan Kahvehane Meydanına

İslamiyet öncesi Türk topluluklarında şaman, kam, baksı ve ozanların kopuz eşliğinde sürdürdüğü kutsal ve toplumsal söz geleneği, Anadolu'da tekke, köy odası ve aşık kahvehanelerinde **aşıklık faslına** evrilmiştir. İsimler, mekanlar ve çalgı (kopuzdan bağlamaya) değişmiş olsa da meclisin kuralları ve söz düellosu protokolü varlığını korumuştur.

---

## 2. Fasıl Durum Makinesi (State Machine)

Bir aşık atışması şu altı temel durum arasında tanımlı geçiş kurallarıyla ilerler:

```text
  [STATE_01_HOSLAMA] ─────────► [STATE_02_HATIRLATMA]
          │                              │
          └──────────────┬───────────────┘
                         ▼
               [STATE_03_TEKELLUM] ◄──────┐
                  │      │      │         │ (Muamma çözülürse)
                  │      │      ▼         │
                  │      │  [STATE_04_MUAMMA]
                  │      │      │         │
                  │      ▼      ▼         │
                  │  [STATE_05_DARALTMA]  │
                  │      │                │
                  ▼      ▼                │
               [STATE_06_UGURLAMA] ───────┘ (Çözülemezse / Kapanış)
```

### Evrelerin Teknik Analizi

1. **`STATE_01_HOSLAMA` (Hoşlama / Handshake):**
   Aşıklar meclisi, dinleyicileri ve birbirlerini saygıyla selamlar. Sesler ısıtılır, bağlamalar akort edilir. Bu evrede tansiyon düşüktür.
2. **`STATE_02_HATIRLATMA` (Usta Malı / Context Loading):**
   Aşıklar henüz kendi sözlerine geçmeden önce Karacaoğlan, Emrah, Sümmani veya Pir Sultan gibi kadim ustalardan deyişler okur. Bu adım, meclisin kolektif hafızaya bağlandığını (*handshake with tradition*) gösterir.
3. **`STATE_03_TEKELLUM` (Ana Söz Düellosu):**
   Asıl karşılaşmadır. İlk sözü alan aşık bir **ayak** (kafiye + redif düzeni) açar. Rakip aşık bu ayağı bozmadan dörtlüğünü kurmak zorundadır. Konular soru-cevap, hikmet, taşlama veya günlük hayat olabilir.
4. **`STATE_04_MUAMMA` (Muamma ve Bağlama / Challenge-Response):**
   Aşığın biri rakibinin dini, tasavvufi, tarihi veya doğa bilgisini ölçmek için şifreli bir bilmece (*muamma*) sorar. Rakip doğru yanıtı aynı ayak ve ölçüyle veremezse "bağlanmış" sayılır ve sazını bırakabilir.
5. **`STATE_05_DARALTMA` (Stres Testi / Bandwidth Constraint):**
   Atışma berabere ve yüksek tempoda sürerse teknik zorluk artırılır. Ayak daraltılır (tek sesli zor kafiyelere geçilir) veya **lebdeğmez** uygulanır.
6. **`STATE_06_UGURLAMA` (Mahlas / Session Close):**
   Aşıklar son dörtlükte kendi adlarını (*mahlas / tapşırma*) söyler. Rekabet yalnızca meydanda kalır; aşıklar birbirini överek ve dinleyicilere hayır dua ederek faslı barışla kapatır.

---

## 3. Protokol Kısıtları ve Kural Kilidi

| Kısıt Adı | Kuralın Tanımı | İhlal Sonucu |
| :--- | :--- | :--- |
| **Ayak Kilidi (`rhyme_lock`)** | İlk aşık hangi kafiye ve redifi açtıysa (örn. `-ar ilen`, `-az olur`), sonraki dörtlüklerde tüm aşıklar o ayağa uymak zorundadır. | "Ayak düşürmek" — meclis önünde teknik yenilgi |
| **Hece Ölçüsü (`meter`)** | Genellikle 11'li (6+5 veya 4+4+3) ya da 8'li (4+4) hece kalıbı bozulmadan korunur. | Tartım hatası; sazın ritmiyle uyuşmazlık |
| **İrticalen İcra** | Sözler o anda doğaçlama üretilmelidir; ezber veya yazılı kağıttan okuma kabul edilmez. | Protokol dışına çıkma, itibarsızlaşma |
| **Lebdeğmez Kısıtı** | Dudaklar birbirine ya da üst dişlere değmeden söylenir; yani **`b, p, m, f, v`** harfleri kesinlikle kullanılamaz. | Dudak arasına konulan toplu iğnenin dudağa batmasıyla elenme |
| **Tapşırma (Mahlas)** | Son dörtlükte şair kendi mahlasını zikreder; bu aynı zamanda sözün bittiğini bildiren `EOF` / kapanış belirtecidir. | Faslın eksik veya mühürsüz kalması |

---

## 4. Daraltma Çeşitleri (Yüksek Zorluk Kipleri)

* **Lebdeğmez (Dudakdeğmez):** Türkçedeki tüm dudak ve diş-dudak ünsüzlerini (`b, p, m, f, v`) devre dışı bırakarak 11'li heceyle anlamlı dörtlük kurma sanatıdır.
* **Dar Ayak:** *"-ık, -ük"* veya yalnızca tek bir zor kafiye sesiyle devam ettirilen, kelime haznesini hızla tüketen ayak türüdür.
* **Satranç / Zincirleme:** Bir dörtlüğün son sözcüğü veya hecesiyle yeni dörtlüğü başlatma ya da dize ortasından iç kafiye yürütme.
* **Dedim-Dedi:** Her dörtlüğü sabit *"Dedim... Dedi..."* diyalog kalıbıyla sürdürme zorunluluğu.

---

## 5. Tarihsel Ustalar ve Kültürlerarası Karşılaştırma

Anadolu geleneğinde **Aşık Şenlik**, **Aşık Sümmani**, **Erzurumlu Emrah**, **Dertli**, **Murat Çobanoğlu**, **Şeref Taşlıova** ve **Yaşar Reyhani** bu protokolün büyük ustalarıdır.

Dünya edebiyatında ise tamamen aynı çekirdek yapı farklı kültürlerde şu adlarla sahneye çıkmıştır:

| Kültür / Gelenek | Adı | Ortak Protokol Özellikleri |
| :--- | :--- | :--- |
| **Anadolu** | Aşık Atışması (*Fasıl*) | Ayak kilidi, ölçü birliği, muamma, dinleyici hakemliği, mahlasla barış kapanışı |
| **İskandinav / Cermen** | *Flyting* (örn. *Lokasenna*) | Şiirsel ölçü altında karşılıklı zeka, soy ve cesaret sınaması |
| **Ortaçağ Oksitan (Fransa)** | *Partimen / Tenson / Joc Partit* | Troubadour ozanlarının belirlenmiş kafiye şeması ve soru-cevap etrafında doğaçlama şiir düellosu |
| **Klasik Arap Geleneği** | *Nekâiz* (Cerîr ve Ferezdak) | Aynı vezin ve kafiyede (kafiye kilidiyle) karşılıklı hiciv ve övünme şiirleri |

---

## İlgili Modüller ve Veri Şemaları

* [schemas/asik_fasli_state_machine.json](../schemas/asik_fasli_state_machine.json) — Durum makinesi JSON şeması
* [corpora/karsilastirmali-metin-analizleri.md](../corpora/karsilastirmali-metin-analizleri.md) — Karacaoğlan & Anadolu Aşıklığı vs. Troubadour karşılaştırması
* [README.md](../README.md) — Ana manifesto
