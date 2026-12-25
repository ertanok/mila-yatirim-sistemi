# JUSTIN — BACKTEST MUHENDISI KALICI ON-KONTROL STANDARDI

Statu: KALICI/STANDART (proje-genelinde gecerli) — hipotez/yaklasima ozel degil.
Olusturulma: Orkestrator, Faz 0 (Ertan'in (a) + 3-sertlestirme onayi, 14 Temmuz 2026),
kaynak: orkestrator_degerlendirme_madde7_gold_scalping_20260714.md, Bolum 5 (Faz 0, madde 2).

Amac: Her yeni Backtest Muhendisi gorev tanimi bu dosyaya REFERANS VERMELI (GECMIS CALISMA/
CERCEVE DOSYASI bolumunde). Asagidaki maddeler, hangi hipotez/yaklasim olursa olsun, her
backtest turunde on-kontrol asamasinda kontrol edilir. Madde eklenirse/degisirse bu dosya
guncellenir — her seferinde gorev dosyasina yeniden yazilmaz.

---

## 1) DST / Saat-Eslesme Dogrulamasi (H1/H2/H3'te 4 kez bagimsiz teyit edildi)

- VPS'in gercek saat dilimi davranisi (GMT+3, DST gecisleri dahil) her yeni backtest turunde
  BAGIMSIZ olarak dogrulanmali — onceki turden devralinmaz.
- Herhangi bir zaman/oturum-bazli filtre (seans saatleri, gun-ici konum, oturum acilis/kapanis
  mesafesi vb.) kullanan HER yaklasimda zorunlu; yaklasim kural-tabanli veya ML olsun fark etmez.
- Kaynak: Stratejist v5 raporu, Bolum 4 Madde 3 ("...ayni DST dogrulamasi... o yaklasim icin de
  Backtest Muhendisi'nin ON-KONTROL listesinde YER ALMALIDIR").

## 2) Maliyet-Orani Kontrolu (S1) — GUNCELLENDI (21 Temmuz 2026, Ertan karari — Tur 4)

**GUNCEL KURAL (21 Temmuz 2026'dan itibaren gecerli):** S1, artik bir ON-KOSUL/otomatik-eleme
filtresi DEGILDIR. Sabit "hedef/maliyet >= ~15-20 kati" esigi ana teste gecis icin bir kapi
olarak KALDIRILMISTIR. Gercek/nihai kriter **HEDEF_PF (>=1,5)**'tir — S1 orani, bu hedefe
ulasilip ulasilmadigini yorumlamaya yardimci eden bir BAGLAM/SEFFAFLIK metrigi olarak
degerlendirilir, PF hedefine ulasmanin bir ON-SARTI degil bir SONUCU/yan-olcumu olarak okunur:

- Backtest Muhendisi, S1 oranini (hedef/beklenen islem-basi brut kazanc ÷ tahmini toplam islem
  maliyeti) on-kontrol asamasinda hesaplamaya VE raporlamaya devam eder (seffaflik icin) — ama
  bu oran dusuk cikmasi TEK BASINA ana teste/walk-forward'a gecisi ENGELLEMEZ. Tasarim, DST ve
  SL/TP-ozel-belirleme (Madde 1, Madde 3) kontrollerini gectigi surece ana teste gecer.
- Nihai kabul/red karari, Risk Analisti tarafindan Test/OOS asamasinda **HEDEF_PF (>=1,5)**'e
  (ve sistem promptunun tolerans bandina) ulasilip ulasilmadigina gore verilir. Yuksek kazanma
  orani + dusuk R:R (orn. 8/5) gibi kombinasyonlar da HEDEF_PF'yi saglayabilir; S1'in tek-
  boyutlu R:R-esikli olcumu bu tur kombinasyonlari yanlislikla eleyebiliyordu.
- Dusuk S1 orani, PF hedefi zaten KARSILANMIYORSA ek bir kirilganlik/gerekce isareti olarak
  Risk Analisti'nin degerlendirmesine (kirmizi-bayrak-birikimi ilkesi) girebilir; ama PF hedefi
  KARSILANIYORSA, S1'in dusuk cikmasi tek basina RED gerekcesi SAYILMAZ.
- Referans kalibrasyon (degismedi, artik esik degil BAGLAM icin): H2/M5 kesitinde gozlenen
  ~%3,7 slipaj/ATR orani (bkz. backtest_muhendisi_raporu_justin_gold_scalping_hipotez2_
  20260711.md, satir ~131) "fiziksel olarak tutarli" kabul edilen bir maliyet-yuku ornegidir.

**GUNCELLEME GEREKCESI:** Tur 3'te (H7, H9 — bkz. `risk_analisti_raporu_justin_gold_scalping_
A_ailesi_tur3_20260721.md`, Bolum D) sabit >=15-20x esigi, musteri brifinginin kucuk-hareket
(5-20 USD) scalping hedefiyle bu enstruman/timeframe'in (Gold M5, spread+slipaj~48pts) sabit
maliyet tabaninda ARITMETIK olarak celistigi somut backtest verisiyle gosterildi — H7/H9'un
RED'inin kok nedeni mekanizma zayifligi degil, bu tek-boyutlu on-kosuldu. Ertan, 21 Temmuz
2026'da (Tur 3 Risk Analisti raporundaki acik soruya cevaben) bu esigin kaldirilip PF-sonuc-
tabanli degerlendirmeye gecilmesine karar vermistir. Tam karar kaydi: `justin_A_ailesi_tur4_
ertan_karari_S1_duzeltme_ve_yeni_hipotez_tipi_20260721.md`.

**ESKI KURAL (14 Temmuz 2026 - 20 Temmuz 2026 arasi gecerliydi, artik YURURLUKTE DEGIL, sadece
tarihsel kayit icin birakildi):** Her yeni yaklasimin hedef/beklenen islem-basi brut kazanci,
tahmini toplam islem maliyetinin (spread + slipaj) en az ~15-20 kati olacak sekilde tasarlanmis
olmali; bu orani karsilamayan tasarimlar ana teste/walk-forward'a gecirilmeden otomatik elenirdi.
Bu kural, Tur 2'nin H4/H5'i tarafindan gecildi ama Tur 3'un H7/H9'u tarafindan (yukaridaki
gerekceyle) gecilemedi — bu ikinci durum kuralin kendisinin gozden gecirilmesini tetikledi.

## 3) SL/TP — Her Yaklasima Ozel, Otomatik Tasima Yok

- SL/TP semasi (mesafe, RR orani) her yeni yaklasim icin Stratejist tarafindan O YAKLASIMA OZEL
  belirlenir. Backtest Muhendisi onceki hipotezden/yaklasimdan SL/TP degerini OTOMATIK TASIMAZ.
- Bu, Stratejist'in kendi v5 raporundaki (Bolum 4, Madde 1) taahhududur: "Ileriye donuk: eger
  secenek (a) tercih edilirse ve yeni yaklasim da bir SL/TP semasi gerektiriyorsa, bu kez
  Stratejist yeni yaklasima ozel bir deger/aralik belirtecegim — otomatik tasima yerine."
- Backtest Muhendisi, gorev tanimindaki SL/TP degeri BOSSA veya "onceki turden tasi" gibi bir
  talimat iceriyorsa bunu bir eksiklik olarak isaretlemeli, Orkestrator'a/Stratejist'e geri
  bildirmeli — kendi basina varsayilan bir deger uydurmamali.

---

## Kullanim Notu

Yeni bir Backtest Muhendisi gorev dosyasi yazilirken "GECMIS CALISMA/CERCEVE DOSYASI" bolumune
su satir eklenir:
`C:\MilaYatirim\mila-yatirim-sistemi\Justin\justin_backtest_onkontrol_standardi.md (kalici
on-kontrol standardi — DST, maliyet-orani/S1 [21 Temmuz 2026'dan itibaren PF-sonuc-tabanli,
on-kosul degil], SL/TP-ozel-belirleme; DST ve SL/TP maddeleri ZORUNLU, S1 artik BAGLAM/
seffaflik maddesi)`

**DUZELTME NOTU (21 Temmuz 2026):** Bu satirdaki yol daha once eski/silinmis `C:\MilaYatirim\
Justin\...` (egik cizgisiz, `mila-yatirim-sistemi` klasoru olmadan) konumuna isaret ediyordu —
CLAUDE.md'nin isaretledigi 19/20 Temmuz path-bug'iyla AYNI kalip. Tur 4 gorev dosyasi hazirlanirken
fark edilip duzeltildi; bu dosyanin kendisi hicbir gorev tanimina fiilen eklenmemis olabilecegi
icin fiili bir veri kaybina yol actigi TEYIT EDILMEDI, ama risk tasidigi icin duzeltildi.
