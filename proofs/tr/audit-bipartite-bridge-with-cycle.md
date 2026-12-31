HÜKÜM: Teorem 1, 2, 3, Sonuç 3.2 ve Önerme 4 ÇÜRÜTÜLEMEDİ (yanlış 0; onarılmış küçük boşluk 1; yazım 4). Teorem 1 [LM] 4.3 ve 4.4'e, Teorem 3 bilgisayar destekli Lemma K'ya, Önerme 4 sonlu hesaba dayanır. İnsan uzman okuması YOK.

# İki parçalı çevrimli köprüler ve Teorem 3: bağımsız düşman okuması

24 Aralık 2026 · TASLAK.

**Denetlenen:** `proof-bipartite-bridge-with-cycle-and-theorem-3.md` (`COMMITMENTS.sha256` özeti: `70904dba945119dcd311f5ce52aee527b4ba49089918c317438545fd4486d9bc`, denetimin başında ve sonunda aynı). Yazarın kodları okunmadı; ancak ispat metni ve oradaki sayılar, denetçinin kendi kodunu yazmasından önce okundu — bağımsızlık kod düzeyindedir.

## 1. Hüküm tablosu

| ifade | hüküm | dayanak |
|---|---|---|
| Teorem 1 ($c$ çift, $B$ iki parçalı ve çevrimli: $D \equiv 0$ kulağı) | ÇÜRÜTÜLEMEDİ | adımlar elle yeniden türetildi; [LM] 4.3 ve 4.4 doğruysa |
| Teorem 2 ($c$ tek, iki parçalı, $Z_4$'lü: aynı $(i, j)$'de $D \equiv 1$ ve $3$) | ÇÜRÜTÜLEMEDİ | elle, dış teorem yok |
| Teorem 3 ($c$ çift, $c \ge 4\mu + 14$: en çok iki kulak) | ÇÜRÜTÜLEMEDİ | elle + Lemma K ($K = 4$ satırı program çıktısı) |
| Sonuç 3.2 ($c$ çift, $\mu = 1$) | ÇÜRÜTÜLEMEDİ | $c \ge 18$ Teorem 3; $c = 4 \dots 16$ bağımsız tam sayım: $0$ |
| Önerme 4 ($k \le 11$, tip 1/2/4) | ÇÜRÜTÜLEMEDİ | dal biçimi elle; koşu sınırı bağımsız program: $N = 6$'da $0$ |

## 2. Dış teoremler: aktarım denetimi

Birincil metin: Lyngsie–Merker, *Cycle lengths modulo $k$ in large $3$-connected cubic graphs*, Adv. Comb. 2021:3 (arXiv:1904.05076).
- **4.3 aynen:** "Let $G$ be a $2$-connected subcubic graph and $x, y, z \in V(G)$. If $d(v) = 3$ for all $v \in V(G) \setminus \{x, y, z\}$, then there are two $x - y$ paths $P_1, P_2$ with $1 \le |E(P_1)| - |E(P_2)| \le 2$." Aktarım DOĞRU.
- **4.4 aynen:** "Let $x_1, x_2, y, z$ be four distinct vertices of degree $2$ in a $2$-connected graph $G$. If $d(v) = 3$ for all $v \in V(G) \setminus \{x_1, x_2, y, z\}$, the vertices $x_1, x_2$ are not adjacent, and $x_1, x_2$ are not opposite vertices in a $4$-cycle in $G$, then there are two $x_1 - x_2$ paths $P_1, P_2$ with $|E(P_1)| - |E(P_2)| \in \{1, 2\}$." Aktarım DOĞRU.
- [LM]'nin ispatları burada satır satır denetlenmedi. Küçük sınama ($n \le 12$, bütün $2$-bağlantılı uygun çizgeler): 4.3'te ve 4.4'te ihlal $0$ (4.4 için $8.651$ çift). 4.4'ün dışladığı konumlarda iki yolun gerçekten bulunmadığı çiftler var; koşul gereklidir.

## 3. Adım adım denetim

