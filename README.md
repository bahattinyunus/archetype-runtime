> *“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”*  
> — **Bediüzzaman Said Nursî**

﻿# archetype-runtime

[![Lisans: CC BY-SA 4.0](https://img.shields.io/badge/Lisans-CC%20BY--SA%204.0-lightgrey.svg)](./LICENSE)
[![Alan: Narratoloji & Halkbilimi & Felsefe](https://img.shields.io/badge/Alan-Narratoloji%20%7C%20Halkbilimi%20%7C%20Felsefe-blue.svg)](#anlatı-mimarisinin-katmanları-sistem-modeli)
[![Şemalar: JSON & YAML](https://img.shields.io/badge/%C5%9Eemalar-JSON%20%7C%20YAML-success.svg)](#şemalar-ve-veri-modelleri)

> *"Oyuncular değişir, dekor yenilenir, sahne ışıklarının rengi farklılaşır; fakat insan kalbi aynı yerden kanamaya devam ettiği sürece oynanan piyes hep aynıdır."*

**`archetype-runtime`**; halk edebiyatı, karşılaştırmalı mitoloji, anlatıbilim (narratoloji), derinlik psikolojisi ve tarih felsefesi ekseninde **"İsimler, mekanlar ve yüzyıllar değişirken anlatılan hikayelerin, yakılan türkülerin ve tarihsel çatışmaların neden sabit kaldığı"** sorusunu inceleyen açık kaynaklı bir araştırma külliyatı ve yapısal veri deposudur.

Bu proje, insanlık tarihindeki anlatıları tekil ve rastlantısal olaylar olarak değil; kolektif hafızanın sabit çekirdeği (`kernel`) üzerinde her çağda yeni aktörlerle (`instance`) ayağa kalkan **evrensel bir çalışma zamanı (runtime)** olarak modeller.

---

## İçindekiler

1. [Temel Tez: Değişmeyen Çekirdek, Değişen Aktörler](#temel-tez-değişmeyen-çekirdek-değişen-aktörler)
2. [Büyük Alıntılar Külliyatı: Düşünürler ve Halkbilimciler Ne Diyor?](#büyük-alıntılar-külliyatı-düşünürler-ve-halkbilimciler-ne-diyor)
   - [1. Karşılaştırmalı Mitoloji ve Monomit](#1-karşılaştırmalı-mitoloji-ve-monomit)
   - [2. Yapısalcı Halkbilim ve Anlatı Biçimbilimi](#2-yapısalcı-halkbilim-ve-anlatı-biçimbilimi)
   - [3. Türk Halk Edebiyatı, Türküler ve Aşıklık Geleneği](#3-türk-halk-edebiyatı-türküler-ve-aşıklık-geleneği)
   - [4. Derinlik Psikolojisi ve Kolektif Bilinçdışı](#4-derinlik-psikolojisi-ve-kolektif-bilinçdışı)
   - [5. Tarih Felsefesi, Ebedi Dönüş ve İnsan Doğası](#5-tarih-felsefesi-ebedi-dönüş-ve-insan-doğası)
3. [Anlatı Mimarisinin Katmanları (Sistem Modeli)](#anlatı-mimarisinin-katmanları-sistem-modeli)
4. [Karşılaştırmalı Matris: Türküler ve Evrensel Karşılıkları](#karşılaştırmalı-matris-türküler-ve-evrensel-karşılıkları)
5. [Aşık Atışmaları: Sözlü Geleneğin Protokolü](#aşık-atışmaları-sözlü-geleneğin-protokolü)
6. [Depo Mimarisi ve Modüller](#depo-mimarisi-ve-modüller)
7. [Şemalar ve Veri Modelleri](#şemalar-ve-veri-modelleri)
8. [Kaynakça](#kaynakça)
9. [Lisans](#lisans)

---

## Temel Tez: Değişmeyen Çekirdek, Değişen Aktörler

Bir türkü yakıldığında, bir aşık meydanda sazını eline aldığında ya da bir devlet yükselip çöktüğünde; ortaya çıkan şey sıfırdan yazılmış bir senaryo değildir. İnsanlığın temel varoluşsal gerilimleri —**kavuşamama, gurbet, adalet arayışı, iktidar hırsı, ihanet, ölüm ve yazgıya başkaldırı**— tarih boyunca sabit kalmıştır.

Anlatıbilim (narratoloji) ve halkbilim bu durumu iki katmanda açıklar:

* **Değişken Katman (Yüzey / Parametreler):** Kahramanın adı (*Kerem, Ferhat, Orpheus, Hamlet*), mekan (*Erzurum yaylası, Yemen çölleri, Truva surları*), çağın araçları (*kılıç, mavzer, telgraf*) ve yerel ağız.
* **Sabit Katman (Çekirdek / Arketip):** Ayrılık anı, eşiği geçme, engelleyici otorite (*zalim bey, katı baba, kader*), sınav, dönüşüm ve ağıt/kavuşma.

---

## Büyük Alıntılar Külliyatı: Düşünürler ve Halkbilimciler Ne Diyor?

> Külliyatın tamamı (Doğu ve Batı düşüncesinden 55+ seçme alıntı) için bkz: [corpora/alinti-antolojisi.md](./corpora/alinti-antolojisi.md).

### 1. Karşılaştırmalı Mitoloji ve Monomit

> *"Binbir farklı yüzle karşımıza çıkan kahraman, aslında hep aynı yolculuğa çıkar: Bilinen dünyadan ayrılır, sınavlardan geçer, bir dönüşüm yaşar ve geri döner. Değişen sadece kahramanın üzerindeki kıyafetler ve çağın dekorudur."*  
> — **Joseph Campbell**, *Kahramanın Sonsuz Yolculuğu (The Hero with a Thousand Faces)*

> *"Yunan tragedyası, Toltek efsanesi ya da bir Anadolu halk hikayesi... Hepsi insan ruhunun aynı derin kuyusundan su çeker. Mitoloji, tek bir insanın rüyası; rüya ise tek bir insanın mitolojisidir."*  
> — **Joseph Campbell**, *Mitolojinin Gücü*

> *"Edebiyat, kendi ilkelerini kendi içinde barındıran özerk bir yapıdır. Tüm anlatılar, insan arzusunun doğayla ve toplumla kurduğu dört temel mevsimsel döngünün (bahar/komedi, yaz/romans, güz/tragedya, kış/ironi) etrafında döner."*  
> — **Northrop Frye**, *Eleştirinin Anatomisi (Anatomy of Criticism)*

> *"İnsanoğlunun anlattığı bütün hikayeler, gerçekte sonlu sayıdaki temel olay örgüsünün —Canavarı Yenmek, Paçavradan Zenginliğe, Arayış, Yolculuk ve Dönüş, Komedi, Tragedya, Yeniden Doğuş— çağın diliyle yeniden örülmesinden ibarettir."*  
> — **Christopher Booker**, *Yedi Temel Senaryo (The Seven Basic Plots)*

### 2. Yapısalcı Halkbilim ve Anlatı Biçimbilimi

> *"Masallarda değişen şeyler kişilerin adları ve nitelikleridir; değişmeyen şeyler ise eylemleri ve işlevleridir. Bu durum, anlatıların son derece sınırlı sayıda kalıptan beslendiğini ve tüm masalların tek bir yapısal tipe indirgenebileceğini gösterir."*  
> — **Vladimir Propp**, *Masalın Biçimbilimi (Morphology of the Folktale)*

> *"Sözlü kültürde şair ya da ozan, masa başında kelime arayan modern bir yazar değildir; o, geleneğin yüzyıllar içinde damıttığı 'hazır formülleri' ve 'kalıp temaları' icra anında hızla birleştiren bir ustadır."*  
> — **Albert Bates Lord**, *Anlatıcılar ve Şarkıcılar (The Singer of Tales)*

> *"İnsan zihninin işleyiş yasaları her yerde ve her çağda aynıdır. Mitlerin görünürdeki sonsuz çeşitliliği altında, zihnin ikili karşıtlıkları (yaşam-ölüm, doğa-kültür, biz-öteki) çözmeye çalışan değişmez bir mantık yapısı yatar."*  
> — **Claude Lévi-Strauss**, *Yapısal Antropoloji*

> *"Bir anlatının yüzeyinde yüzlerce karakter görünebilir; ancak derin yapıda yalnızca altı eyleyen (özne, nesne, gönderen, alıcı, yardımcı ve engelleyici) arasındaki gerilim işler."*  
> — **Algirdas Julien Greimas**, *Yapısal Anlambilim (Sémantique structurale)*

### 3. Türk Halk Edebiyatı, Türküler ve Aşıklık Geleneği

> *"Halk şairi, geleneğin kendisine devrettiği hazır kalıpları, mazmunları ve ezgileri alır; bunları kendi çağının ve kendi yöresinin acısıyla yoğurup yeniden söyler. Anlatılan olay yeni gibi görünse de türkünün ruhu ve iskeleti kadimdir."*  
> — **Pertev Naili Boratav**, *100 Soruda Türk Halk Edebiyatı*

> *"Türkü, bireysel bir iç döküşten öte, toplumun ortak vicdanında ve estetik süzgecinde işlenerek anonimleşen bir bellek kaydıdır. Her yeni icracı, türküye kendi yaşadığı coğrafyanın ve zamanın mührünü vururken ana gövdeyi korur."*  
> — **İlhan Başgöz**, *Türkü*

> *"Aşık edebiyatı, İslamiyet öncesi ozan-baksı geleneğinin kopuzdan saza, şaman törenlerinden tekke ve kahvehane meclislerine aktarılmış kesintisiz bir devamıdır. Biçim ve mekan değişmiş, fakat sözün toplumsal işlevi ve deyiş kalıpları asırlarca yaşamıştır."*  
> — **Mehmed Fuad Köprülü**, *Edebiyat Araştırmaları*

> *"Halk hikayelerinde aşıkların bade içip rüyada sevgiliyi görmeleri, gurbete çıkmaları, dağlara ve turnalara seslenmeleri tesadüfi süslemeler değil; anlatının iskeletini ayakta tutan vazgeçilmez yapı taşlarıdır."*  
> — **Fikret Türkmen**, *Aşık Garip Hikayesi Üzerinde Mukayeseli Bir Araştırma*

### 4. Derinlik Psikolojisi ve Kolektif Bilinçdışı

> *"Bireysel bilinçdışının altında, tüm insanlığın ortak mirası olan ve kalıtımla aktarılan bir 'kolektif bilinçdışı' yatar. Arketipler, insanlığın en eski çağlardan beri tekrar tekrar yaşadığı tipik durumların ruhsal tortularıdır."*  
> — **Carl Gustav Jung**, *Dört Arketip*

> *"Büyük sanat eserlerinin ve halk efsanelerinin sırrı, onların şahsi olanı aşıp kolektif arketiplere dokunmasında yatar. Bir ozan arketiplerle konuştuğunda, tek bir sesle değil binlerce sesle birden konuşur."*  
> — **Carl Gustav Jung**, *Ruh ve Sanat*

> *"Geleneksel toplumların insanı için tarihsel olayların tek başına bir değeri yoktur; bir olay ancak kadim bir arketipi tekrarladığı ve kozmik bir modeli yeniden canlandırdığı ölçüde anlam ve gerçeklik kazanır."*  
> — **Mircea Eliade**, *Ebedi Dönüş Mitosu (The Myth of the Eternal Return)*

### 5. Tarih Felsefesi, Ebedi Dönüş ve İnsan Doğası

> *"Geçmişler geleceğe, suyun suya benzemesinden daha çok benzer."*  
> — **İbn Haldun**, *Mukaddime*

> *"Devletlerin de tıpkı insanlar gibi doğal bir ömrü vardır: Göçebelik ve dayanışma (asabiyet) ile kurulur, yerleşiklik ve refahla zirveye çıkar, lüks ve rehavetle çürüyüp yerini yeni bir güce bırakır. İsimler değişir, kanun değişmez."*  
> — **İbn Haldun**, *Mukaddime*

> *"Tarih kitaplarını okumak, kaleydoskopa bakmaya benzer: Her çevirişte cam parçaları farklı şekiller oluşturur, ama içinde hep aynı cam parçaları vardır. Tarihin şiarı daima aynıdır: Eadem, sed aliter (Aynı şeyler, sadece farklı biçimlerde)."*  
> — **Arthur Schopenhauer**, *İsteme ve Tasarım Olarak Dünya*

> *"Ulusların tarihi ebedi bir ideal tarihin (storia ideale eterna) üzerinde döner: İlahi çağ, kahramanlık çağı ve insanlık çağı; ardından çöküşle birlikte yeniden başlayan büyük dönüş (corso e ricorso)."*  
> — **Giambattista Vico**, *Yeni Bilim (Scienza Nuova)*

> *"Her şey gider, her şey geri gelir; varlık çarkı sonsuza dek döner. Her şey ölür, her şey yeniden çiçek açar; varlık yılı sonsuza dek koşar."*  
> — **Friedrich Nietzsche**, *Böyle Buyurdu Zerdüşt*

> *"Bütün dünya bir sahnedir ve bütün erkekler ve kadınlar sadece birer oyuncu. Girerler ve çıkarlar; her biri kendi zamanında pek çok rol oynar."*  
> — **William Shakespeare**, *Size Nasıl Geliyorsa (As You Like It)*

> *"Güneşin altında yeni hiçbir şey yoktur. 'Bak, bu yenidir!' denilen şey bile bizden önceki çağlarda çoktan var olmuştur."*  
> — **Vaiz (Ecclesiastes)**, 1:9

---

## Anlatı Mimarisinin Katmanları (Sistem Modeli)

```text
+-----------------------------------------------------------------------+
|  KATMAN 4: İCRA VE YERELLEŞTİRME (Instance / Runtime Context)         |
|  Yöre ağzı, makam/ezgi (Bozlak, Maya, Hoyrat), güncel isim ve mekan   |
+-----------------------------------------------------------------------+
                                   ▲
                                   │ (Enjekte Edilir)
+-----------------------------------------------------------------------+
|  KATMAN 3: SÖZLÜ FORMÜL VE PROTOKOL (Formulaic Syntax)                |
|  Ayak (kafiye/redif), mahlas, turna/dağ mazmunları, 31 Propp işlevi   |
+-----------------------------------------------------------------------+
                                   ▲
                                   │ (Yapılandırır)
+-----------------------------------------------------------------------+
|  KATMAN 2: ARKETİPSEL ÇEKİRDEK (Archetype Kernel)                     |
|  Aşık, Maşuk, Engelleyici Otorite, Hızır/Yardımcı, Gurbet, Sınav      |
+-----------------------------------------------------------------------+
                                   ▲
                                   │ (Beslenir)
+-----------------------------------------------------------------------+
|  KATMAN 1: İNSAN DOĞASI VE VAROLUŞSAL GERİLİM (Hardware / Axiom)      |
|  Arzu, ayrılık acısı, ölüm korkusu, adalet arayışı, iktidar istenci   |
+-----------------------------------------------------------------------+
```

---

## Karşılaştırmalı Matris: Türküler ve Evrensel Karşılıkları

| Anlatı Kalıbı | Türk Halk Geleneğindeki İzdüşümü | Dünya Mitolojisi ve Edebiyatındaki Karşılığı | Değişmeyen Çekirdek Çatışma |
| :--- | :--- | :--- | :--- |
| **Gurbet & Sıla** | Yemen Türküleri, Uzun Havalar, *Allı Turnam*, *Çarşambayı Sel Aldı* | Homeros (*Odysseia*), Sürgün ve eve dönüş mitleri | Köklerinden koparılma ve mekansal yabancılaşma |
| **İmkansız Aşk** | *Kerem ile Aslı*, *Tahir ile Zühre*, *Arzu ile Kamber* | *Orpheus ve Eurydice*, *Tristan ve Iseult*, *Romeo ve Juliet* | Toplumsal sınırlar, statü ve doğaya çarpan mutlak arzu |
| **Söz Düellosu** | Aşık Atışmaları (Karacaoğlan, Emrah, Sümmani, Reyhani, Şeref Taşlıova) | İskandinav *Flyting*, Fransız Troubadour *Partimen / Tenson* | Zeka, gelenek hakimiyeti ve söz ustalığı üzerinden üstünlük |
| **Zulme Başkaldırı** | Köroğlu, Dadaloğlu (*"Ferman padişahınsa dağlar bizimdir"*), Pir Sultan | Prometheus, Robin Hood, Antik tragedyada otorite çatışması | Bireysel onur ve halk vicdanının katı otoriteye direnişi |
| **Yazgı & Ağıt** | Eşkıya türküleri (*Hekimoğlu*, *Çakıcı*), kan davası ve ölüm ağıtları | Sofokles (*Kral Oidipus*), Antik Yunan tragedyaları | İnsanın kendi kaderiyle kaçınılmaz karşılaşması |
| **Ölümle Pazarlık** | Dede Korkut (*Duha Koca Oğlu Deli Dumrul*) | Euripides (*Alkestis*), Gılgamış Destanı | Can yerine can arayışı, kibrin kırılması ve sevginin bedeli |

---

## Aşık Atışmaları: Sözlü Geleneğin Protokolü

Aşık atışması, dışarıdan bakıldığında tamamen anlık bir doğaçlama gibi görünse de katı bir durum makinesi (state machine) ve protokol kurallarıyla işler (ayrıntılar için bkz. [docs/03-asik-atismasi-protokolu.md](./docs/03-asik-atismasi-protokolu.md) ve [schemas/asik_fasli_state_machine.json](./schemas/asik_fasli_state_machine.json)):

1. **Hoşlama (Handshake):** Aşıkların meclisi ve birbirini selamladığı, saygı bildirdiği giriş faslı.
2. **Hatırlatma / Canlandırma:** Usta malı deyişlerin okunarak geleneğe bağlanıldığı ve ortak hafızanın tazelendiği aşama.
3. **Tekellüm (Ana Söz Düellosu):** Asıl atışma bölümüdür. İlk aşığın açtığı *ayak* (kafiye ve redif düzeni) diğer aşık tarafından bozulmadan sürdürülmek zorundadır.
4. **Muamma ve Bağlama:** Aşıkların birbirini dini, tasavvufi, tarihi veya doğaya dair bilmecelerle (*muamma*) sınadığı entelektüel çarpışma evresi.
5. **Daraltma (Stress Test):** Yarışmanın zirvesidir. *Lebdeğmez* (dudak ünsüzleri olan `b, p, m, f, v` harflerini kullanmadan söyleme) veya belirli harfleri yasaklama yoluyla alan daraltılır.
6. **Uğurlama ve Mahlas (Session Close):** Aşıkların son dörtlükte kendi adlarını (*mahlas / tapşırma*) söyleyerek hasımlığı bitirdiği ve helalleştiği kapanış protokolü.

---

## Depo Mimarisi ve Modüller

```text
archetype-runtime/
├── README.md                                  # Ana manifesto, felsefi-edebi külliyat, alıntı arşivi ve matris
├── LICENSE                                    # CC-BY-SA-4.0 (Kültürel ve akademik paylaşım lisansı)
├── docs/
│   ├── 01-monomit-ve-yapisal-fonksiyonlar.md  # Campbell, Propp, Frye, Greimas ve Booker teorileri
│   ├── 02-turku-ve-halk-hikayesi-motoru.md    # Boratav, Başgöz, Köprülü; varyantlaşma ve formül teorisi
│   ├── 03-asik-atismasi-protokolu.md          # Ayak, mahlas, muamma, daraltma ve fasıl algoritması
│   ├── 04-kolektif-bilincdisi-arketipler.md   # Carl Gustav Jung, Mircea Eliade, Claude Lévi-Strauss analizleri
│   └── 05-tarih-ve-insan-dogasi-dongusu.md    # İbn Haldun, Schopenhauer, Vico, Nietzsche (Bengi Dönüş)
├── schemas/
│   ├── propp_31_islev.json                    # Vladimir Propp'un 31 anlatı işlevinin JSON şeması
│   ├── turku_motif_indeksi.yaml               # Gurbet, sıla, kavuşamama, zulüm motifleri veri modeli
│   └── asik_fasli_state_machine.json          # Aşık fasıllarının durum makinesi (State Machine) tanımı
└── corpora/
    ├── karsilastirmali-metin-analizleri.md    # Kerem ile Aslı vs. Orpheus; Karacaoğlan vs. Troubadour vb.
    └── alinti-antolojisi.md                   # Doğu ve Batı düşüncesinden 55+ temel metin alıntısı
```

| Katman | Dosya | İçerik Özeti |
| :--- | :--- | :--- |
| **Kuram** | [docs/01-monomit-ve-yapisal-fonksiyonlar.md](./docs/01-monomit-ve-yapisal-fonksiyonlar.md) | Monomit, 31 Propp işlevi, Frye'ın 4 mitosu, Greimas eyleyenler şeması, Booker'ın 7 senaryosu |
| **Sözlü Motor** | [docs/02-turku-ve-halk-hikayesi-motoru.md](./docs/02-turku-ve-halk-hikayesi-motoru.md) | Türkülerin yakılma ve varyantlaşma mekanizması, sözlü formül kuramı, halk hikayesi yapısı |
| **Protokol** | [docs/03-asik-atismasi-protokolu.md](./docs/03-asik-atismasi-protokolu.md) | Aşık faslının 6 evresi, ayak kilidi, muamma, lebdeğmez ve kültürlerarası karşılaştırmalar |
| **Psikoloji** | [docs/04-kolektif-bilincdisi-arketipler.md](./docs/04-kolektif-bilincdisi-arketipler.md) | Jung arketipleri, Eliade'ın kutsal zamanı, Lévi-Strauss'un ikili karşıtlıkları |
| **Tarih Döngüsü** | [docs/05-tarih-ve-insan-dogasi-dongusu.md](./docs/05-tarih-ve-insan-dogasi-dongusu.md) | İbn Haldun asabiyet çemberi, Vico *corso-ricorso*, Schopenhauer, Nietzsche ve makro döngüler |
| **Karşılaştırma** | [corpora/karsilastirmali-metin-analizleri.md](./corpora/karsilastirmali-metin-analizleri.md) | 5 derinlikli karşılaştırmalı vaka incelemesi (Kerem-Orpheus, Karacaoğlan-Troubadour, Köroğlu-Prometheus, Deli Dumrul-Alkestis, Yemen-Odysseia) |
| **Antoloji** | [corpora/alinti-antolojisi.md](./corpora/alinti-antolojisi.md) | 5 tematik bölümde numaralandırılmış 55+ seçme alıntı |

---

## Şemalar ve Veri Modelleri

Depo içerisinde edebi ve tarihsel metinlerin yapısal analizini yapmak üzere hazırlanmış makine-okunur şemalar bulunur:

* **[schemas/propp_31_islev.json](./schemas/propp_31_islev.json):** Vladimir Propp'un masallar için çıkardığı 31 temel eylem işlevinin ve 7 eylem alanının Türkçe karşılıkları ve Anadolu halk hikayesi eşleşmeleri.
* **[schemas/turku_motif_indeksi.yaml](./schemas/turku_motif_indeksi.yaml):** Anadolu türkülerinde tekrar eden 10 ana motif sınıfının (`TRK-01`–`TRK-10`) hiyerarşik sınıflandırması.
* **[schemas/asik_fasli_state_machine.json](./schemas/asik_fasli_state_machine.json):** Bir aşık atışmasının başlangıçtan mahlas aşamasına kadar durum geçiş kuralları, kısıtları ve daraltma kipleri.

---

## Kaynakça

1. **Başgöz, İlhan.** *Türkü*. Pan Yayıncılık, 2008.
2. **Booker, Christopher.** *The Seven Basic Plots: Why We Tell Stories*. Continuum, 2004.
3. **Boratav, Pertev Naili.** *100 Soruda Türk Halk Edebiyatı*. Bilgesu Yayıncılık, 2012.
4. **Campbell, Joseph.** *Kahramanın Sonsuz Yolculuğu* (Çev. Sabri Gürses). İthaki Yayınları, 2017.
5. **Eliade, Mircea.** *Ebedi Dönüş Mitosu* (Çev. Ümit Altuğ). İmge Kitabevi, 1994.
6. **Frye, Northrop.** *Eleştirinin Anatomisi* (Çev. Hande Koçak). Ayrıntı Yayınları, 2015.
7. **Greimas, Algirdas Julien.** *Sémantique structurale*. Larousse, 1966.
8. **Günay, Umay.** *Türkiye'de Aşık Tarzı Şiir Geleneği ve Rüya Motifi*. Akçağ Yayınları, 1992.
9. **İbn Haldun.** *Mukaddime* (Haz. Süleyman Uludağ). Dergah Yayınları, 2013.
10. **Jung, Carl Gustav.** *Dört Arketip* (Çev. Zehra Aksu Yılmazer). Metis Yayınları, 2003.
11. **Köprülü, Mehmed Fuad.** *Edebiyat Araştırmaları*. Türk Tarih Kurumu Yayınları, 1999.
12. **Lévi-Strauss, Claude.** *Yapısal Antropoloji* (Çev. Adnan Kahiloğulları). İmge Kitabevi, 2012.
13. **Lord, Albert Bates.** *The Singer of Tales*. Harvard University Press, 1960.
14. **Nietzsche, Friedrich.** *Böyle Buyurdu Zerdüşt* (Çev. Mustafa Tüzel). Türkiye İş Bankası Kültür Yayınları, 2011.
15. **Propp, Vladimir.** *Masalın Biçimbilimi* (Çev. Mehmet Rifat - Sema Rifat). Türkiye İş Bankası Kültür Yayınları, 2018.
16. **Schopenhauer, Arthur.** *İsteme ve Tasarım Olarak Dünya* (Çev. Levent Özşar). Biblos Kitabevi, 2005.
17. **Türkmen, Fikret.** *Aşık Garip Hikayesi Üzerinde Mukayeseli Bir Araştırma*. Atatürk Üniversitesi Yayınları, 1974.
18. **Vico, Giambattista.** *Yeni Bilim* (Çev. Sema Önal). Doğu Batı Yayınları, 2007.

---

## Lisans

Bu külliyat, kültürel ve akademik paylaşımı desteklemek amacıyla **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** lisansı ile sunulmuştur. Ayrıntılar için [LICENSE](./LICENSE) dosyasına bakınız.

---

<p align="center">
  <em>“İnsan bu dünyaya ilim ve dua vasıtasıyla tekemmül etmek için gelmiştir.”</em><br>
  <sub>— Bediüzzaman Said Nursî</sub>
</p>
