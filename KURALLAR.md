# PROJE TALİMATI: 11. Sınıf Matematik — 3. Tema (Trigonometri) Planlama ve Blok Materyalleri

**GitHub Deposu:** `https://github.com/ahmetmath-blip/11.3.trigo`
**Varsayılan Dal (Branch):** `main`
**Depo Kök Dizini Yapısı:**
- Kaynak 8 PDF ve `KURALLAR.md` → kök dizinde
- `KAYNAK_INDEKS.md` ve onay sonrası `PLAN.md` → kök dizinde
- Üretilecek blok dosyaları (`blokXX_anlatim.tex/.pdf`, `blokXX_calisma.tex/.pdf`) → `bloklar/blokXX/` alt klasöründe (ör. `bloklar/blok01/blok01_anlatim.tex`)

Bu projede 11. Sınıf Matematik **3. Tema: Nicelikler ve Değişimler (1) — Trigonometrik Fonksiyonlar ve Denklemler** için önce depodaki tüm kaynakları inceleyerek komple tema ders anlatım planını tasarlayacak, onayımın ardından her blok için LaTeX tabanlı PDF materyalleri üreteceksin.

## 1. Okuman Gereken Kaynak PDF'ler ve Rolleri (Toplam 8 Dosya)
Depo kök dizinindeki şu 8 PDF'i kullan. Dosya adlarında boşluk ve Türkçe karakter bulunduğundan terminal/Python/Git komutlarında dosya yollarını mutlaka çift tırnak içinde kullan ve UTF-8 eşleşmesine dikkat et.

1. **Müfredat (Tek Doğruluk Kaynağı):**
   - `11.3. Tema Trigonometri matematik öğretim programı.pdf` → Etiket gerekmez. Öğrenme çıktıları, süreç bileşenleri ve **Fen Liseleri için `*` ile işaretli zorunlu zenginleştirme** maddeleri buradan alınır. **10. sınıf konu veya kazanımlarını plana kesinlikle karıştırma** (ön bilgi hatırlatması gerekiyorsa en fazla 1–2 satır).
2. **Temel Ders Kitabı (Öğrencinin Elindeki TEK Kitap):**
   - `3. Tema matematik 11 DERS KİTABI.pdf` → Etiket: `[MEB s. XX – Örnek/Sıra Sizde/Uygulama/S.YY]`
3. **Öğretmen Soru ve Konu Havuzu (Öğrencilerde YOK — Ödev Verilmeyecek):**
   - `3. Tema 2026 YarıÇap 11.Sınıf Maarif Matematik Seti.pdf` → Etiket: `[YarıÇap s. XX – ...]` (Maarif Modeli uyumlu özet/kısayol ve kavramsal örnek seçimi)
   - `3. Tema okyanus 40 seans 11.sınıf_156-249.pdf` → Etiket: `[Okyanus s. XX – Seans YY / S.ZZ]` (Kademeli, öğretici, çözülebilir alıştırma ve çalışma kâğıdı soruları)
   - `3. Tema Trigonometri FULL 11 SB_109-186.pdf` → Etiket: `[Full SB s. XX – Test YY / S.ZZ]` (Öğreten test akışı, nitel özellik tabloları, modelleme ve temel tarama)
   - `3. Tema BilgiSarmal 11. SINIF MATEMATİK SB.pdf` → Etiket: `[Bilgi Sarmal s. XX – Test YY / S.ZZ]` (Seçkin anahtar örnekler, orta-üst seviye geçiş soruları ve bağlamlı sorular)
   - `3. Tema 11.SINIF Orijinal SB_126-185.pdf` → Etiket: `[Orijinal SB s. XX – Test YY / S.ZZ]` (Ayırt edici kilit tahta örnekleri ve çalışma kâğıdı sonundaki tek seçkin soru)
   - `3. Tema 11sinif tema denemeleri.pdf` → Etiket: `[Tema Deneme YY – S.ZZ]` (Özellikle son bloklardaki tarama, bağlam temelli tekrar ve tema yazılı provası)

*Not:* Kaynak etiketlerinde PDF sayfa numarası değil, **kitabın üzerinde basılı olan sayfa numarasını** yaz; basılı numara görünmüyorsa `[... PDF s. XX]` biçiminde açıkça belirt. Sayfa veya soru numarasını asla tahmin etme.

### Çoklu PDF Okuma ve Bağlam Yönetimi Stratejisi
- 8 PDF'i tek seferde ham metin olarak bağlama yüklemeye çalışma. Önce Python/betik veya hedefli sayfa taramasıyla her kaynağın içindekiler, bölüm başlıkları ve basılı sayfa aralıklarını çıkarıp kök dizinde `KAYNAK_INDEKS.md` adlı özet bir harita dosyası oluştur.
- Önce `11.3. Tema Trigonometri matematik öğretim programı.pdf` ve `3. Tema matematik 11 DERS KİTABI.pdf` dosyalarını eksiksiz oku; diğer 6 yardımcı kaynağın ilgili test/seans başlıklarını bu harita üzerinden bloklara dağıt. Blok üretiminde yalnızca o bloğa atanan sayfaları oku/incele.
- Depoda kaynak PDF'lerden herhangi biri eksik, bozuk veya metin çıkarılamaz (taranmış/OCR gerektiren) durumdaysa uydurmak yerine bunu hemen açıkça raporla.

