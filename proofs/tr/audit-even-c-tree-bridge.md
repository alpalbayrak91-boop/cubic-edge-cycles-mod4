HÜKÜM: Teorem A ÇÜRÜTÜLEMEDİ (yanlış 0, boşluk 0, yazım 3); ispat bilgisayar destekli, insan uzman okuması YOK

# Teorem A bağımsız düşman denetimi

24 Aralık 2026 · TASLAK.

**Denetlenen sürüm.** `proof-even-c-tree-bridge.md` belgesinin taahhüt öncesi iki erken taslak sürümü (denetim sırasında yazarı tarafından güncellenen iki sürüm) incelendi. İki sürümün de **§1, §3, §4 ve §5** bölümleri okundu; ispat adımları aynıdır. Güncellenen taslak §2'ye Önerme 2.1'i, §4 ve §5'e sınama satırları ile Sonuç 5.2'nin yeni biçimini eklemiştir. §2 (Önerme 2.1) istenen kapsamın dışındadır; §6–§9 okunmuş ancak denetlenmemiştir; bu iki erken taslaktan sonraki değişiklikler (25 Aralık tarihli taahhüt sürümü ve sonraki ekler dahil) bu denetimin kapsamı dışındadır.

## 1. İfade ifade hüküm

| ifade | hüküm | not |
|---|---|---|
| Lemma 1.1 (a)(b)(c) uzunluk formülleri | DOĞRU | elle; ayrıca bağımsız formül doğrulaması: $6.810$ tek, $9.288$ seri, $9.625$ çapraz açık çevrim, hepsi formülle aynı ve köşe tekrarsız |
| Katılık koşulları (S1)–(S3), $\tau = 0$ | DOĞRU | "tanık yok" doğrudan (S1)–(S3)'ü verir; "$e$ katı" varsayımı gerekmiyor |
| Ağaç modeli ($|B| = c - 2$, $D_{ij} = d - 2 - (j - i)$, ayrıklık) | DOĞRU | |
| Önerme 2.1 ($F_m$ ailesi) | istenen kapsamın dışında | elle örnekleme; $m = 3 \dots 15$ taramasında tek kulak katısı yalnız $m = 4, 8, 12$ |
| Lemma 3.1–3.5, 3.7 | DOĞRU | elle; tanımdan yazılan ağaç sınamasında ihlal $0$ |
| Lemma 3.6 ($K \ge c/2 - 3$) | DOĞRU | aşağıda (b) |
| Lemma 4.1 (C0)–(C3) | DOĞRU | elle; genel bağlantılı köprüde de geçerli |
| Önerme 4.2 ($4, 72, 16, 0$) | DOĞRU | yazarın kodu okunmadan bağımsız soyut tarama: $K = 1 \dots 5$ için $4, 72, 16, 0, 0$ |
| Sonuç 4.3 (Lemma K) | DOĞRU | §3'teki çizge sınamalarında ihlal $0$ |
| Teorem A | DOĞRU (hesap kısmı bağımsız kodla) | $c \le 24$ ayrıca doğrudan sayıldı |
| Teorem A notları (1)–(3), Sonuç 5.1 | DOĞRU | not (1) tek $c$ için de $c = 5 \dots 23$'te sayımla sınandı |
| Sonuç 5.2 | DOĞRU | $c = 10$: $32$, $c = 18$: $1.536$; $c = 20, 22, 24$'te tek kulak katısı yok ($c = 20$ dahil) |

## 2. Sorulan zayıf noktalar

**(a) Tanımlar.** Bir kirazın iki yaprağı ağaçta aynı renkte olduğundan "farklı sınıf" ile "etiket farkı tek" aynı şeydir. "Tek kiraz köşesi" $c$ çiftken $e$'nin seçiminden bağımsızdır ($|x - y|$ ile $c - |x - y|$ aynı paritede); $c$ tekken bağımlıdır, ama Lemma K yalnız çift $C$ içindir. $K \ge 2$ iken kiraz köşesi $B$'de derece $1$'dir, yani her kapsayan ağacın yaprağıdır.