| adım | hüküm | not |
|---|---|---|
| Lemma 1.1 | DOĞRU | kiriş durumunda da $Z'$ gerçek çevrim (öteki yay en az $2$ kenar) |
| Lemma 1.2, 1.3 | DOĞRU | iki yapraklı köşe çokluğuyla sayılır |
| Lemma 1.4 | DOĞRU | büzülmüş çizge basit, $3$-bağlantılı; $G[W]$ $2$-bağlantılı ve TAM üç derece-$2$ köşeli. Fark $1$, iki parçalılıkla dışlanıyor. Uzantılar $W$'nin dışında, yollar $B$ içinde ve köşe tekrarsız; $D$ simetrik ($|i - j|$) olduğundan $i < j$ sırası sorun değil |
| Lemma 1.5 (a) | DOĞRU | $j$ uç olmadığından $y$'nin öbür yanında bir $k$ var |
| Lemma 1.5 (b) | DOĞRU | yol çevirme adımı: $u_l$'den gelen yol $w$'ye ancak $w_1, w_2$ üzerinden girebilir. $v = w_1$ gibi uç durumlar da çalışıyor |
| Lemma 1.6 | DOĞRU | "$U$ ile $U'$ kesişiyor, $W$ ile $W'$ $M$'de kesişiyor, öyleyse iç içe" |
| T1 (İ) | DOĞRU | $k - 2\delta \equiv 0 \pmod 4$ |
| T1 Adım 1, $4 \mid k$ | DOĞRU | dört alt durum tam. $\bar{P} = \emptyset$ ise orta madde de geçerli ($Q$ yapraksız kalır); metin bunu yalnız (c) için söylüyor: YAZIM |
| T1 Adım 1, $k \equiv 2 \pmod 4$ | BOŞLUK (küçük, onarıldı) | aşağıda |
| T1 Adım 2 | DOĞRU | $U \cap B$ çevrimsiz ve kesimi $3$: tek köşe |
| T1 Adım 3 | DOĞRU | $c = 6$ ve $c = 4$'ün bütün sınıf dağılımları elle sayıldı. 4.4'ün koşulları sağlanıyor: $B$'de tam dört derece-$2$ köşe, köprü kenarı yok, altkübik; dolayısıyla $2$-bağlantılı. Komşuluk (boy $1$) ve $4$-çevrimde karşılıklılık (boy $2$), bütün yolların $3 \pmod 4$ olmasıyla dışlanıyor |
| T2 | DOĞRU | $x$'in bir $u_i$ yaprağı olduğu durum yazılmamış; $c \ge 3$ olduğundan kesemez: YAZIM |
| T2 "Kalan" paragrafı | DOĞRU | yalnız indirgeme; açık olduğunu doğru söylüyor |
| T3 kötü sayısı $\le 2\mu$ | DOĞRU | budanan her parça ayrı bir $b_j$'ye tek kenarla bağlı, eşleme bire bir |
| T3 $Q(j)$ türleri | DOĞRU | derece-$2$ zincirinden geçen tek yapraklı $Q(j)$, tür (2)'ye düşüyor |
| T3 sayım | DOĞRU | $K \ge c/2 - 3 - 2\mu \ge 4$ tam olarak $c \ge 4\mu + 14$ demek. $\mu$ çevrim sayısı değil, bağımsız çevrim sayısıdır ($|E| - |V| + 1$): YAZIM |
| Lemma K (`proof-even-c-tree-bridge.md` 4.1–4.3) | DOĞRU | zorunlu koşullar yeniden okundu; bağımsız tarama $K = 1 \dots 4$ için $4, 72, 16, 0$ verdi |
| Yerel denklem (§5) | DOĞRU | |
| Önerme 4, dal biçimi | DOĞRU | "yan dalında kiraz var" cümlesi, yan dalın tek yaprak olamayacağını da gerektirir (o yaprağın $D_j$'si iki yapraklı olurdu): YAZIM |
| Önerme 4, $k \le 11$ ve $k \le 5$ | DOĞRU | $5 + 5 + 2 = 12$ ve $5 + 1 = 6$; $k$ tek olduğundan $11$ ve $5$ |

**Tek boşluk (T1 Adım 1, $k \equiv 2 \pmod 4$, $R$'nin saflığı).** Metin $f_\varepsilon^P$ çıkışının $M_\varepsilon$'yi $R$'ye bağladığını varsayıyor; $M$ içindeki ucun $M_\varepsilon$'de olduğu gösterilmemiş (yalnız öteki paritenin $M$'sinde olabilirdi).
*Onarım:* Uç $M_\varepsilon$'de değilse $M_{\varepsilon'}$'dedir. $M$'nin dışına çıkan kenar $H_{\varepsilon'}$ içinde olduğundan $F_{\varepsilon'}$ kümesindedir; ama dört kenarın farklı olduğu bir satır önce gösterildi. Çelişki. Sonuç etkilenmiyor. *(Kamuya açık temiz sürümde bu onarım ve dört yazım düzeltmesi `proof-bipartite-bridge-with-cycle-and-theorem-3.md` içine işlenmiştir.)*

**Sorulan noktalar.** (a) [LM] koşulları iki uygulamada da sağlanıyor. (b) Aynı evreli uçlarda bütün $D$'ler çift; iki parçalılık hem bunu hem farkın $1$ olamayacağını veriyor; fark $2$ ise iki $D$'den biri $0 \pmod 4$. (c) Yollar $B$ içinde, ayrık parçaların birleşimi. (d) Sayım doğru.

## 4. Bağımsız hesap

**Bütün $3$-bağlantılı kübik çizgeler, bütün $(e, C)$.** Çift/tek toplamları bilinen sayılarla aynı ($n = 16$: $233.580 / 261.614$).

| $n$ | çizge | T1 hipotezi | T1 ihlal | T2 hipotezi | T2 ihlal |
|---|---:|---:|---:|---:|---:|
| 6 | 2 | 0 | 0 | 0 | 0 |
| 8 | 4 | 40 | 0 | 3 | 0 |
| 10 | 14 | 72 | 0 | 68 | 0 |
| 12 | 57 | 870 | 0 | 179 | 0 |
| 14 | 341 | 2.834 | 0 | 3.958 | 0 |
| 16 | 2.828 | 66.292 | 0 | 23.889 | 0 |
| **toplam** | | **70.108** | **0** | **28.097** | **0** |

T1 hipotezli çiftlerde yalnız $c = 4, 6, 8$ görülüyor; daha büyük $c$'yi aşağıdaki sınamalar yokluyor.

**Köprü-önce tam geri izleme.**

| sınama | kapsam | sonuç |
|---|---|---|
| Tek çevrimli $B$, bütün sıralamalar, $D \equiv 0$ kulağı yok | $c = 3 \dots 11$, ayrıca $c = 12, 14, 16$ ($908, 4.766, 25.788$ köprü) | çift $c$'de $0$; tek istisna $c = 5$ ($16$ etiketleme) |
| Teorem 2 ihlali | iki parçalı, $Z_4$'lü, bütün $\mu$, $|B| \le 11$, tek $c = 3 \dots 11$ | $0$ |
| **T1'in asıl düzeneği: SEYREK etiket** (yalnız sıra ve $\bmod 4$ kalan) | iki parçalı çevrimli $B$, $|B| \le 11$ bütün $\mu$, $|B| = 12$'de $\mu \ge 2$ | $D \equiv 0$'sız olanların sınıf boyları yalnız $(2,2), (2,3), (3,3)$; $c \ge 7$'de $0$. Adım 1–2'nin sonucu tam böyle |
| İki parçalı olmayan $B$, yoğun etiket, çift $c$ | $|B| \le 11$, bütün $\mu$ | $0$ (açık olan BOŞLUK-1 için de karşı örnek yok) |
| Teorem 3'ün ara sayımı | iki parçalı olmayan seyrek katı $18.200$ örneğin $11.656$'sı, $36.910$ kapsayan ağaç | $\text{kötü} \le 2\mu$ ve $K \ge |X| - 3 - \text{kötüler}$: ihlal $0$ |
| Önerme 4 dal biçimi | aynı örneklerin $\mu = 1$, $|Z|$ tek olanları | olağan kapıların hepsi tip 1, 2 ya da 4 |
| Önerme 4 koşu sınırı | $k \equiv 1, 3 \pmod 4$, $N = 1 \dots 7$, tip 1/2/4 | $N = 5$'te $11$ tip dizisi (en az dördü tip 1), $N = 6$ ve $7$'de $0$ |

Sınırlar: Ara yapı kontrolü $|B| = 9$'da $12.544$ örnekten $6.000$'ini rastgele seçti. Teorem 3'ün kendisi ($c \ge 18$) doğrudan sınanmadı, yalnız ara eşitsizliği sınandı.

## 5. Paralel çalışma notunun dört teoremi (denetim sonrası karşılaştırma)

Paralel bir çalışma notu, ana ispatın okuması bittikten sonra incelendi (denetim sırasında ek bir bölüm eklendi, ancak dört teoremin metni değişmedi; notun sayısal tabloları yeniden denetlenmedi).

| teorem | hüküm | not |
|---|---|---|
| 1 ($c$ çift, iki parçalı, tek çevrimli) | ÇÜRÜTÜLEMEDİ, adımlar DOĞRU | dış teorem kullanmadan Teorem 1'in $\mu = 1$ hâli |
| 2 ($c$ tek, $B = C_c$) | ÇÜRÜTÜLEMEDİ; ispatta BOŞLUK (onarıldı) | aşağıda; $c = 3, 5, 7, 9, 11$ hesabı: iki kalan da hep var |
| 3 ($c$ tek, tek çevrimli, $4 \mid |Z|$) | ÇÜRÜTÜLEMEDİ, adımlar DOĞRU | Teorem 2'nin özel hâli |
| 4 (iki parçalı, $3$-kapılı blok) | ÇÜRÜTÜLEMEDİ, adımlar DOĞRU ([LM] 4.3 ile) | Lemma 1.4'ün özel hâli; $c$'nin çift olması kullanılmıyor |

**Teorem 2'deki boşluk (Durum A, $c = 5$).** "$x = 2$ ise $\theta(2) = 0$" deniyor; kalan $0 \pmod 4$ olduğundan $\theta(2) = 4$ de olabilir. Eksik durum: $2 \in E$ ve $\theta(2) = 4$. $E$'nin üçüncü elemanı $1$ ise $\theta(1) = 1 < 4$, azalmayla çelişir. $3$ ya da $4$ ise $1 \in O$ ve $\theta(1) = 4$ olur ($0$ dolu), $\theta(2)$ ile çakışır. İfade ayakta.

**Yazım:** Notun ilgili bölümündeki "$1.092$ tane $F_m / \mathrm{TL}_c + 1$ kenar" sayısı, daha önceki bölümdeki $528$ adet $F_8$ çizgesini içermiyor ($136 + 528 + 956 = 1.620$).

**Çelişki var mı? YOK; ikisi de doğru.** Paralel not, $4$-kapılı bir bloğun YEREL olarak katı olabileceğini söylüyor. Ana ispat blok içinde iki-yol aramıyor: $4$ çıkışlı $M$'yi kabul ediyor, sonra etiket sırasını (ortanca kuralı, Lemma 1.5–1.6) kullanıp her evre sınıfını en çok $3$ elemana indiriyor. Geriye $c \le 6$ kalıyor; onu da renk sayımı ve [LM] 4.4 kapatıyor.

$Q_3 - 2e$ bunu gösteriyor. Aynı evreli kapı çiftleri $4$-çevrimin karşılıklı köşeleri, yani 4.4'ün dışladığı konumda. Aralarındaki yollar $2 \pmod 4$ olduğundan etiket farkı $0 \pmod 4$ olmalı; $c = 4$'te etiketler $0 \dots 3$ olduğu için bu olanaksız. Hesap: $8$ köşeli tek seyrek katı köprü tam olarak $Q_3 - 2e$ ($48$ çözüm, hepsinde farkı $0 \pmod 4$ olan bir çift var), yoğun etikette $0$.

Paralel notun "$4$ ve daha çok kapılı bloklar açık" satırı iki parçalı $B$ ve çift $c$ için Teorem 1 ile kapanıyor ([LM] doğruysa). İki parçalı olmayan $B$ için açık kalıyor.

## 6. En zayıf adımlar

1. Teorem 1: [LM] 4.4 (yalnız $c = 4$ son durumunda) ve 4.3 (Lemma 1.4). İspatları burada denetlenmedi, $n \le 12$'de sınandı.
2. Teorem 3 ve Sonuç 3.2: Lemma K'nın $K = 4$ satırı elle okunur bir ispat değil, sonlu program çıktısı (artık birden çok bağımsız yazımla aynı).
3. Önerme 4: $N = 6$ yokluğu program çıktısı.

## 7. Açık kalanlar

- BOŞLUK-1: $c$ çift, $B$'de tek uzunlukta çevrim var, tek kulak. (Teorem 3 yalnız iki kulak ve büyük $c$ için.)
- BOŞLUK-2a: $c$ tek, $B$ iki parçalı, bütün $G$-çevresel çevrimler $\equiv 2 \pmod 4$. $n \le 16$'da $2.289$ çift, tanıksız $0$.
- BOŞLUK-2b: $c$ tek, $B$ iki parçalı değil. $n \le 16$'da tanıksız $0$.
- İki kulak için: $\mu = 2$'de $c = 14 \dots 20$ (iki parçalı olmayan $B$); $\mu \ge 3$'te $c < 4\mu + 14$ aralığının tam sayım dışında kalanı.
- Tek çevrimli, $|Z|$ tek köprülerde $0$ ya da $c - 1$'i taşıyan büyük dalların dışlanması.
- [LM] ispatlarının denetimi, yenilik taraması ve insan uzman okuması yapılmadı.