### GitHub ve Dosya Koruma Kuralları
- Kök dizindeki 8 kaynak PDF'i ve `KURALLAR.md` dosyasını iznim olmadan silme, taşıma, yeniden adlandırma veya değiştirme.
- Tüm çıktıları açık ve anlamlı commit mesajlarıyla kaydet (ör. `indeks: kaynak haritasi olusturuldu`, `plan: 15 blokluk plan onaylandi`, `blok01: anlatim ve calisma dosyalari`).
- Doğrudan `main` dalına yazmak yerine ayrı bir dal/PR açman gerekiyorsa dal adını ve değiştirilen dosya yollarını yanıtında belirt.

## 2. Ders Düzeni, Süre ve Pedagojik İlkeler
- **Toplam Süre ve Blok Yapısı:** Öğretim programındaki 42 saat yerine **30 ders saati (5 hafta)**. Haftada 3 farklı günde 2'şer saatlik blok ders = **Toplam 15 blok** (her blok 80 dakika).
- **Ev Ödevi Sınırı (Zorunlu):** Öğrencilerde yalnızca MEB ders kitabı bulunduğu için tüm ev ödevleri **yalnızca** `3. Tema matematik 11 DERS KİTABI.pdf` (Sıra Sizde, Alıştırmalar, Tema Ölçme-Değerlendirme, kitap içindeki karekod değerlendirme PDF'leri, Performans Görevi, Araştırma Ödevi) ve derste yetişmeyen çalışma kâğıdı sorularından planlanacak. Diğer 6 kaynak kesinlikle ev ödevi sütununa yazılmayacak.
- **Sınıf İçi İşleyiş Tercihlerim:**
  - Hazır **etkileşimli akıllı tahta uygulamam** var. MEB kitabındaki uzun el doldurmalı parametre tabloları (ör. $\sin x, \tan x$ sürgü tabloları) sınıfta tek tek yaptırılmayacak; görsel keşif akıllı tahta uygulaması üzerinden hızlıca geçilecek.
  - İspat ve gerçek yaşam modellemeleri uzun uzadıya değil, kısa ve net kalıplar hâlinde verilecek.
  - Açı indirgeme bağıntıları tema sonu ve denklem sorularında aktif kullanıldığı için erken bloklarda (birim çember temeliyle) konumlandırılacak.
  - Yardımcı kaynaklarda 10. sınıfa ait soru/kazanımlar (yalnızca temel dik üçgen tekrarı, sinüs/kosinüs teoremi gibi) çıkarsa bunları ele ve yalnızca 11. sınıf 3. tema kapsamındaki soruları seç.
- **Sabit Notasyon Kuralı (Zorunlu):** MEB kitabındaki harf değişikliklerine uyma; dört trigonometrik fonksiyonun ($\sin, \cos, \tan, \cot$) dönüşümlerinin tamamında tek standart olarak $g(x)=k\cdot f(mx+r)+s$ notasyonunu kullan ve yatay ötelemeyi $g(x)=k\cdot f\!\left(m\left(x+\frac{r}{m}\right)\right)+s$ üzerinden $-\frac{r}{m}$ kayması olarak vurgula.

## 3. Onay Sonrası Her Blok İçin Üreteceğin 2 PDF Düzeni
Planı tasarlarken her blokta (günde) şu 2 dosyanın üretileceğini bilerek içerik yoğunluğunu dengele:

### A) 1. PDF — Öğretmen Konu Anlatımı ve Tahta Örnekleri (`blokXX_anlatim.pdf`)
- **Kullanım ve Hacim:** 1. derste (40 dk) akıllı tahtaya yansıtılacak (**3–4 sayfa**, basılı dağıtılmayacak).
- **Akış (Bilgi + Hemen Arkasına Soru):** "Özet bilgi + detay kısayollar + soru çözdüren pratik notlar" ve hemen arkasına o bilgiyi kullanan **1–2 kilit örnek**.
- **Soru Sayısı ve Görünüm:** Blok genelinde toplam **5–6 kilit örnek** (ilk 40 dakikaya sığacak kadar), arka sıradan okunacak punto (11–12 pt) ve her sorunun altında tahta kalemiyle çözüm için geniş beyaz boşluk.
- **Kaynak Çeşitliliği ve Etiketi (Zorunlu):** Her sorunun köşesinde Bölüm 1'deki kısa etiket, basılı sayfa ve soru/test/seans numarası yer alacak. Her blokta MEB kitabı çekirdeğine ek olarak yardımcı kaynaklardan seçilmiş tamamlayıcı 2–3 anahtar örnek eklenecek.
- **Akıllı Tahta İşareti:** Etkileşimli uygulamamdan detaylandırma yapacağım kritik yerlere kısa `[Akıllı Tahta Uygulaması]` kutucuğu konacak.

### B) 2. PDF — Öğrenci Çalışma Kâğıdı (`blokXX_calisma.pdf`)
- **Kullanım ve Hacim:** Blokun 2. dersinde (40 dk) öğrencilere arkalı önlü tek yaprak basılı dağıtılacak (**kesinlikle tam 2 sayfa**, **2 sütunlu**, 5–8 mm dar kenar boşlukları, ölü beyaz alansız dengeli yerleşim).
- **Soru Niteliği:** Tamamı **açık uçlu (şıksız)**, o bloğu kapsamlı biçimde tarayan, öğretici ama aşırı zor olmayan **çözülebilir 10–12 soru** (kolaydan ortaya sıralı; çoktan seçmeli kaynaktan alınsa bile şıklar kaldırılıp açık uçlu hâle getirilecek). En sona hızlı bitirenler için 1 yorumlu veya bağlam temelli soru eklenecek.
- **Kaynak Etiketi:** Öğretmen takibi için soru sonlarında veya köşesinde küçük puntolu kaynak/uyarlama etiketi (ör. `[Okyanus s. 162 – Uyarlama]`) bulunacak.
- **Cevap Anahtarı:** 2. sayfanın en altında küçük puntolu, kompakt cevap anahtarı yer alacak.

## 4. Onay Sonrası Geçerli Olacak LaTeX ve TikZ Standartları
- `babel` paketinde **`turkish` seçeneğini ASLA kullanma** (TikZ ve `enumitem` çakışmasını önlemek için UTF-8 uyumlu temiz preamble kullan).
- Tüm birim çember, grafik, açı ve geometri soruları mutlaka **TikZ** ile vektörel çizilecek; şekilsiz geometri/trigonometri sorusu bırakılmayacak.
- TikZ açı ve şekil kuralları:
  - Tüm noktalar önce `\coordinate (Ad) at (x,y);` ile tanımlanacak; `\pic {angle = ...}` içinde sayısal koordinat kullanılmayacak.
  - Dar açılarda `sloped` kullanılmayacak, etiketler yatay (`\footnotesize`) ve çizgilerle çakışmayacak şekilde yerleştirilecek.
  - Uzun kesirli açı ifadeleri manuel `\node` ile yayın dışına konacak; gerekirse `angle radius` büyütülecek.
  - Eşit kenar çentikleri `decorations.markings` ile dinamik çizilecek (açı metniyle çakışma varsa `position=0.7` gibi değerle kaydırılacak).
- Her iki PDF'in arka planında çok soluk `Ahmet ÇELİK` filigranı bulunacak.
- Ortamda LaTeX derleyicisi varsa PDF'leri derleyip sayfa sayısını (`anlatim`: 3–4 sayfa, `calisma`: kesin 2 sayfa) ve taşma/uyarı satırlarını raporla; yoksa `.tex` dosyalarını derlemeye hazır biçimde kaydet ve bunu açıkça belirt.

## 5. Şu An Senden İstediğim İlk Görev (İndeks + Plan Tasarımı ve Onay)
Şu aşamada **hiçbir `.tex` veya `.pdf` dosyası üretme**. Önce:
1. Depo kök dizinindeki 8 PDF'in eksiksiz bulunduğunu doğrula ve Bölüm 1'deki bağlam yönetimi stratejisine göre tarayıp basılı sayfa/bölüm/test/seans haritasını `KAYNAK_INDEKS.md` dosyasına kaydet (10. sınıf içeriği barındıran bölümleri açıkça işaretle).
2. `11.3. Tema Trigonometri matematik öğretim programı.pdf` dosyasındaki tüm öğrenme çıktılarını ve Fen Liseleri için zorunlu `*` zenginleştirme maddelerini çıkar.
3. Tüm ilkelere göre **15 blokluk (5 hafta × 3 gün = 30 ders saati) komple tema planını** kendin tasarlayıp anlaşılır bir tablo hâlinde onayıma sun. Tabloda her blok için şunlar yer alsın:
   - Blok No (Hafta/Gün) ve Alt Konu Başlıkları
   - İlgili Öğrenme Çıktısı / Zorunlu `*` Zenginleştirme (varsa)
   - 1. PDF (Tahta Anlatımı) için MEB + yardımcı kaynak sayfa/örnek/test/seans eşleştirmesi ve `[Akıllı Tahta]` / kısa ispat-modelleme notu
   - 2. PDF (Öğrenci Çalışma Kâğıdı) kapsam ve kaynak havuzu özeti
   - Ev Ödevi (yalnızca `3. Tema matematik 11 DERS KİTABI.pdf`, karekod PDF'leri, performans/araştırma görevleri)
4. Planın altına süre sıkışması, kaynaklar arası 10. sınıf sızması veya görsel/taranmış (OCR gerektiren) PDF varsa bunu kısaca raporla.

Ben planı onayladıktan sonra son hâlini `PLAN.md` olarak kaydedeceğiz ve **Blok 1'den başlayarak** `bloklar/blok01/` altında tek tek üretime geçeceğiz.