**(b) $K \ge c/2 - 3$.** Kök ya da yaprak sırası seçimi kullanılmıyor. Bir $X$ sınıfında en çok iki uç, en çok bir "büyük özel dallı" yaprak dışarıda kalır; ötekilerin her biri ayrı bir karma kirazdadır (kirazda tek $X$ yaprağı vardır, $c \ge 4$'te kirazlar ayrıktır). $|X| \le 3$ iken eşitsizlik kendiliğinden doğrudur. Yoğunluk (ardışık etiket) kullanılmıyor.

**(c) $K \le 3$ sayımının kapsamı.** Koşullar yalnız sıra tipi ile ardışık farkların $\bmod 4$ kalanına bağlı; her fark $1 \dots 4$ aralığına indirilebilir. $K = 4$ için $4^7$ fark dizisi $\times\; 105$ eşleme $\times\; 2^4$ yön bütün durumları kapsar (bağımsız tarama geçersiz kısmi yapıları budar; koşullar alt aileye geçtiğinden budama kayıpsızdır). Dörtten çok kiraz varsa dördü seçilir.

**(d) Birleşim.** $K \le 3$ ve $K \ge c/2 - 3$ birlikte $c \le 12$ verir: $14$ ve üstü bütün çift $c$'ler kapanır. Kalan $c = 4, 6, 8, 10, 12$ için doğrudan sayım gerçekten gerekli ve yapılmış; bağımsız kodla aynı sonuç çıktı. Boşta $c$ kalmıyor.

**(e) Köşe ayrıklığı.** Çapraz çiftte kullanılan $P$ parçaları $[0, i_1], [i_2, j_1], [j_2, L]$ ayrık. (C3)'te üçüncü kiraz köşesi $p_m$, $T_B$'nin yaprağı olduğundan $p_k$–$p_l$ yolunun üstünde olamaz.

## 3. Bağımsız hesaplar (hepsi bağımsız denetçi kodu)

| denetim koşusu | kapsam | sonuç |
|---|---|---|
| Soyut sistem taraması | soyut sistem, $K = 1 \dots 5$ | $4, 72, 16, 0, 0$ (yazarla aynı) |
| Kübik ağaç tam sayımı, yoğun, $\tau = 0$ | $c = 3 \dots 24$ BÜTÜN kübik ağaçlar ($c = 24$'te $254.371$ ağaç), bütün etiketlemeler | tek kulak katısı: $c = 3$: $6$, $c = 10$: $32$ (tek ağaç), $c = 18$: $1.536$ (tek ağaç), ötekiler $0$; **iki kulak katısı $c = 4 \dots 24$'te $0$** ($c = 3$, yani $K_4$: $6$) |
| Kübik ağaç tam sayımı, $\tau = 1, 3$ | $c = 5, 7, 9$ | $8$; $64 + 32$; $112$ (önceki sayımlardaki $8, 96, 112$ ile aynı) |
| Kübik ağaç tam sayımı, seyrek etiket | yazarın $10$ $(c, N)$ çifti | $152, 160, 656, 3.408, 448, 8.320, 1.600, 49.928, 2.048, 1.120$: onu da aynı; iki kulak katısı $120 + 56 + 424 + 128 = 728$ aynı; yapı lemması ihlali $0$; en büyük $K = 3$ |
| Kiraz ağırlıklı rastgele ağaç taraması | $c = 22 \dots 30$, yaprakları çoğunlukla kirazda olan rastgele ağaçlar ($c = 22, 24, 26, 28, 30$ için $1.983, 1.128, 743, 540, 497$ farklı ağaç), her ağaçta bütün etiketlemeler | iki kulak katısı $0$; $c = 26$'da tek kulak katısı bir ağaç bulundu, hepsinde iki kulak tanığı var |
| Rastgele ağaç + benzetimli tavlama | $c = 14 \dots 30$ rastgele ağaç + tavlama | karşı örnek yok. ZAYIF sınama: $c$ başına $1$–$14$ ağaç; bilinen $c = 18$ katılarını da bulamadı |
| Kübik çizge tam taraması (`geng`) | $n = 6 \dots 18$ bütün $3$-bağlantılı kübik çizgeler, bütün çift çevresel $(C, e)$ | $n = 6 \dots 18$ çift sayıları $48, 60, 540, 2.188, 23.346, 233.580, 4.066.100$ (bilinenlerle aynı); tek kulak tanığı olmayan $1$ ($n = 18, c = 10$, ağaç); iki kulak tanığı olmayan $0$ |
| Aynı, Lemma K hipotezi | $n = 14$: $112$, $n = 16$: $288$, $n = 18$: $33.292$ $(C, e)$; en büyük $K = 5$ | ihlal $0$ |
| Aynı, ağaç köprü | $n = 6, 10, 14, 18$: $48, 396, 10.840, 1.227.810$ $(C, e)$ | ihlal $0$ |
| Rastgele kübik çizge + Lemma K taraması | $n = 14 \dots 24$, en az $4$ tek kirazlı $6.000$ rastgele çizge ($5.269$'u $3$-bağlantılı) | hipotez $81.132$ $(C, e)$, en büyük $K = 6$, ihlal $0$ |

Bağımsızlık notu: Yazarın soyut tarama programları, denetçinin kendi sayıları çıktıktan sonra okundu. $F_m$ ailesi tanımı, ilgili sınama kipinden önce yazarın betimlemesinden alındı. Koşul listesi (C0)–(C3) ispattan alındı ve ayrıca yeniden türetildi. Lemma K sınamalarında $n \le 18$'deki hipotezli çiftlerin biri dışında hepsinde tek kulak zaten yetmektedir; Lemma K'nın iki kulak gücünü asıl sınayan veriler $c = 10, 18, 26$'daki tek kulak katılarıdır.

## 4. Düzeltme önerileri (yazım; hükmü etkilemiyor)

1. Lemma 3.6: "$c \ge 4$" yazılmalı ($c = 3$ yıldızında kirazlar ayrık değildir).
2. §4 tanımı: "tek kiraz köşesi"nin $e$'den bağımsızlığının $c$ çift iken geçerli olduğu yazılmalı.
3. İlk taslaktaki `[GAP-3]` cümlesi ("tek kulak katıları tam olarak $c = 3$ ve $c = 10$") YANLIŞTI: $c = 18$ karşı örnektir. Yazar güncellenen taslakta düzeltmiştir. Teorem A bu cümleyi kullanmamaktadır. Başka dosyalara alıntılandıysa orada da düzeltilmelidir.

*(Kamuya açık temiz sürümde bu düzeltmeler `proof-even-c-tree-bridge.md` içine işlenmiştir.)*

## 5. Nihai hüküm

**Teorem A: ÇÜRÜTÜLEMEDİ.** $c \le 24$ için yapı lemmalarına ve soyut sayıma dayanmayan tam sayımla da doğrulandı; $c \ge 26$ için Lemma 3.6 (elle) ile Önerme 4.2'nin (sonlu sayım; yazarın iki programı ve bu denetimin üçüncü programı) birleşimine dayanıyor.

**En zayıf adım:** Önerme 4.2'nin $K = 4$ satırı elle okunur bir ispat değil, program çıktısıdır; resmî (Lean) denetimi yok.

**Kapsam dışı:** §2 (Önerme 2.1) istenen kapsamın dışında bırakıldı; §6–§9 (Lemma 6.x, 7.x, Önerme 8.1, tam-$2$ tabloları) okundu, denetlenmedi. Teorem yalnız $\bmod 4$ verir; farkın tam $2$ olması, tek $C$ ve çevrimli köprü açık. İnsan uzman okuması ve yenilik araştırması yapılmadı.
