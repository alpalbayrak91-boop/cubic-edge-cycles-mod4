HÜKÜM: GAP-2 ispatı (Teorem C: $c \ge 5$ tek, $B$ ağaç $\Rightarrow$ en çok iki kulak) ÇÜRÜTÜLEMEDİ: yanlış $0$, boşluk $1$ (küçük, onarımı yazılı ve hesapla sınandı), yazım $4$; ispat bilgisayar desteklidir, insan uzman okuması yok.

# Tek $c$, ağaç köprü (Teorem C): bağımsız düşman denetimi

25 Aralık 2026 · TASLAK.

**Denetlenen:** `proof-odd-c-tree-bridge.md` (`COMMITMENTS.sha256` 16 haneli önek eşleşmesi: `3ce80cba454c8e96`).

## 1. İfade ifade hüküm

"DOĞRU" burada "her adımı yeniden türettim, hata bulamadım" demektir.

| ifade | hüküm | dayanak |
|---|---|---|
| §1 kurulum: boylar, (S1)–(S3), (O1), (O2), yansıma | DOĞRU | elle; ayrıca çizgede kaba kuvvet (§4.1) |
| Lemma 1 ($\alpha \equiv \beta \equiv 2 \pmod 3$) | DOĞRU | elle |
| Lemma 2 (en çok bir aynı-sınıf kirazı) | DOĞRU | elle, bütün alt durumlar |
| Lemma 3 (en çok üç karma kiraz) | DOĞRU (bilgisayar destekli) | bağımsız program: $K = 4 \to 0$ ($\tau = 1, 3$) |
| Lemma 4 ($c \ge 19 \Rightarrow$ üçlü kol) | DOĞRU | elle: $K \le 4$, dallanma ağacında $2K - 3$ kenar, $c \le 8 + 10 = 18$ |
| Lemma 5 ($X$ aralıktır) | BOŞLUK (küçük, onarıldı) | §2; sayımlar bağımsız programla aynı çıktı |
| Sonuç 5.1 ($0, L \in M$) | DOĞRU | elle |
| Lemma 6, Adım 1–6 | DOĞRU | elle, satır satır (§3) |
| Teorem C | ÇÜRÜTÜLEMEDİ | yukarıdakiler + bağımsız $c = 5 \dots 17$ taraması; ek olarak $c = 19$ |
| §5 birleşme: $B$ ağaç, $G \ne K_4 \Rightarrow$ (PE2) | KOŞULLU | Teorem A'ya dayanır; burada yeniden denetlenmedi (bkz. `audit-even-c-tree-bridge.md`) |
| §6 tablo ($c = 5 \dots 17$) ve §6 çift $c$ yan sınaması | DOĞRU | bütün sayılar yeniden üretildi (§4.3) |
| §7 yörünge sayıları ($1; 8 + 2; 12; 1.297 + 86; 1.088$) | DOĞRU | aynı sayılar (§4.3) |
| §7 $\mathrm{TL}_c$: tek kulak her tek $c \ge 5$'te yetmez | DOĞRU | elle; $c = 5, 7, 9, 11$'de çizgede kaba kuvvet |

Dış teorem çağrısı: `proof-odd-c-tree-bridge.md` Lyngsie–Merker 4.3/4.4'ü hiç çağırmıyor; denetlenecek hipotez yok.

## 2. BOŞLUK 1: asma boyu yalnız iki değerle taranmış, gerekçesi yazılmamış

**Yer.** Lemma 5'in ispatı: "bölünecek kenar, bölme yeri $\bmod 4$, asma boyu, etiketin sırası ve kalanı ile hepsi üretilir".

**Neden.** Asma boyu $\bmod 4$ dört değer alır; yazarın iki soyut tarama programı ($h \in \{1, 2\}$ ve $h \in \{0, 1\}$) yalnız ikisini tarıyor. Metin bunu söylemiyor. Okuyan için "hepsi üretilir" cümlesi bu hâliyle eksik.

