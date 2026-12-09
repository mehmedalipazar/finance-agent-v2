# Metodoloji — BIST100 Günlük Rapor Sistemi (v2)

> **v2 nedir:** v1 (16 Haz – 17 Eyl 2026, 66 rapor) ölçüldü ve üç aylık aktif yönetimin
> kuruluş portföyüne dokunmamaya göre **13,7 puan sermaye kaybettirdiği** bulundu
> (1.000 TL → 910 TL; dokunulmasaydı 1.047 TL). Kök sebep tek bir mekanizmaydı:
> **kesilen ismin fiyatı defterden düşüyordu**, dolayısıyla "stop disiplini çalışıyor"
> iddiasını çürütecek veri yapısal olarak üretilemiyordu. §4.2, §6.2 ve §7 bunu kapatır.
> Tam kök-neden analizi: `docs/ROOT-CAUSE-v1.md`. v1 raporları bu repoda tutulmaz (§8).

Bu belge, günlük raporların ve performans defterinin (ledger) tek otoriter metodoloji kaynağıdır.
Günlük raporlar buradaki kurallara uyar; kurallar değişecekse ÖNCE bu dosya güncellenir.

## 1. Sistem özeti

Hafta içi her sabah ~10:30 TRT'de (seans içi) bir Claude Code cloud rutini çalışır:
borsa-mcp'den canlı veri çeker, ledger'ı günceller, `scripts/compute_perf.py` ile performansı
deterministik hesaplar, günün raporunu `reports/YYYY-MM-DD-bist100.md` olarak yazar ve
doğrudan `main`'e push eder.

## 2. Dosyalar

| Dosya | İçerik | Kim günceller |
|-------|--------|---------------|
| `data/prices.csv` | Yalnızca **kesinleşmiş** gün-sonu kapanışlar (`date,ticker,close`). Intraday değer GİRİLMEZ. | Rutin, her sabah **dünün** kapanışlarını ekler — **açık + izleme + KAPANMIŞ tüm tickerlar** (§6.2) |
| `data/positions.csv` | Pozisyon defteri: giriş tarihi/kapanışı, stop (initial + current), hedef, durum (open / watchlist / closed) | Rutin, yalnızca giriş/çıkış/stop-değişikliğinde |
| `data/weights.csv` | Günlük örnek portföy ağırlıkları + Δ + değişim tetiği | Rutin, her rapor günü 5 satır ekler |
| `data/triggers.csv` | Aktif izleme tetikleri (rotasyon, overweight, kesim koşulları) | Rutin, her gün durumları günceller (active/fired/expired) |
| `scripts/compute_perf.py` | Deterministik getiri/alfa/kesim maliyeti/model portföy hesabı; markdown üretir (§4) | Elle (metodoloji değişirse) |
| `scripts/ledger_brief.py` | Günlük LEDGER ÖZETİ: backfill listesi, açık pozisyonlar, son ağırlıklar, aktif tetikler (§6.3) | Elle |
| `scripts/validate_ledger.py` | Defter kurallarının mekanik denetimi; HATA varsa commit edilmez (§6.4) | Elle |
| `scripts/fetch_closes.py` | Kesinleşmiş kapanışlar için ikinci kanal (§6.1) | Elle |
| `scripts/ledger.py` | Yukarıdaki üç script'in ortak yardımcıları (izleme penceresi, seans takvimi, metin tavanları) | Elle |
| `tests/` | Script testleri — her biri ölçülmüş bir hatayı kilitler (`python3 -m unittest discover -s tests`) | Elle |
| `.github/workflows/ledger.yml` | Her push'ta testler + `validate_ledger.py` (rutinin push'unu bağımsız denetler) | Elle |
| `reports/` | Günlük raporlar (insan-okur anlatı katmanı) | Rutin |

## 3. Fiyat çapası kuralları (KRİTİK)

1. **Skorlama = kesinleşmiş kapanış.** Tüm getiri/alfa hesapları `data/prices.csv`'deki
   settled kapanışlarla yapılır (giriş çıpası dahil: `positions.csv.entry_close`).
2. **Intraday yalnızca gösterimdir.** Rutin 10:30'da çalıştığı için o günün oturmuş kapanışı
   henüz yoktur; raporda "bugünün fiyatı" (~15 dk gecikmeli TradingView/borsapy + İş Yatırım
   çapraz teyitli) yalnızca güncel durum, giriş bölgesi ve stop/hedef demirlemesi için kullanılır.
   **Intraday değer alfa hesabına ve prices.csv'ye girmez.**
   Gerekçe: 30 Haz'da XU100 10:32 intraday 14.270 yazılmışken kesin kapanış 14.121 geldi;
   1 Tem'de 10:32 intraday 14.086 iken kesin kapanış 14.350 geldi — intraday çapa alfayı
   ±1-2 puan oynatabiliyor (endeks-print artefaktı).
3. **Her sabah backfill:** rutin, `get_historical_data` ile eksik işlem günlerinin
   kapanışlarını (open + watchlist + **kapanmış <60 seans** tickerlar + XU100, §6.2)
   `prices.csv`'ye ekler. Liste `scripts/ledger_brief.py`'den gelir.
4. **XU100 kaynağı `get_historical_data`'dır.** (`get_index_data` XU100 için yalnızca
   metadata döndürüyor — bilinen yapısal limit, her gün yeniden raporlanmaz.)
5. `get_quick_info` BIST'te güvenilmez → kullanılmaz.

## 4. Performans ölçümü

- **Alfa = hisse getirisi − aynı dönem XU100 getirisi** (iki bacak da settled close).
  Mutlak getiri tek başına asla sunulmaz (KURAL 6).