**Onarım (elle).** Eklenen $y$ yaprağının asma boyunu $2$ artır, $y$'nin etiketini de sıra bozulmadan $2 \pmod 4$ kaydır (araya $4$'ün katları açılabilir, sıra korunur). $y$'yi içeren her çiftte $d$ ve $|\text{etiket farkı}|$ $2 \pmod 4$ değişir, $D$ değişmez; çapraz terim $2(j_1 - i_2)$ en çok $4$'ün katı kadar değişir; $d$'nin ve etiketin paritesi aynı kaldığından sınıflar aynıdır; topoloji aynıdır. Demek $h$ ile $h + 2$ aynı kısıtları ve aynı sözcüğü verir, $h \in \{1, 2\}$ yeter. İkinci yaprak birincinin asma kenarına takılıyorsa bu $2$ birim fark kenarın $y$ tarafındaki parçasına konur, aynı eşleme geçer.

**Sınama.** Bağımsız program indirgemesiz, $h = 1 \dots 4$'ün hepsiyle koştu: $M^* X^* M^*$ dışı sözcük $0$ (§4.2). $h \in \{1, 2\}$ ile yazarın sayıları aynen çıkıyor.

Not (kusur değil): Yazarın programları kiraz ve kol yapraklarının kenarlarını ve $s_i s_{i+1}$ kenarlarını da bölüyor. Bu $T'$'de olamayacak yapıları da kapsayan bir üst kümedir, sonucu zayıflatmaz. Sayılar ($21.036 / 474.169$) bu geniş kümenin sayılarıdır; metinde söylenmesi iyi olur. *(Kamuya açık temiz sürümde bu onarım ve aşağıdaki yazım düzeltmeleri `proof-odd-c-tree-bridge.md` içine işlenmiştir.)*

## 3. Yazım ve kapsam notları

1. **İlk satır "her hesap iki ayrı programla" fazla söylüyor.** $c = 17$'de $5$ ve daha çok kirazlı $988$ ağacı yazarın tarafında yalnız birinci program taramış (§0 ve §6 bunu doğru yazıyor). Bu denetimin taramasıyla bu dilim artık ikinci programdan da geçti.
2. **§6'da $c = 5, 7, 9$ için "ikisi".** Yazarın çıktılarında ikinci programın yalnız $c = 11$ ve $13$ koşusu var; $c = 5, 7, 9$'un ikinci program izi dosyalarda yok. Sayılar doğru (§4.3).
3. **§0 "$c$'nin tekliği YALNIZ Lemma 1'de ($0, L \in M$)".** Lemma 1'in "iki sınıf da boş değil" sonucu Lemma 2'de de kullanılıyor ($\bar{X} \ne \emptyset$); teklik oraya da dolaylı girer.
4. **Lemma 6 "$L \ge 7$ çift":** $L \ge 8$ demek; Adım 5'te kullanılan $N = L - 1 \ge 6$ sağlanır. Sonuç değişmez.

Lemma 6'da özellikle zorlanan yerler (hepsi geçti): Adım 1'de $s_2 \in P_0, s_3 \notin P_0$ hâli; Adım 2'de $g \notin \{a, a + 1\}$; Adım 3 (XX)'te $w = x + 1 < y$ ve $i(w) \ne j$; (MM)'de $w = \ell_2$ için $i(w) > j$; $H_j$'de alt ve üst $M$'nin birlikte bulunamayışı; Adım 5'te $z > y$ hâlinin $(y, L)$ ile kapanışı ve yansımanın indis paritesini koruması ($N + 1 = L$ çift); Adım 6'nın $i = 1, 2$ çelişkisi.

**Yoğunluk gerçekten kullanılıyor mu?** Evet. Soyut taban yapıları boş değildir ($193$ yapı), yani seyrek etiketle $\text{Katı}(\tau)$ sağlanabilir; ispat onları "çürütmez". Yoğunluk Lemma 1'de ($\alpha + \beta = 1$), Lemma 2'de ($0, x + 1$, $E$'nin etiketleri), Sonuç 5.1'de ve Lemma 6'da ($w = x + 1$, Adım 4'teki $X = [1, L - 1]$, Adım 6) girer. `proof-bipartite-bridge-with-cycle-and-theorem-3.md` §6'nın seyrek örnekleri çevrimli köprüler içindir; bu ispatın kapsamında değildir.

**$3$-bağlantılılık.** İspat yalnız "$T'$ iç dereceleri $3$ olan ağaç" der. Ters yön de sorunsuz: ağaç köprülü her yoğun etiketleme $3$-bağlantılı kübik çizge verir ($420$ rastgele örnekte sınandı); tablodaki sayılar bu yüzden gerçek çizgelerdir.

## 4. Bağımsız sınamalar