- **MANŞET METRİK = PROGRAM SİCİLİ (v2'de değişti):** açık **ve kapanmış** tüm
  pozisyonların eşit-ağırlık ortalaması. XU100 bacağı isim bazında kendi giriş tarihinden
  bileşiklenir. (`weights.csv`'deki örnek ağırlıklar anlatı katmanıdır.)
  **Gerekçe:** v1'de manşet yalnızca AÇIK pozisyonları kapsıyordu. 17 Eylül'de bu
  **+%4,01** gösterirken 9 kapanmış pozisyonun ortalaması **−2,80 puan**dı ve hiçbir yerde
  toplanmıyordu; gerçek portföy ise −%9 idi. Kapanmış pozisyonu manşetten dışlamak,
  sicili hayatta kalanlarla ölçmektir.
- **İKİNCİ MANŞET — zaman-ağırlıklı seri:** günlük eşit-ağırlık getiri zinciri, her gün
  **o gün fiilen açık olan** pozisyonlarla kurulur. v1 seriyi "bugün hâlâ açık olan"
  isimlerle geriye doğru kuruyordu; 2026-07-20'de bu, portföyü tek isimle (GARAN) temsil
  edip **−%11,34 / −8,43pp** yazıyordu — o gün 5 isim vardı ve gerçek okuma
  **−%0,21 / +2,61pp** idi. Maks. rölatif düşüş de bu seriden gelir.
- **Kapanmış pozisyonlarda İKİ bacak da `exit_date`'te dondurulur** (2026-08-27'de
  düzeltildi; 08-24 METODOLOJİ tetiği). Hisse bacağı `exit_close`'ta durur, XU100 bacağı da
  aynı tarihteki kapanışta durur — böylece realize alfa aynı dönemi ölçer. Eski davranış
  (XU100 bacağının bugüne uzaması) TUPRS'ta 8,4 puanlık sahte sapma üretiyordu.
  `exit_date` prices.csv'de yoksa o tarihten önceki son kapanış kullanılır.
- **Watchlist** isimleri (ör. THYAO) portföye dahil edilmez; karşılaştırma için ayrı satırda izlenir.
- Rapordaki geçmiş performans bölümü `compute_perf.py` çıktısından AYNEN alınır;
  model elle getiri/alfa hesaplamaz.
- Tarihsel not: 16-17 Haz girişleri rapor anında intraday fiyatla yazılmıştı
  (`positions.csv.report_price`); resmi seri giriş gününün kesinleşmiş kapanışını
  (`entry_close`) kullanır. Eski raporlardaki alfalarla ±0,5 puan fark bundandır.

### 4.2 KESİM MALİYETİ ÖLÇÜMÜ (v2 — ZORUNLU, çürütücü kanıt üretir)

Kapanan **her** pozisyon için `compute_perf.py` şunu hesaplar ve rapora yazar:

```
realize alfa      = (çıkış/giriş − 1) − (XU100(çıkış)/XU100(giriş) − 1)
tutsaydık alfa    = (son/giriş − 1)   − (XU100(son)/XU100(giriş) − 1)
kesimin faydası   = realize alfa − tutsaydık alfa      (+ ise kesim DOĞRUYDU)
```

`son` = ismin **izlenen son kapanışıdır** ve **iki bacak da o tarihte durur** (2026-09-21
düzeltmesi). 60 seanslık izleme penceresi (§6.2) dolduğunda hisse bacağı donar; eski kod XU100
bacağını as-of'a uzatmaya devam ediyordu — bu, penceresi dolan her isimde her gün büyüyen
sahte bir "tutsaydık alfa" üretecekti (ilk vaka Ekim sonunda oluşacaktı; oluşmadan kapatıldı).

**"Ölçülemedi" iki ayrı durumdur** (2026-09-21 düzeltmesi):
- ⏳ **Henüz ölçülemez:** çıkış as-of seansındadır, çıkış sonrası seans henüz yoktur. İhlal
  DEĞİLDİR; ilk ölçüm bir sonraki backfill'de gelir. (KURAL 10 gereği yine de kuralın lehine sayılmaz.)
- ⚠ **Ölçülemedi:** çıkıştan sonra seans geçti ama fiyat yok, ya da izleme 60 seanstan önce
  kesilmiş. Bu §6.2 ihlalidir.
Eski kod ikisini de "§6.2 ihlali" diye raporluyordu; 09-21'de VAKBN (çıkış = as-of) için
sahte alarm üretti.

**Bu bölümün varlık sebebi:** v1'de stop disiplini **yanlışlanamaz** bir iddiaydı.
Doğrulayan kanıt her kesimde otomatik birikiyordu (n=8 → "KANIT"), çürüten kanıt ise
hiç birikemiyordu çünkü çıkan ismin fiyatı `prices.csv`'den düşüyordu — 9 kesimin
**6'sı ölçülemez** durumdaydı. Kural, kendisini çürütecek veriyi silen bir defterle
birlikte çalışıyordu.

v2 backfill'i sonrası 9 kesimin 9'u ölçüldü: **net −74,70 puan, doğru kesim 1/9**
(TUPRS tek başına −53,52 puan). Yani v1'in "KANIT n=8" ilan ettiği kural, ölçülebilir
hâle gelir gelmez **tersine** çıktı.

**Bağlayıcı sonuç:** bir kesim kuralı, kesim maliyeti bölümünde **net pozitif** olmadan
"çalışıyor" ilan EDİLEMEZ. Tetiğin ateşlemiş olması kuralın doğruluğu değildir.

### 4.3 MODEL PORTFÖY — 1.000 TL testi (2026-09-21 — `compute_perf.py` §E)

§C eşit ağırlıkla **isim seçimini** ölçer. Ama sermayeyi belirleyen yalnızca isim değildir:
ağırlık, nakit payı ve zamanlama da belirler. v1 kök neden analizinin en önemli sayısı
(1.000 TL → 910 TL) **elle, bir kez** hesaplanmıştı ve hiçbir rapor onu üretmiyordu. §E bu
ölçümü her gün deterministik üretir:

- `weights.csv`'de ilan edilen ağırlıklar (nakit dahil) birebir izlenir;
- **infaz = rapor gününün kesinleşmiş kapanışı** (rapor 10:30'da yayınlanır, kapanış ondan sonradır);
- **yalnızca ağırlık DEĞİŞTİĞİNDE işlem yapılır**, Δ=0 gününde pozisyon sürüklenir (raporu
  izleyen kimse "değişmedi" gününde yeniden dengeleme yapmaz);
- nakit getirisi %0, işlem maliyeti yok (ikisi de sonucu olduğundan İYİ gösterir);
- yanında **ağırlık devri** (nakit hariç Σ|Δ|) yazılır — KURAL 9 whipsaw'ının sayısal ölçüsü.

**Doğrulama:** motor v1 defterinde kök neden analizinin sayısını **kuruşu kuruşuna** üretir
(909,92 TL, 2026-09-16). v2 defterinde aynı tarih **906,67 TL**'dir; fark, aşağıdaki bulgudur.

**Bulgu — çıkışlar infaz edilemeyen fiyata demirli.** `positions.csv` bir kesimi, tetiği
ateşleyen **önceki** kesinleşmiş kapanışa yazar (ör. TCELL 07-24 → 103,70). Ama o kapanış
ancak ertesi sabah raporla öğrenilir; raporu izleyen biri en erken **rapor günü** satabilir
(TCELL 07-27 → 102,30). 10 kesimde fark iki yönlüdür (TUPRS 288,00 → 295,25 lehte; ISCTR
12,30 → 12,03 aleyhte). §B/§C bu yüzden **karar kalitesini**, §E **elde edilebilir sonucu**
ölçer; ikisi birlikte okunur ve **paranın cevabı §E'dir.**

### 4.4 GÜN İÇİ GİRİŞ RİSKİ (2026-11-30; L126'nın ön-kaydının uygulanması)

**Ön-kayıt (L126, 2026-09-03):** seans içi açılan pozisyonlarda giriş çıpası (gün içi
`report_price`) ile o günün kesinleşmiş kapanışı (`entry_close`) arasındaki sapma her vakada
ölçülür; |sapma| > %3 olan vaka sayısı n=3'e ulaştığında bu başlık yazılır. 2026-11-30'da
n=3 oldu: VAKBN 09-02 **+%4,80** · TCKRC 10-30 **−%4,09** · TOASO 11-27 **+%4,83**
(18 girişin diğer 15'inde |sapma| ≤ %1,84). İşaret karışıktır: iki vaka programın aleyhine,
biri lehine çalıştı. Yani sorun yön değil **belirsizliktir**.

**Kural (2026-11-30'dan itibaren, yalnızca ileriye dönük).** Bir isme yapılacak ağırlık
ARTIŞI (yeni giriş, geri giriş veya ekleme; Bant 1/2 dağıtımı dahil) için:
- **Yüksek oynaklık tanımı** (yeni bir eşik icat edilmedi; 7.9 öğreniminin mevcut "isme özgü
  hareket" tanımı kullanılır): son **5 kesinleşmiş seansın** en az birinde hissenin günlük
  getirisi, XU100'ün aynı günkü getirisinden **±3 puandan fazla** ayrışmıştır.
- Yüksek oynaklıktaki isimde artış **yarı boyutta** yapılır (ör. 5 puanlık dağıtım → 2,5;
  4 puanlık Bant 1 fazlalığı → 2). Kalan kısım §7.3 mekanizmasıyla devreder.
- Kural bir kesim/trim tetiği DEĞİLDİR; mevcut ağırlığı düşürmez.

**ÇÜRÜTME TESTİ (KURAL 10).** Yarıya indirilen her artışta kesilen yarı karşı-olgusal ekleme
olarak `triggers.csv`'ye işlenir (çıpa = infaz günü settled) ve §7.3 tek-isim tavanının testiyle
aynı formülle 60 ölçülen seans izlenir. Karşı-olgusal yarıların nakde göre toplam alfası
**pozitifse** kural geri alınır.

## 5. Yapısal veri limitleri (bir kez burada; günlük DÜRÜSTLÜK bölümünde TEKRARLANMAZ)

| Limit | Kabul edilen ikame |
|-------|--------------------|
| Analist hedefi tek besleme (yfinance konsensüsü; ikinci bağımsız feed yok) | Konsensüs dağılımı (düşük/ort/medyan/yüksek + analist sayısı) + hedefin ima ettiği F/K kıyası |
| Çeyreklik YoY kâr büyümesi % temiz çekilemiyor (İş Yatırım bankalarda sınırlı) | **KAP-teyitli EPS beat** yeterli kanıttır (ör. GARAN 28,07 vs 8,55) |
| Net borç/FAVÖK tekil çekilemiyor | **EV/FAVÖK** ikamesi (get_financial_ratios) |
| `get_economic_calendar` sık boş | `get_macro_data` + `get_bond_yields` + son PPK kararı [kaynaklı] |
| `get_news` (KAP/mynet akışı) sistematik olarak **boş** dönüyor — araç hata vermiyor, `successful_count: 1` ile sıfır kalem döndürüyor (2026-09-09'da n=4 eşiğine ulaşıldı: 08-27, 09-04, 09-08, 09-09) | Katalizör bacağının **resmî** kanıtı `get_earnings`'in **KAP bilanço tarihi + EPS beat**'idir. **Sınırı:** bilanço-dışı katalizörler (ihale, kapasite, sözleşme, ortaklık yapısı) bu araç setiyle **tespit edilemez** — bu, açıklanamayan fiyat hareketlerinin kalıcı bir kör noktasıdır ve bir hareketi "tez teyidi" saymamak için gerekçedir |
| `get_evds_data` API anahtarı istiyor (hosted MCP'de yok) | Katalog dışı EVDS verisine güvenilmez |
| `get_bond_yields` (TR) **veri döndürmüyor** — yalnızca metadata, araç hata vermiyor (2026-11-05'ten 12-01'e kadar çağrıldığı her gün; n≥15, aylık derin inceleme 12-01) | Tahvil eşikli tetikler (ör. L212) ölçülemez → expire edilir; makro bölümünde son PPK kararı + `get_macro_data` TÜFE kullanılır |
| `screen_securities(bist, value_stocks)` **sayısal alan döndürmüyor** — yalnızca sembol+isim, `additional_data` boş; araç hata vermiyor (2026-09-23'te n=3 eşiğine ulaşıldı: 09-21, 09-22, 09-23) | İkinci tarama kanalı yalnızca **aday havuzu** üretir; değer sıralaması `get_financial_ratios` + `get_sector_comparison` ile yapılır |
| `get_sector_comparison` emsaller için **EV/FAVÖK döndürmüyor** (yalnızca F/K + PD/DD) | §5.4'ün kol (ii) medyanı `get_financial_ratios` ile emsal emsal çekilir; en büyük ≥8 emsalden hesaplanır ve rapor kaç emsalle ölçüldüğünü yazar |
| **RSI-14 iki araçta AYRIŞIYOR:** `get_technical_analysis` (Wilder) ile `scan_stocks` sistematik olarak farklı okuma döndürüyor; fark isme göre 0,1–17,1 puan (2026-09-11'de n=4 eşiğine ulaşıldı: 09-08, 09-09, 09-10, 09-11 — TUPRS'ta 14,0 / 14,0 / 17,1 / 14,0 puan). Hangisinin doğru olduğu bu araç setiyle çözülemiyor | **Kararda MUHAFAZAKÂR okuma bağlayıcıdır** (bir eşiği geçmemek lehimize ise yüksek okuma, geçmek lehimize ise düşük okuma); raporda **iki değer de** gösterilir. RSI zaten tek başına karar üretmez — §5.2 gereği yalnızca pozisyon boyutlandırmasında uyarı sinyalidir |

Günlük DÜRÜSTLÜK bölümü yalnızca **o güne özgü** gerçek veri boşluklarını yazar.

### 5.1 Değer bacağı: sektör medyanı HEDEF HARİÇ hesaplanır (2026-08-27)

`get_sector_comparison`'un döndürdüğü `sector_median_pe` **hedef hisseyi de içerir**. Hedef,
emsal kümesinin ortanca ismiyse "F/K < sektör medyanı" testi matematiksel olarak dejenere olur
ve hisse ne kadar ucuz olursa olsun testi **asla geçemez**. Bu üç kez gerçekleşti:
BIMAS 16,75 vs 16,75 (08-25), ENJSA 19,09 vs 19,09 (08-25), BIMAS 17,00 vs 17,00 (08-27).

**Kural:** değer bacağı **`F/K < hedef HARİÇ emsal medyanı`** ile ölçülür. Ex-target medyan,
emsal listesinden hedef satırı çıkarılıp kalan F/K'ların ortancası alınarak hesaplanır ve
rapora **açıkça yazılır** (hem dahil hem hariç medyan gösterilir).

### 5.2 Kesim sonrası GERİ ALIM kapısı (2026-08-27)

08-24'te ölçüldü: TUPRS'ta geri alım kapısı "yeni katalizör + **RSI<60 pullback** + settled >291"
diye yazılmıştı; `settled >291` 07-31'de sağlandı ama **RSI<60 bir kez bile gelmedi** çünkü hisse
kesintisiz yükseldi. Kapı fiilen ulaşılamazdı ve 44 puan alfa maliyeti üretti. Güçlü trendde
"RSI düşsün de girelim" kapısı yapısal olarak açılmaz.

**Kural — kesilen bir isme geri giriş yalnızca şu ÜÇ şart birlikte sağlanırsa yapılır:**
1. **SEÇİM KRİTERİ'nin üç bacağı da TAZE veriyle geçer** (reel kâr büyümesi, ex-target medyan
   altı F/K veya EV/FAVÖK, son 3 ayda KAP-teyitli katalizör);
2. **Son kesinleşmiş kapanış ema20'nin ÜSTÜNDE** (trend onarımı — RSI eşiği DEĞİL);
3. **Çıkış tarihinden SONRA gelen, tarihli ve KAP-teyitli YENİ bir katalizör** vardır.

RSI artık geri alım kapısında **eşik değil**; yalnızca pozisyon boyutlandırmasında uyarı
sinyali olarak raporlanır (RSI yüksekse giriş **starter** boyutta yapılır).
Bu kural her isme simetrik uygulanır: 08-27 itibarıyla CCOLA'yı (settled 79,00 < ema20 81,44)
**açmaz**, AEFES'i (büyüme bacağı başarısız) **açmaz**.

### 5.3 BÜYÜME BACAĞI **FAALİYET KÂRIYLA** ÖLÇÜLÜR (2026-09-22)

2026-09-21 raporu §10'da ölçtü ve **ön-kayıt etti**: "ucuz + net kârı artan" filtresi, faaliyeti
daralan şirketleri sistematik olarak içeri alıyor. 7/7 isimde reel faaliyet kârı negatifti
(AKSA, SAHOL, DOHOL, ALARK, ENKAI, ISMEN, SISE); net kâr sıçramaları **finansman gideri
normalleşmesinden** veya **tek seferlik yatırım gelirinden** geliyordu. 09-22'de üç vaka daha
ölçüldü (CWENE: net **+%44,1 REEL**, faaliyet **−%16,7 REEL** · PETKM: net kârda, faaliyet
**zararda** · MPARK: net +%4,5 nominal, faaliyet **−%33,2 REEL**) ve dört isim ham hâliyle aynı
kalıbı gösterdi (THYAO F/K **3,04** ama faaliyet kârı **kârdan zarara**; ULKER F/K 7,17,
faaliyet −%37,9; GESAN faaliyet −%29,8 REEL; GLRMK faaliyet −%16,9 REEL). **n=10 ve işaret
tutarlı.**

**Kural (2026-09-22'den itibaren bağlayıcı).** SEÇİM KRİTERİ'nin büyüme bacağı şudur:

> **Faaliyet kârı (FAALİYET KARI/ZARARI) YoY REEL pozitif VEYA faaliyet zarardan kâra dönmüş.**

- "REEL" = nominal YoY büyüme > son açıklanan TÜFE YoY (§5'in L55 düzeltmesi burada da geçerli).
- Ölçüm `get_financial_statements period=quarterly last_n=12` ile yapılır (L77); BIST kalemleri
  **yıl-içi kümülatiftir**, dolayısıyla `2026Q2` sütunu doğrudan H1-2026'dır ve karşılığı
  `2025Q2` sütunudur. Q1+Q2 **toplanmaz**.
- **Net kâr büyümesi tek başına bu bacağı GEÇİRMEZ.** Net kâr ayrıca raporlanır.
- **Bankalar ve sigorta şirketleri istisnadır** (faaliyet kârı kalemi yapısal olarak
  karşılaştırılabilir değil, §5'teki EV/FAVÖK istisnasıyla aynı gerekçe): onlarda bacak
  **KAP-teyitli EPS beat** ile ölçülmeye devam eder.

**Bu bir SIKILAŞTIRMADIR ve listeyi daraltır.** 09-22'de uygulandığında AKSA ve SAHOL alım
listesinden düşmüş, liste 5'ten 4'e inmiştir. Kural, bir raporun sonucuna bakılarak değil,
bir gün önce ön-kayıt edilerek yazılmıştır (§7.1 madde 4).

**ALAN TANIMI (2026-11-24; L254, 11-20'de n=2 eşiğiyle ön-kayıtlı).** `get_financial_statements`
ayrık-çeyrek beslemesi (last_n≤2, yfinance biçimi) faaliyet kârı için iki alan döndürür:
`Operating Income` ve `Total Operating Income As Reported`. İkisi iki vakada zıt sonuç verdi
(PGSUS 11-20 eşik yakınında, AKSA 11-23 işaret düzeyinde). **Kural:** büyüme bacağı ancak **iki
alan da** YoY REEL pozitif (veya zarardan kâra) ise geçer; alanlar çelişirse bacak **GEÇMEDİ**
sayılır (muhafazakâr okuma; "ölçülemedi" değil, çünkü iki alan da ölçülmüştür). Yalnızca tek
alan döndüyse o alan kullanılır ve rapor bunu yazar. Tanım, ara dönemde uygulanan muhafazakâr
kuralın aynısıdır; hiçbir vakanın sonucuna bakılarak seçilmemiştir ve yalnızca ileriye dönüktür.
**Çürütme:** yalnızca alan çelişkisi yüzünden elenen isimler L217 kohortuna eklenir.

**ÇÜRÜTME TESTİ (KURAL 10 — bu kural da yanlışlanabilir olmalıdır).** Bu bacak yüzünden
**elenen** isimler `triggers.csv`'de kaydedilir ve 60 seans boyunca izlenir. Elenen isimlerin
eşit-ağırlık alfası, aynı dönemde **alınan** isimlerin alfasını **aşarsa**, kural yanlışlanmış
sayılır ve METHODOLOGY'den geri alınır. Kuralın "çalıştığı", elediği isim sayısıyla DEĞİL,
yalnızca bu ölçümle ilan edilebilir — v1'in stop disiplininde yaptığı hatanın tekrarı yasaktır.

### 5.4 DEĞER BACAĞININ "VEYA" KOLU: EV/FAVÖK EŞİĞİ (2026-09-23)

**Tetikleyen ölçüm (2026-09-22 raporu §4, ÖN-KAYIT).** SEÇİM KRİTERİ değer bacağını
*"F/K sektör medyanının altında **VEYA** net borç/FAVÖK < 2 (EV/FAVÖK ikamesi)"* diye yazıyor.
Ama **EV/FAVÖK kolunun eşiği hiçbir yerde tanımlı değildi** (L81, 2026-08-25). Sonuç ölçüldü:
BIMAS **beş ardışık rapor gününde** yalnızca F/K kolundan elendi; EV/FAVÖK kolundan **geçmesi de
reddedilmesi de imkânsızdı** — kol yapısal olarak **asla açılmayan** bir kapıydı. Bu, ROOT-CAUSE §3'ün
"tek yönlü cırcır"ının değer bacağındaki ikizidir: bir "VEYA" kolu ölçülemiyorsa, disjonksiyon
fiilen tek bacaklıdır (7.15 öğrenimindeki "en kolay sağlanan bacak fiilen tek bacaktır" yapısının aynadaki hâli).

**Kural (2026-09-23'ten itibaren bağlayıcı).** Değer bacağı şu **iki koldan biriyle** geçilir:

> **(i) F/K < hedef HARİÇ emsal medyanı** (§5.1), **VEYA**
> **(ii) EV/FAVÖK < hedef HARİÇ emsal medyanı.**

- İki kol **simetriktir**: aynı emsal kümesi, aynı ex-target düzeltmesi, aynı ortanca yöntemi.
- Eşik **sabit bir sayı değildir** (ör. "EV/FAVÖK < 8"); sabit eşik rejim değiştiğinde ya hepsini
  geçirir ya hiçbirini. §5.1'in F/K kolunda verdiği gerekçe burada da geçerlidir.
- **Ölçüm maliyeti ve sınırı:** `get_sector_comparison` emsaller için **yalnızca F/K ve PD/DD**
  döndürür, EV/FAVÖK döndürmez. Ex-target EV/FAVÖK medyanı bu yüzden `get_financial_ratios`
  ile **emsal emsal** çekilir ve araç ≤2 sembollü çağrı ister (L209). Pratik sınır: medyan,
  **piyasa değerine göre en büyük ≥8 emsalden** hesaplanır ve rapor **kaç emsalle** ölçüldüğünü
  yazar. Tam emsal kümesi çekilemediğinde bu bir **yaklaşıklıktır** ve öyle etiketlenir.
- Kol, eşiği ölçülemiyorsa **"geçti" sayılmaz** — ama artık "ölçülemedi" de **"RED" demek değildir**
  (§4.2'nin ⏳/⚠ ayrımı burada da geçerli): rapor hangisi olduğunu yazar.

**BU BİR GEVŞETME DEĞİL, BİR SİMETRİ DÜZELTMESİDİR — ve ilk gün İKİ YÖNE DE işledi.**
2026-09-23'te ilk uygulamada:
- **BIMAS** kolu **KAPATTI**: EV/FAVÖK **9,8** vs XUHIZ ex-target medyan **5,75** (n=8) → kol da
  düştü. Yani kuralı yazmak BIMAS'ı kurtarmadı; 6. kez alım listesi dışında kaldı.
- **TRMET** kolu **AÇTI**: F/K **23,76** > XUSIN ex-target medyan **20,74** (kol i düştü) ama
  EV/FAVÖK **3,2** < ex-target medyan **7,7** (n=9) → kol ii geçti.

Bir kolun ilk gününde hem bir ismi elemesi hem bir ismi içeri alması, kolun **tek yönlü
olmadığının** doğrudan kanıtıdır. v1'in kural yazma kusuru buydu: yazılan her kural yalnızca
**eleyebiliyordu**.

**ÇÜRÜTME TESTİ (KURAL 10).** Yalnızca **kol (ii) sayesinde** listeye giren isimler
`triggers.csv`'de işaretlenir ve 60 seans izlenir. Bu kohortun eşit-ağırlık alfası, aynı dönemde
**yalnızca kol (i) ile** giren isimlerin alfasının **altında kalırsa**, kol (ii) METHODOLOGY'den
geri alınır. Kolun "çalıştığı", kaç ismi içeri aldığıyla DEĞİL, yalnızca bu ölçümle ilan edilebilir.

## 6. Günlük rutinin ledger görevleri (sırayla, rapor yazılmadan ÖNCE)

0. `python3 scripts/ledger_brief.py` çalıştır ve çıktısını oku (§6.3). Backfill listesi ve
   eksik seanslar oradan gelir — modelin hafızasından değil.
1. `get_historical_data` ile eksik kesinleşmiş kapanışları çek → `data/prices.csv`'ye ekle:
   **open + watchlist + KAPANMIŞ (§6.2) tüm tickerlar + XU100**. Çağrılar **≤3 sembol**
   halinde bölünür (MCP batch limiti). MCP kapalıysa ikinci kanal: `scripts/fetch_closes.py` (§6.1).
   **ATOMİK SEANS:** bir seans ya listedeki TÜM semboller için yazılır ya hiç yazılmaz —
   aksi hâlde alfa bacakları farklı tarihlerde durur.
2. `python3 scripts/compute_perf.py` çalıştır → karar girdisi (alfa eşikli tetikler bunu okur).
3. Pozisyon değişikliği varsa (giriş/çıkış/stop güncellemesi) `data/positions.csv`'yi güncelle.
4. Bugünün ağırlıklarını (Δ + tetik gerekçesi) `data/weights.csv`'ye ekle (KURAL 9 anti-whipsaw).
5. `data/triggers.csv` durumlarını güncelle: tetiklenen → fired (+raporda aksiyon),
   geçersizleşen → expired, yeni tetik → yeni satır.
6. `compute_perf.py`'yi **ledger'ın SON hâliyle YENİDEN** çalıştır → çıktıyı raporun
   "Gerçekleşen Performans" bölümüne AYNEN yapıştır (A–E bölümlerinin tamamı). 2. adımın
   çıktısı, 3–5. adımlar defteri değiştirdiyse BAYATTIR.
7. `python3 scripts/validate_ledger.py` → **HATA = 0 olmadan commit edilmez** (§6.4).

### 6.2 ÇIKAN İSİM İZLENMEYE DEVAM EDER (v2 — KÖK SEBEP DÜZELTMESİ)

Bir pozisyon kapandığında ticker `prices.csv` backfill listesinden **ÇIKARILMAZ**.
Kesim tarihinden itibaren **en az 60 işlem günü** boyunca günlük kapanışı çekilmeye
devam eder; ancak bu süre dolduktan sonra listeden düşürülebilir.

**Gerekçe (ölçülmüş):** v1 §6.1 backfill'i "open + watchlist" ile sınırlıydı. Bu tek
satır, 9 kesimin 6'sını kalıcı olarak ölçülemez yaptı (FROTO, TCELL, AEFES, CCOLA,
ANSGR, ENJSA) ve §4.2'deki çürütücü kanıtın **n≥4 eşiğine hiçbir zaman ulaşamamasına**
sebep oldu. Sistem 2026-09-01'de kök sebebi kendisi teşhis etti
(*"Portföy alfa yörüngesi TUPRS'un kesimini birebir izliyor"*), ama kendi kanıt
standardı gereği **"n=3 → HİPOTEZ, üç vaka örüntü değildir"** diye rafa kaldırdı ve
davranış değişmedi. n asla 4 olamazdı, çünkü veriyi defterin kendisi siliyordu.

**İhlal testi:** `compute_perf.py` §D'de **⚠ "ölçülemedi"** veya **⚠ "izleme … kesilmiş"**
satırı varsa bu kural ihlal edilmiştir ve rapor bunu DÜRÜSTLÜK bölümünde açıkça yazar.
⏳ "henüz ölçülemez" satırı ihlal DEĞİLDİR (§4.2). Aynı kural `validate_ledger.py`'de
HATA'dır: izleme penceresindeki tek bir eksik seans commit'i durdurur. Hangi ismin hâlâ
izlendiğini `ledger_brief.py` §1 söyler (çıkıştan bu yana geçen seans sayısıyla).

### 6.3 LEDGER ÖZETİ ve METİN TAVANI (2026-09-21)

**Ölçüm:** `weights.csv` + `triggers.csv` 2026-09-21'de **~390 KB**'a ulaştı. `weights.csv`'nin
`trigger` hücresi Haziran'da ortalama **25** karakterdi, Eylül'de **717**; tek hücre 1.620
karaktere çıktı ve 09-21'de aynı 1.200 karakterlik kesinti metni dört satıra kopyalandı.
Rutin her sabah dört CSV'nin tamamını okuduğu için bu, koşu başına ~130 bin token ve
**sınırsız büyüyen** bir maliyetti — §7'de rapor arşivi için kapatılan O(n²) sorununun
ledger'daki ikizi.

**Kural 1 — özet okunur, CSV değil.** Rutin güne `python3 scripts/ledger_brief.py` ile başlar
(~25 KB, %94 daha az). Özet; backfill listesini, açık pozisyonları (stop tamponuyla), son
ağırlıkları, aktif tetikleri (satır numarasıyla) ve kapanmış pozisyonları verir. Ayrıntı
gerekiyorsa yalnızca ilgili satıra bakılır.

**Kural 2 — ledger hücresi özet taşır, gerekçe rapora yazılır.** 2026-09-21'den itibaren
yazılan satırlarda tavanlar: `weights.trigger` **280**, `triggers.condition` **300**,
`triggers.action` **200**, `triggers.notes` **300**, `positions.exit_reason` **400** karakter.
Uzun gerekçe raporun ilgili bölümüne yazılır; hücreye özeti ve `bkz. rapor YYYY-MM-DD §N`
atfı girer. Tavanı aşan satır `validate_ledger.py`'de HATA'dır.

### 6.4 MEKANİK DOĞRULAMA — `validate_ledger.py` (2026-09-21)

v1'in kök sebebi, kuralların yalnızca **metin** olarak var olmasıydı: defter kendi
kurallarına karşı hiçbir zaman mekanik olarak denetlenmedi, ihlaller aylar sonra elle
yapılan bir incelemede bulundu. Sayıyla ifade edilebilen her kural artık commit'ten ÖNCE
denetlenir; **HATA varsa çıkış kodu 1'dir ve commit edilmez.**

| Denetim | Kaynak kural |
|---|---|
| `prices.csv`: yinelenen satır, hafta sonu/gelecek tarih, **18:15 TRT'den önce yazılmış bugünün kapanışı** | §3.2 (intraday deftere girmez) |
| ATOMİK SEANS: XU100'de olmayan tarihte hisse satırı | §6 adım 1 |
| İzleme penceresinde eksik seans (açık / izleme / kapanmış <60 seans) | §6.2 — v1 kök sebebi |
| `entry_close` / `exit_close` = `prices.csv` kapanışı (±%0,5) | §4 |
| Ağırlık toplamı = 100; Δ = ağırlık − dünkü ağırlık; ağırlığı olan isim AÇIK | KURAL 9 |
| Kapanmış isme ait `active` tetik | v1'de 20 bayat tetik |
| Günde en fazla 3 yeni tetik | KURAL 9(c) |
| Metin tavanları | §6.3 |
| Son rapor, `compute_perf.py` özet satırlarını (A–E) **AYNEN** içerir | §4 "elle hesap yok" + §6 adım 6 |

Günlük ±%10 limit aşımı ve 40'ın üstünde aktif tetik **UYARI**'dır (commit'i durdurmaz).
Aynı script her push'ta GitHub Actions'ta da çalışır; rutinin push'u böylece rutinden
bağımsız denetlenir. Düzeltilemeyen bir HATA (ör. kaynak kapalı) varsa rutin o değişikliği
**geri alır** (seansı hiç yazmaz), HATA'yı bastırmaz.

## 6.1 VERİ KESİNTİSİ PROTOKOLÜ (2026-08-28'de resmileşti)

08-21, 08-26 ve 08-28'de rutin **hiçbir** piyasa verisine ulaşamadı. Bu üç günde davranış
yalnızca **presedanla** taşındı; aşağıdaki kural o presedanı bağlayıcı hâle getirir ve
Bölüm 6'nın "ZORUNLU KURAL"ıyla (prices.csv güncellenmeden rapor olusturulamaz) arasındaki
lafzî çelişkiyi kapatır.

**Kesinti tanımı (iki kanal birden kapalı):**
1. `borsamcp-new` araçları oturuma yüklenmedi (araç kaydı = 0) **veya** sunucu bağlanamadı; **ve**
2. ikinci kanal `python3 scripts/fetch_closes.py` **çıkış kodu 2** döndürdü (egress politikası
   reddetti / kaynak kapalı). Bu tek komut, eskiden her kesintide elle 7 host'a atılan curl
   denemelerinin yerini alır; çıktısı raporda kesintinin kanıtıdır.

**İkinci kanalın kapsamı:** `fetch_closes.py` Yahoo Finance chart API'sini kullanır — bu,
`get_historical_data`'nın (yfinance) **aynı birincil kaynağıdır**, yalnızca taşıma farklıdır;
§3'ü gevşetmez. 2026-09-21'de defterin tamamı bu kanalla çapraz doğrulandı: **660 hücrenin
660'ı uyuştu** (eşik %0,5). Kanal yalnızca **kesinleşmiş kapanışları** verir: MCP kapalı ama
ikinci kanal açıksa `prices.csv` güncellenir, settled-close tetikleri (stop, ardışık kapanış
sayaçları) ölçülür ve `compute_perf.py` taze çalışır; **5 hisse listesi yine üretilmez**
(intraday fiyat, temel veri ve tarama yoktur — KURAL 2). Bu "kısmi kesinti"dir ve raporda
böyle etiketlenir. Bugünün barı 18:15 TRT'den önce alınmaz; seans ATOMİK yazılır.

**Kesinti günü davranışı — sırayla:**
1. **5 hisse listesi ÜRETİLMEZ.** KURAL 2 (fiyatı doğrulanamayan hisse listeye alınmaz)
   portföy ölçeğinde uygulanır: 100 ismin 100'ünün fiyatı doğrulanamıyorsa hiçbir isim giremez.
   Dünkü listeyi "bugünün önerisi" diye yeniden yazmak KURAL 3 ihlalidir.
2. **LEDGER DONDURULUR.** `prices.csv`'ye satır **eklenmez** (intraday yazmak §3.2 yasağıdır;
   web aramasından fiyat yazmak §6.1.1 yasağıdır). `positions.csv` değişmez.
   `weights.csv`'ye o günün satırları **ölçülemedi** tetiğiyle yazılır — KURAL 9 gereği
   tetik ölçülemiyorsa ağırlık oynatılmaz.
3. **`compute_perf.py` YİNE DE ÇALIŞTIRILIR** ve çıktısı rapora aynen girer. Çıktı mevcut
   en taze settled veriye kadar (as-of) geçerlidir; bu bir tekrar değil **devralmadır** ve
   raporda böyle etiketlenir.
4. **BACKFILL BORCU TETİK OLARAK KAYDEDİLİR** (`triggers.csv`, scope=ALTYAPI): kaç seansın
   kapanışı eksik ve hangi tickerlar. Araçlar döndüğü ilk gün bu borç, o rutinin
   **öncelikli** iş kalemidir.
5. **KESİNTİ RAPORU YAZILIR** (`reports/YYYY-MM-DD-bist100.md`, başlıkta rapor tipi
   ⛔ VERİ KESİNTİSİ olarak). Rapor kesintinin kanıtını (blokolanan hostlar + proxy
   damgası/saati), donmuş ledger'ın durumunu ve çözülemeyen tetikleri listeler.

**Bölüm 6 ZORUNLU KURAL'ının kapsamı:** o kural **öneri üreten** raporu bağlar. Kesinti
raporu öneri üretmediği için kuralın kapsamı dışındadır. Yani kesinti günü rapor yazmak
artık kuralın ihlali değil, **§6.1'in uygulanmasıdır.**

### 6.1.1 Web araması fiyat çapası DEĞİLDİR

08-21'de ölçüldü: "20 Ağustos 2026 XU100 kapanışı" araması **14.458,98** döndürdü; bu değer
08-20'nin değil, `prices.csv`'de zaten kayıtlı **08-19 kapanışının** kopyasıydı — haber akışı
bir günlük gecikmeyle yayınlanan seans özetini "bugün" diye sunuyor. Ledger'a yazılsaydı alfa
serisi sessizce bozulacaktı. **Web araması ne settled kapanış ne intraday çapa olarak kullanılır**;
kesinti günlerinde de kullanılmaz.

## 7. Geçmiş analiz derinliği

- **Her gün:** ledger (4 CSV) + **yalnızca dünkü rapor** okunur. Tarihsel Öğrenimler bölümü
  dünkü rapordan devralınır ve günün kanıtıyla güncellenir.
- **Ayın ilk iş günü:** tüm `reports/` arşivi baştan okunur (derin örüntü çıkarımı,
  öğrenimlerin sıfırdan doğrulanması). Diğer günler arşiv taraması yapılmaz (maliyet O(n²) büyüyordu).
  v1 dönemi raporları bu arşivde değildir (§8); o dönemin kanıtı ledger'dadır.
- Örneklem küçükken (≲30 seans) örüntüler "kanıt" değil "HİPOTEZ" olarak işaretlenir.

### 7.1 SİMETRİK KANIT STANDARDI (v2 — kök sebep düzeltmesi)

v1'in n≥4 eşiği **tek yönlü** çalışıyordu: bir kuralı DOĞRULAYAN vakalar otomatik
birikiyor (her ateşleyen tetik bir vaka), ÇÜRÜTEN vakalar ise ölçülemediği için
n=2–3'te tavanlanıyordu. Sonuç: sistem yalnızca **stop EKLEYEN** kurallar öğrenebildi,
stop KALDIRAN hiçbir kural öğrenemedi. 211 tetiğin 63'ü ateşledi ve 09-04'e kadar
ateşleyen **her** ön-kayıt bir kesimdi.

**Bağlayıcı kurallar:**
1. Bir öğrenimin n'i sayılırken **ölçülemeyen vakalar da yazılır**: "n=3 ölçüldü,
   6 vaka ÖLÇÜLEMEDİ". Ölçülemeyen vaka kuralın lehine sayılmaz.
2. Bir kuralın doğrulayıcı n'i, aynı kuralın **çürütücü kanıt kanalı açık değilken**
   ilerletilemez. Kanal kapalıysa öğrenim "ÖLÇÜLEMİYOR" etiketiyle dondurulur.
3. Karşıt kanıt eşiği, destekleyen kanıt eşiğinden **yüksek olamaz**. Aynı n aynı ağırlık.
4. Bir öğrenim HİPOTEZ'den KANIT'a yalnızca §4.2 ölçümüyle **birlikte** terfi eder.
5. **n yalnızca BAĞIMSIZ olay sayar (2026-12-01, aylık derin inceleme).** Bir vaka = yeni bir
   (isim, olay) çifti veya yeni bir kesinti/ölçüm epizodu. Aynı ismin aynı boşluğunun ertesi gün
   yeniden ölçülmesi, rutinin olağan bir günü (ör. "backfill ilk denemede kapandı") ve tek bir
   gidiş-dönüş hareketinin iki bacağı **ayrı vaka sayılmaz**. Ölçüm: 2026-11 raporlarında sekiz
   öğrenimin n'i bu yolla şişmişti (7.4 n=40 → 27, 7.12 52 → 42, 7.28 37 → 33 isim; 7.9, 7.13,
   7.17, 7.21, 7.25'te tekrar sayımı). 11-02 derin incelemesi kuralı elle uygulamaya almıştı ama
   METHODOLOGY'ye yazılmadığı için iki hafta içinde aşındı. Mekanik denetimi yoktur (7.20).

### 7.2 ZAMAN UFKU İLE TETİK UFKU UYUMU (v2)

v1'de her tezin ufku "orta (6–24 ay)" yazılırken gerçekleşen **medyan tutma süresi
20 seans**tı; tetiklerin tamamı 1–2 seanslık sinyallere (MACD işareti, RSI eşiği,
ema20, "iki ardışık kapanış") bağlıydı. 62 rapor gününde **377 puan** ağırlık oynatıldı
(portföyün 3,8 katı). 6–24 aylık bir tez 1–2 seanslık tetikle yönetilirse gürültüyle
sonlandırılır.

**Kural:** bir pozisyonun kesim/trim tetiği, tezin ufkuyla **aynı mertebeden** olmalıdır.
Orta-vadeli (6–24 ay) tezde tek-seans kapanışı bir kesim tetiği OLAMAZ; kesim en az
**üç ardışık kesinleşmiş kapanış** veya **tezin bir bacağının taze veriyle çökmesi**
gerektirir. Hard stop (sermaye koruma) bunun istisnasıdır ve yalnızca girişten
%−15 veya daha derin bir seviyede tanımlanabilir.

### 7.3 NAKİT TAVANI VE DAĞITIM MEKANİZMASI (2026-09-22)

**Tetikleyen ölçüm (L208, 3/3):** ilan edilen nakit 2026-09-17 (%45), 09-21 (%42) ve 09-22
(%42) ile **üç ardışık rapor günü** %40 tavanının üzerinde kaldı. ROOT-CAUSE §3 bu durumun
maliyetini ölçmüştü: v1'de nakit "bir piyasa görüşü değil, iki mekanik kesimin kalıntısı"ydı
ve **yanlış zamanda** yüksekti (Haz–Tem %0–2 piyasa düşerken, Eylül %35–45 hasardan sonra).
Satış kapıları koşulsuz ateşlerken alış kapılarının açılmaması, §7.1'in "tek yönlü cırcır"ıdır.

**Kural.** İlan edilen nakit payı üç ardışık rapor gününde %40'ı aşarsa, aşan kısım
(`nakit − %40`) şu **iki bantlı** mekanizmayla ele alınır:

| Bant | Davranış |
|---|---|
| **%40 < nakit ≤ %45** | Fazlalık, o günün hunisinde **dört bacağın DÖRDÜNÜ de** (değer · §5.3 reel faaliyet büyümesi · **tarihi doğrulanmış** KAP katalizörü · settled kapanış ema20 üzeri) geçen en yüksek skorlu isme starter olarak verilir. Geçen isim YOKSA işlem yapılmaz; rapor **hangi ismin hangi bacakta düştüğünü** yazar ve sayaç işlemeye devam eder. |
| **nakit > %45** | Dağıtım **ZORUNLUDUR**. Dört bacağı geçen isim yoksa, fazlalık **üç bacağı** geçen en yüksek skorlu isme starter olarak verilir; o da yoksa, ölçülen alfası en yüksek **ve tez bacakları sağlam** açık pozisyona eklenir. Yoğunlaşma tavanları (riskli-varlık payı, sektör tavanı) her hâlükârda bağlayıcıdır. |

- Dağıtım tek seansta en fazla **5 puandır**; kalan fazlalık ertesi rapor gününe devreder.
- **"Nakit tezi yazmak" artık dağıtımın alternatifi DEĞİLDİR.** L127'nin "ya nakit tezi yaz ya
  giriş yap" seçeneği, tezi yazıp hiçbir şey yapmamayı meşrulaştırıyordu; kaldırılmıştır.
  Nakit tezi **yazılmaya devam eder**, ama dağıtım kararının yerine geçmez.
- Bilanço öncesi ekleme yasağı (rapor 2026-09-21 §13 ön-kaydı: 28–29 Ekim'e kadar GARAN, TOASO
  ve TUPRS'ta ağırlık artışı yok) bu mekanizmanın **üzerindedir** — yani %45 üstü zorunlu
  dağıtım o üç isme YAPILAMAZ, yeni bir isim bulunmak zorundadır.

**TEK-İSİM TAVANI (2026-11-09; L249'un ön-kaydının uygulanması).** 11-06'da Bant 2 dağıtımı üç
ardışık kez aynı isme (TCKRC %10 → %15 → %20) gitti ve ismin riskli-varlık payı %37,4'e çıktı.
L249 o gün, dağıtım bir kez daha aynı isme yönelirse tavanın ÖNCE buraya yazılacağını ön-kayıt
etti; 11-09'da yöneldi. Seviye ROOT-CAUSE §6'dan gelir: v1'de GARAN'ın %22–25'lik sürekli
ağırlığı "yoğunlaşma sorgulanmadı" diye kayda geçmişti — yani program o bandı zaten
sorgulanmamış yoğunlaşma olarak ölçmüştü.

- Bir isme yapılan **ağırlık ARTIŞI**, artış sonrası mutlak ağırlık **%20'yi** VEYA ismin
  riskli-varlık (nakit hariç) içindeki payı **%40'ı** aşacaksa YAPILAMAZ. Bütün artış kaynakları
  için geçerlidir (Bant 1/2 dağıtımı, ön-kayıtlı ekleme tetikleri).
- Tavan **ileriye dönüktür**: tavanın üstündeki mevcut ağırlık zorla düşürülmez. Tavan bir tez
  tetiği değildir (KURAL 9a); yalnızca artışı kapatır.
- Tavan yüzünden Bant 2'nin alıcısı kalmazsa fazlalık **devreder**; rapor bunu "tavan nedeniyle
  alıcı yok" diye yazar (yoğunlaşma tavanları zaten "her hâlükârda bağlayıcıdır").
- **ÇÜRÜTME TESTİ (KURAL 10):** tavan yüzünden yapılamayan her dağıtım, o günün kesinleşmiş
  kapanışıyla karşı-olgusal ekleme olarak `triggers.csv`'ye işlenir. 60 ölçülen seans sonunda
  karşı-olgusal eklemelerin toplam alfası (nakde göre, §4.2 formülü) **pozitifse** tavan
  gevşetilmek üzere yeniden yazılır.

### 7.4 FİYAT EŞİKLİ TAM KESİM KALDIRILDI — ön-kayıtlı sınırın uygulanması (2026-10-07)

**Ön-kayıt (rapor 2026-09-23):** *"§D'nin doğru kesim sayacı 10 ölçülen seans daha 0/10'da
kalırsa, fiyat-eşikli kesim kuralı METHODOLOGY'de yeniden yazılacaktır."* Sayaç takvim günüyle
değil **ölçülen seansla** ilerletildi (kesinti günleri sayılmadı). 2026-10-06 kesinleşmiş
kapanışıyla **10/10 ölçülen seans** doldu: doğru kesim **0/10**, net **−126,21pp**
(09-22: −91,61pp). 10 kesimin 10'u fiyat eşiğiyle ateşlendi, hiçbiri tez bacağının taze veriyle
çökmesiyle ateşlenmedi. Sınır, v1'in "n=3 → rafa kaldır" hatası tekrarlanmasın diye ön-kayıtlıydı;
bu bölüm onu uygular.

**Kural (2026-10-07'den itibaren bağlayıcı).** Açık bir pozisyonda **TAM KESİM** yalnızca şu
iki yoldan biriyle yapılır:
1. **Hard stop (sermaye koruma):** girişten **%−15 veya daha derin** bir seviyede, tek
   kesinleşmiş kapanışla (§7.2 istisnası, değişmedi).
2. **Tez çöküşü:** tezin büyüme/kazanç bacağı **taze KAP verisiyle** çöker — §5.3 faaliyet kârı
   YoY REEL negatife döner (banka/sigortada: KAP-teyitli EPS miss). Değer bacağının emsal
   de-rating'iyle düşmesi tek başına tez çöküşü DEĞİLDİR (7.19).

**Hard stop dışındaki her fiyat eşiği** (üç ardışık kapanış dahil) en fazla **ağırlığı yarıya
indirir (TRIM)**; aynı pozisyonda ikinci bir fiyat trimi, ilkinden sonra en az 20 ölçülen seans
geçmeden yapılamaz. Mevcut "üç ardışık settled < X → TAM KESİM" tetikleri bu tarihte
"→ yarıya TRIM" olarak yeniden yazılır; seviyeler ve hard stoplar DEĞİŞMEZ.

**ÇÜRÜTME TESTİ (KURAL 10).** Bu kural da yanlışlanabilir olmalıdır. Eski kuralın TAM KESİM
yapacağı ama yeni kuralın yalnızca trimlediği her vaka bir **karşı-olgusal kesim** olarak
`triggers.csv`'ye işlenir ve §4.2 formülüyle (tutulan yarının alfası) ölçülür. **Üç ölçülmüş
karşı-olgusal vakanın** net faydası eski kural lehine pozitifse §7.4 geri alınır. Geri alma eşiği
(n=3), kabul eşiğinden (10 ölçülen seans, 10 kesim) **düşüktür** — §7.1 md.3 karşıt kanıt
eşiğinin destekleyenden yüksek olmasını yasaklar, düşük olmasını yasaklamaz.

**ÖLÇÜM UFKU (2026-11-06; L246, 11-02'de ön-kayıtlı).** Bir karşı-olgusal vaka şu iki andan
**hangisi önce gelirse** o anda **ölçülmüş** sayılır: (a) aynı pozisyonun **ilk tam kesimi**
(hard stop veya tez çöküşü — tutulan yarı o kapanışta donar), (b) çıpa seansından (eski kuralın
keseceği settled kapanış) itibaren **60 ölçülen seans** (§6.2 izleme penceresiyle aynı ufuk).
Ölçüm §4.2 formülüyle yapılır: eski kuralın realize alfası (çıpada donar) − tutulan yarının
alfası (ölçüm anında donar); pozitif = eski kural lehine. Ufuk dolmadan yazılan ara okuma
⏳ olarak etiketlenir ve geri alma kararına **girmez**. Ufuk, vakalar ölçülmeden ÖNCE ve hiçbir
ara okumaya bakılmadan sabitlenmiştir (§7.1 md.4). **Trim kilidi** (ikinci fiyat trimi için 20
ölçülen seans) pozisyondaki **ilk fiyat trimi** seansından başlar; bunun mekanik denetimi
`validate_ledger.py`'ye henüz eklenmemiştir (L246 açık kalır).

### 7.4.1 HARD STOP ALT KURALININ ÇÜRÜTME TESTİ (2026-12-09; 12-08 raporu §8 7.1'de kayda geçen boşluk)

**Boşluk:** §7.4 yol 1 (girişten %−15, tek kapanış) bugüne kadar **geri alma eşiği olmadan**
yazılmıştı; §7.4'ün kendisi ise n=3 eşiğiyle yazılmıştı. §7.1 md.3 karşıt kanıt eşiğinin
destekleyenden yüksek olmasını yasaklar; eşiksiz bir kural ise fiilen **sonsuz** karşıt kanıt
eşiği taşır. Bu bölüm o asimetriyi kapatır.

**Ölçüm (ön-kayıt, ileriye dönük):** hard stopla kapanan her pozisyonun §D "kesimin faydası"
satırı, o ismin **60 seanslık izleme penceresi dolduğunda donan** değeriyle ölçülmüş sayılır
(§4.2/§6.2 ile aynı ufuk). Pencere dolmadan yazılan her okuma ⏳ ara okumadır ve karara
**girmez**. Bu tarihte üç vaka vardır (TOASO 10-19, TUPRS 11-20, YKBNK 12-07); hiçbirinin
penceresi dolmamıştır, yani kural hiçbir **ölçülmüş** vakaya bakılarak yazılmamıştır.

**Karar kuralı:** ilk **üç ölçülmüş** hard stop vakasının donmuş faydalarının toplamı
**negatifse**, §7.4 yol 1 "TAM KESİM" yerine "**yarıya TRIM** (sermaye koruma); kalan yarı için
ikinci hard stop girişten %−25" olarak yeniden yazılır. Toplam **pozitifse** kural aynen kalır
ve 7.1 öğreniminin hard stop alt satırı KANIT'a terfi eder (§7.1 md.4). Eşik (n=3) §7.4'ün geri
alma eşiğiyle aynıdır (md.3).

## 8. Tarihçe notları

- v1 dönemi raporları (2026-06-16 → 09-17, 66 adet) bu repoda tutulmaz; arşiv:
  `github.com/mehmedalipazar/finance-agent` (`reports/`). O dönemin ölçülebilir kaydı bu
  ledger'dadır (`data/*.csv`, 2026-06-16'dan itibaren). Aşağıdaki iki not o arşive aittir.
- 2026-06-20 ve 2026-06-21 raporları eski günlük-cron döneminden kalmadır (Cmt/Paz, seans yok);
  `prices.csv`'de bu tarihler yoktur. 25 Haz'dan beri cron yalnızca hafta içi çalışır.
- 2026-06-16 → 07-01 raporlarındaki performans tabloları intraday çapalıydı; 2026-07-02
  itibarıyla resmi seri bu ledger'dır (Bölüm 4'teki tarihsel not geçerli).