Programlar yazarın kodu okunmadan yazıldı ve ilk sonuçlar alındı. Yazarın iki soyut tarama programı sonra, sayım farkını açıklamak için okundu; bölme temsil kipi ondan sonra eklendi. Bu kip yalnız yazarın sayılarını eşlemek içindir; Lemma 5'in sınaması indirgemesiz ham kiptir.

### 4.1 Formüller
$c = 4 \dots 10$, her $c$ için $60$ rastgele yoğun etiketli ağaç ($420$ çizge): $e$'den geçen çevrimlerin tek ve iki $B$-parçalı olanlarının boyları kaba kuvvetle sayıldı; tek kulak, seri ve çapraz formüllerinin verdiği kümelerle aynı. $\mathrm{TL}_c$'de çift boylar: tek kulakla yalnız $c + 1$, iki kulakla yalnız $c + 3$ ($c = 5, 7, 9, 11$).

### 4.2 Lemma 3 ve Lemma 5 (ayrıklık dörtlü ölçütüyle)
- Lemma 3, $\tau = 1$ ve $3$: adlı kirazlarla $K = 1, 2, 3, 4$ için $1, 28, 48, \mathbf{0}$. Kiraz adları ($K!$) ve $K = 3$'te yıldız kollarının üçüne birden $2$ ekleme çarpanı bölününce $1, 14, 4, 0$: yazarın parite süzgeçli sayıları.
- Lemma 5, ham (indirgemesiz, yalnız $T'$'de olabilecek bölmeler, $h = 1 \dots 4$), $\tau = 1$ ve $3$ aynı: taban $464$; bir ek yaprak $20.032$; önce $M$ sonra $X$ $194.816$; önce $M$ sonra herhangi bir yaprak $373.760$. Hepsinde $\ell_2, \ell_3$ aynı sınıfta (taban) ve $M^* X^* M^*$ dışı sözcük $\mathbf{0}$.
- Yazarın temsil seçimiyle (bütün kenarlar bölünür, $h \in \{1, 2\}$, izomorfizm ve yansımaya bölünür): $193, 21.036, 5.787, 474.169$. Dördü de aynen.

### 4.3 Yoğun tarama
Yöntem: ilk sınıf değişimi $t, t + 1$'den iki yana yerleştirme, bütün kübik ağaçlar, iki sınıflı bütün etiketlemeler.

| $c$ | ağaç | yalnız (S1), $\tau = 1 / 3$ | (S1)–(S3), $\tau = 1 / 3$ |
|---|---:|---:|---:|
| 5 | 1 | 8 / 0 | 0 / 0 |
| 7 | 2 | 64 / 32 | 0 / 0 |
| 9 | 6 | 112 / 0 | 0 / 0 |
| 11 | 18 | 20.960 / 1.168 | 0 / 0 |
| 13 | 66 | 25.624 / 0 | 0 / 0 |
| 15 | 265 | – | 0 / 0 |
| 17 | 1.132 | – | 0 / 0 |
| **19** (yazarın tablosunda yok) | 5.098 | – | **0 / 0** |

Yörünge sayıları: $1;\; 8 + 2;\; 12;\; 1.297 + 86;\; 1.088$. Boş dönmeyen denetim koşuları (çift $c$, iki sınıflı): $c = 8, 12, \mathbf{16}$: $\tau = 1$'de $8$, $\tau = 3$'te $0$; $c = 10, 14$: $\tau = 3$'te $8$, $\tau = 1$'de $0$; hepsi tek yörünge, $M = \{0, L\}$. $c = 16$ yazar tarafında süre sınırında kesilmişti; burada tamamlandı (tek program).

$c = 19$ sonucu ispatın ilk "genel" değerini (Lemma 4–6'nın devreye girdiği yer) uçtan uca, lemmalardan bağımsız sınar.

## 5. En zayıf adım

Lemma 5'in sonlu sayımı. Doğruluğu "bütün yapılar bir yaprak ekleyerek üretilir" indirgemesine ve programlara dayanır; elle okunur ya da Lean'de denetlenmiş ispatı yok. Üç programın sayıları aynı, $c = 19$ taraması da uyumlu; yine de bu bir insan okumasının ya da biçimsel ispatın yerini tutmaz. $c \ge 21$ için doğrudan tarama yapılmadı. Yenilik incelenmedi.
