# Tek Çevresel Çevrim ve Ağaç Köprü (Teorem C / GAP-2)

**Hüküm:** $c \ge 5$ tek ve köprü $B = G - V(C)$ ağaçsa, $C$'den en çok iki ayrık kulakla boyu $\equiv 0 \pmod 4$ ve boyu $\equiv 2 \pmod 4$ olan, $e$'den geçen çevrimler vardır; $c \ge 19$ iki küçük sonlu soyut sayım $+$ elle ispat, $c \le 17$ tam tarama.

**Durum:** Çalışma notu (25 Aralık 2026; bağımsız denetimdeki küçük boşluk onarımı ve yazım düzeltmeleri metne işlenmiştir, bkz. `audit-odd-c-tree-bridge.md`). İnsan uzman hakemliği yapılmamıştır; yenilik iddiası yoktur.

## 0. Sonuç tablosu

| İfade | Durum |
|---|---|
| **Teorem C** (GAP-2): $c \ge 5$ tek, $B$ ağaç $\Rightarrow$ $C$'den en çok iki ayrık kulakla boyu $\equiv 0$ ve boyu $\equiv 2 \pmod 4$ olan, $e$'den geçen çevrimler var | **KANITLI** (bilgisayar destekli; §2–§6) |
| Lemma 1 (sayım: $\alpha \equiv \beta \equiv 2 \pmod 3$) | KANITLI (elle) |
| Lemma 2 (en çok bir aynı-sınıf kirazı) | KANITLI (elle) |
| Lemma 3 (en çok üç karma kiraz) | KANITLI (bilgisayar destekli: sonlu soyut sayım, bağımsız programlar) |
| Lemma 4 ($c \ge 19 \Rightarrow$ ardışık üç tek yapraklı kol) | KANITLI (elle; Lemma 2, 3'e dayanır) |
| Lemma 5 (büyük sınıf bir etiket aralığıdır) | KANITLI (bilgisayar destekli: sonlu soyut sayım, bağımsız programlar) |
| Lemma 6 ($0$ ve $L$ aynı küçük sınıfta, ara sınıf aralık $\Rightarrow$ çelişki) | KANITLI (elle; bilgisayarsız) |
| Küçük $c$: $c = 5..17$ tam tarama (bütün ağaçlar), iki kulak katısı yok | HESAP (bağımsız programlarla; denetimde $c = 19$ dahil) |
| Tek kulak yetmeyen etiketlemelerin $c = 5..13$ dökümü; her tek $c \ge 5$'te örnek ($TL_c$) | HESAP + elle, §7 |

İspatın iskeleti: karşı örnekte iki evre sınıfı $X, M$ vardır. Sayım ikisini de boş bırakmaz; kiraz sınırı (en çok $4$) uzun bir kol verir; kolun yanında soyut sistem $M$'yi etiket aralığının iki ucuna iter; sayım $M$'nin iki ucu da ($0$ ve $L$) içermesini zorlar; $0$–$L$ yolu boyunca kısa bir parite hesabı ağacı tırtıla, etiketleri $L - i$ sırasına indirir ve bu, mod 4 imkânsızdır. Yoğunluk Lemma 1, 2, 5 (aralık okuması) ve 6'da kullanılır; $c$'nin tekliği Lemma 1'de ($0, L \in M$ ve Lemma 2'de kullanılan $\bar X \neq \emptyset$) ve Lemma 6'nın son adımında kullanılır. (Çift $c$'de aynı koşulların çözümü gerçekten vardır: §6.)

## 1. Kurulum

$T' = G - E(C)$: yaprakları $u_0..u_L$ (etiket $0..L$, $L = c - 1$ çift), iç köşeleri derece $3$ olan ağaç; $d = T'$ uzaklığı. $(i, j)$ kulağı tektir, $D = d(i, j) - 2 - |i - j|$. İki kulak ayrıktır $\Longleftrightarrow$ $T'$-yolları ayrıktır. Boylar: tek kulak $c + 2 + D$; seri $c + 4 + D_1 + D_2$; çapraz ($i_1 < i_2 < j_1 < j_2$) $c + 4 + D_1 + D_2 + 2(j_1 - i_2)$ (`proof-even-c-tree-bridge.md` Lemma 1.1; ayrıca bağımsız programlar boyları formülsüz, köşe sayarak hesaplar).

**Karşı örnek varsayımı.** İki çift kalandan biri ($y$) en çok iki kulakla hiç çıkmasın. $\tau :\equiv y - c - 2 \pmod 4$ koy; $c$ tek $\Rightarrow \tau \in \{1, 3\}$. O zaman: (S1) $D \not\equiv \tau$; (S2) seri ayrık çiftte $D_1 + D_2 \not\equiv \tau + 2$; (S3) çapraz ayrık çiftte $D_1 + D_2 + 2(j_1 - i_2) \not\equiv \tau + 2$. Bu üçüne **$\text{kati}(\tau)$** diyoruz.

$\chi$: $T'$'nin 2-renklemesi; $a$ etiketinin sınıfı $\chi(a) + a \pmod 2$. $a, b$ aynı sınıfta $\Longleftrightarrow d(a, b) \equiv |a - b| \pmod 2 \Longleftrightarrow D$ çift.
- **(O1)** $a, b$ farklı sınıftaysa $d(a, b) \equiv |a - b| + \tau \pmod 4$. [$D$ tek, $D \not\equiv \tau \Rightarrow D \equiv \tau + 2$.]
- **(O2)** $x < y$ aynı sınıfta, $u < v$ farklı sınıfta, yolları ayrıksa: seri ($v < x$ ya da $y < u$): $d(x, y) \equiv y - x$; $u < x < v < y$: $d(x, y) \equiv y - x + 2(v - x)$; $x < u < y < v$: $d(x, y) \equiv y - x + 2(y - u)$; iç içe: koşul yok (mod 4).

**Yansıma.** $i \mapsto L - i$, $D$'leri ve çapraz terimi ($j_1 - i_2$) korur; $\text{kati}(\tau)$ korunur.

## 2. Sayım ve kirazlar

**Lemma 1.** $A, B$ iki sınıf; $\alpha = \#(A\text{'nın çift etiketleri}) - \#(A\text{'nın tekleri})$, $\beta$ aynısı $B$ için. $c$ tekken $\alpha \equiv \beta \equiv 2 \pmod 3$.
*İspat.* $T'$'nin kenarlarını iki renk sınıfından say: $c_0 + 3n_0 = c_1 + 3n_1$, yani renkli yaprak sayıları $c_0 \equiv c_1 \pmod 3$. $\chi = 0$ yaprakları $A$'nın çiftleri ile $B$'nin tekleridir; $c_0 - c_1 = \alpha - \beta \equiv 0$. $0..L$'de çiftler bir fazla: $\alpha + \beta = 1$. $2\alpha \equiv 1$, $\alpha \equiv 2 \pmod 3$. $\square$ Özellikle iki sınıf da boş değildir.

**Kiraz**: ortak komşulu iki yaprak $\{x < y\}$; $d = 2$, $g = y - x$. Karma: farklı sınıf ($g$ tek). Kiraz yolu tek köşedir, kirazın yapraklarını içermeyen her kulakla ayrıktır.

**Lemma 2.** Karşı örnekte en çok bir aynı-sınıf kirazı vardır.
*İspat.* $S = \{x < y\} \subset X$, $g$ çift. $a \in \bar X$: $d(a, x) = d(a, y)$ ve (O1) $\Rightarrow |a - x| \equiv |a - y| \pmod 4$: $a \notin [x, y]$ ise $g \equiv 0$; içerideyse $g \equiv 2(a - x)$.
(i) $g \equiv 2$. $\bar X \subset (x, y)$ ve $a - x$ tek. $x > 0$ olsaydı $0 \in X$; $a \in \bar X$ ile $(0, a)$ çifti $u < x < v < y$ türündedir: $2 \equiv g + 2(a - x)$, $a - x$ çift: çelişki. Yansıma ile $y = L$. Yani $S = \{0, L\}$ ve $\bar X$'nin bütün etiketleri tektir.
(ii) $g \equiv 0$, dolayısıyla $g \ge 4$. İçerideki $\bar X$ elemanlarında $a - x$ çift. (O2) seri: $S$'nin aynı yanında farklı sınıflı iki etiket olamaz. $u < x < v < y$, $u$ ve $v$ farklı sınıftaysa $v - x$ tek; $x < u < y < v$ farklı sınıftaysa $y - u$, yani $u - x$ tek. Demek $E = \{x + 2, x + 4, \dots, y - 2\} \neq \emptyset$ kümesi, $[x, y]$ dışındaki her etiketle aynı sınıftadır. Dış boş değilse $\text{dış} \cup E$ tek bir $Z$ sınıfındadır; $Z = X$ olsaydı $\bar X = \emptyset$ (Lemma 1'e aykırı); $Z = \bar X$ ve $X = \{x, y\} \cup \{x + 1, x + 3, \dots, y - 1\}$. Dış boşsa $S = \{0, L\}$, $\bar X \subset E$, $\bar X$'nin bütün etiketleri çifttir.

*Teklik.* $S \neq S'$ iki aynı-sınıf kirazı (ayrık kümelerdir). Biri $\{0, L\}$ ise ötekinin, $S' = \{x' < y'\}$, dışı boş değildir ve kendi sınıfı $x'$ ile $x' + 1$'i içerir. $S$'nin sınıfı $X$; $\bar X$ tek pariteli olduğundan $S' \subset X$; $S'$ için $\bar X \supseteq \text{dış} \ni 0$; ama $0 \in S \subset X$: çelişki. İkisi de "dışı boş olmayan" türdense: aynı sınıfta olamazlar (sınıfın en küçüğü $x = x'$, en büyüğü $y = y'$ olurdu). $S \subset X, S' \subset \bar X$ ise $X \subset [x, y], \bar X \subset [x', y']$; $0 \in X$ diyelim, $x = 0, 1 \in X, 2 \in E \subset \bar X$ ($g \ge 4$), o hâlde $x' = \min \bar X = 2$ ve $3 = x' + 1 \in \bar X$; ama $3 = x + 3 \le y - 1$ tek kaymadır, $3 \in X$: çelişki. $\square$

**Lemma 3 (bilgisayar destekli).** Karşı örnekte en çok üç karma kiraz vardır.
*İspat.* $p_1, \dots, p_4$ dört karma kirazın ebeveynleri, $\{a_k, b_k\}$ yaprakları, $r_{kl} = d(p_k, p_l)$. Şu kulaklar yalnız kirazlara bakılarak yazılır: kiraz kulağı ($D = -|a_k - b_k|$) ve $k \neq l$ kirazlarının birer yaprağı arasındaki kulak ($D = r_{kl} - |\text{fark}|$). Farklı kirazların kulakları ayrıktır; $k$–$l$ kulağı $m \notin \{k, l\}$ kirazınınkinden ayrıktır ($p_m$, $B$'nin yaprağıdır). Bunlara (S1)–(S3) uygulanınca koşullar yalnız sekiz etiketin sırasına, mod 4 kalanlarına ve $r_{kl} \bmod 4$'e bağlıdır: sonlu sistem. Sayım: $K = 1, 2, 3, 4$ kiraz için $1, 14, 12, \mathbf{0}$ yapı ($\tau = 1$ ve $3$ ayrı ayrı); ağaç paritesi süzgeciyle $1, 14, 4, 0$ (sınıf adı takası çarpanı $2$ ile $2, 28, 8, 0$; bağımsız programlar uyuşur). $\square$

**Lemma 4.** $c \ge 19$ olan karşı örnekte $T'$'nin ardışık $s_1, s_2, s_3$ iç köşeleri vardır; her $s_i$'nin tam bir yaprak komşusu $\ell_i$ vardır. Bu kolun iki yanında birer kiraz vardır ve en az biri karmadır.
*İspat.* $B = T' - \text{yapraklar}$ ağacının yaprakları kiraz ebeveynleridir: $K \le 3 + 1 = 4$ tane. $B$'nin derece-2 köşelerinin $T'$'de tam bir yaprağı, derece-3 köşelerinin yaprağı yoktur. $c = 2K + (\text{derece-2 köşe sayısı})$. Derece-2 köşeler, dallanma ağacının en çok $2K - 3 \le 5$ kenarına dağılır ($K = 2$'de $1$). Her kenarda en çok $2$ olsaydı $c \le 8 + 10 = 18$. Kolun dışındaki iki bileşenin her birinde $s_1$ ($s_3$) komşusu bir iç köşedir, bileşen en az iki yaprak, dolayısıyla bir kiraz içerir. En çok biri aynı-sınıf kirazıdır (Lemma 2). $\square$

Karma kirazın olduğu yana "sol" de; sol kiraz $\{p, q\}$, sağ kiraz $\{r, s\}$.

## 3. Lemma 5: aralık yapısı (bilgisayar destekli)

**Lemma 5.** $c \ge 19$ olan karşı örnekte $\ell_2$ ve $\ell_3$ aynı sınıftadır ($X$) ve $X$ bir etiket aralığıdır: $x_1 < z < x_2$, $x_1, x_2 \in X \Rightarrow z \in X$.

*İspat.* Taban: yaprakları $p, q, \ell_1, \ell_2, \ell_3, r, s$ olan alt ağaç. $\text{kati}(\tau)$'nin yapraklarının hepsi bir alt kümede olan kulaklara bakan kısmı, yalnız (a) alt kümenin etiket sırasına, (b) etiketlerin mod 4 kalanlarına, (c) alt kümenin gerdiği (derece-2 köşeleri bastırılmış) ağacın biçimine ve kenar uzunluklarının mod 4 kalanlarına bağlıdır. (Ayrıklık (c)'den okunur: kübik ağaçta kesişen iki yolun ortak bir köşesinde bu yolların kullandığı üç kenar vardır ya da ortak parça bir dallanma köşesinde biter; yani ortak bir dallanma köşesi vardır.)

Bu yüzden bütün olası yapılar sonludur ve bir yaprak ekleyerek (bölünecek kenar, bölme yeri mod 4, asma boyu $h$, etiketin sırası ve kalanı) hepsi üretilir. Asma boyu için $h \in \{1, 2\}$ yeterlidir: eklenen $y$ yaprağının asma boyunu $2$ artırıp $y$'nin etiketini de sıra bozulmadan $2 \pmod 4$ kaydırırsak (araya 4'ün katları açılarak sıra daima korunur), $y$'yi içeren her çiftte $d$ ve $|\text{etiket farkı}|$ $2 \pmod 4$ değişir, $D$ değişmez; çapraz terim $2(j_1 - i_2)$ en çok 4'ün katı kadar değişir; $d$'nin ve etiketin paritesi aynı kaldığından sınıflar ve topoloji aynı kalır. İkinci yaprak birincinin asma kenarına takılıyorsa bu $2$ birimlik fark kenarın $y$ tarafındaki parçasına konur ve aynı eşleme geçer. (Programların kiraz ve kol yapraklarının kenarları ile $s_i s_{i+1}$ kenarlarını da bölmesi, $T'$'de gerçekleşebilecek uzantıların bir üst kümesini tarar; bu üst kümede aykırı sözcük çıkmaması sonucu zayıflatmaz. Ayrıca bağımsız denetimde $h \in \{1, 2, 3, 4\}$ indirgemesiz taramayla da doğrulanmıştır.)

Sayım (sınıf adı ve yansımaya kadar; iki bağımsız program ve denetimdeki üçüncü program aynı sayıları verir):
- Taban (sol kiraz karma, sağ kiraz herhangi): $193$ yapı. Hepsinde $\ell_2, \ell_3$ aynı sınıfta ve bu sınıf çoğunlukta; öteki sınıf $M$'nin etiketleri sırada en baş/en sondadır (sözcük $M \dots M X \dots X M \dots M$).
- Tabana herhangi bir yaprak eklenince: $21.036$ yapı ($5.787$ yalnız $M$ eklenen), hepsinin sözcüğü $M^* X^* M^*$.
- Tabana önce bir $M$, sonra bir $X$ yaprağı eklenince: $474.169$ yapı ($\tau = 1$ ve $\tau = 3$ için aynı), hiçbirinde $M^* X^* M^*$ dışı sözcük yoktur.

$z \in M$, $x_1 < z < x_2$ olsun. $\ell_2 < z$ ise $(\ell_2, z, x_2)$, $\ell_2 > z$ ise $(x_1, z, \ell_2)$ kötü üçlüdür; tabanın dışında en çok bir $M$ ($z$) ve bir $X$ yaprağı kullanır. $\text{Taban} \cup \{z, x\}$ yukarıdaki üç sayımdan birindedir ve sözcüğü $M^* X^* M^*$ değildir: çelişki. $\square$

**Sonuç 5.1.** $c \ge 19$ olan karşı örnekte $0, L \in M$ ve $X = [p, q]$ aralığıdır ($0 < p, q < L$).
*İspat.* $X$ bir aralık olduğundan $\alpha_X \in \{-1, 0, 1\}$; Lemma 1: $\alpha_X \equiv 2$, yani $-1$: aralık tek etiketle başlar ve biter. $0$ ve $L$ çifttir. $\square$

## 4. Lemma 6: son çelişki (elle)

**Lemma 6.** $L \ge 8$ çift olsun. $T'$ yoğun etiketli, $\text{kati}(\tau)$, $\tau$ tek; $X = [p, q]$ aralığı bir sınıf, $0$ ve $L$ öteki sınıfta ($M$); $s_2 s_3$ komşu iç köşeler ve $\ell_2, \ell_3 \in X$ sırasıyla onların yaprakları olsun. Bu olanaksızdır.

*İspat.* $P_0$: $T'$'de $0$–$L$ yolu, iç köşeleri $0$'dan başlayarak $v_1, \dots, v_N$; $H_i$: $v_i$'den asılı alt ağaç. $H_i$'deki bir $a$ yaprağı için $i(a) = i$ ve $h(a) = d(a, v_i) \ge 1$.

*Adım 1 ($X$'in derinlik paritesi).* $x \in X$ için (O1): $d(0, x) \equiv x + \tau$, $d(x, L) \equiv L - x + \tau$. Toplamları $- d(0, L) = 2h(x) \equiv L + 2\tau - d(0, L)$: $h(x)$'in paritesi bütün $X$'te aynıdır. $s_2, s_3$ ikisi de $P_0$ dışındaysa $\ell_2, \ell_3$ aynı $H_i$'dedir ve derinlikleri $1$ farklıdır: çelişki. $s_2 \in P_0, s_3 \notin P_0$ (ya da tersi) ise $P_0$ $s_2$'den $\ell_2$'ye giderdi, $\ell_2$ bir uç olurdu; ama $0, L \in M$. Demek ikisi de $P_0$'dadır; $\ell_2, \ell_3$ ardışık iki indisin ($a, a + 1$) tek yapraklarıdır, $h = 1$. Sonuç: her $x \in X$ için $h(x)$ tek ve
$$(1) \quad x \equiv i(x) + h(x) - \tau \pmod 4; \quad \text{özellikle } x \equiv i(x) \pmod 2.$$

*Adım 2 (alt $M$ yaprakları).* $m \in M$, $0 < m < p$, $g = i(m)$, $h_m = h(m)$. $x \in X$, $i(x) < g$ ise (O1) ve (1): $g - i(x) + h(x) + h_m \equiv x - m + \tau \equiv i(x) + h(x) - m$, yani $2i(x) \equiv g + h_m + m \pmod 4$: böyle $x$'lerin $i(x)$'leri aynı paritededir. $\ell_2$ ve $\ell_3$'ün indisleri ardışık olduğundan ikisi birden $g$'nin solunda olamaz; $H_a, H_{a+1}$ birer $X$ yaprağıdır, $g \notin \{a, a + 1\}$. Demek $g < a$. Bir $w \in \{\ell_2, \ell_3\}$ ile (O1): $i(w) - g + h(w) + h_m \equiv w - m + \tau \equiv i(w) + h(w) - m$, yani
$$(2) \quad h_m \equiv g - m \pmod 4.$$
Yansımayla (etiket ve yol birlikte ters çevrilir) üst $M$ yaprakları ($q < m < L$) için $i(m) > a + 1$ ve simetrik (2) geçerlidir. Bir $H_j$'de hem alt hem üst $M$ yaprağı bulunamaz.

*Adım 3 (her $H_j$ tek yapraktır).* $H_j$'nin iki yaprağı $k, k'$ için $\lambda$, yollarının $v_j$'ye en yakın köşesinin derinliği ($\ge 1$); $d(k, k') = h + h' - 2\lambda$. Her durumda $\lambda$'nın çift olduğunu gösteriyoruz.
- *(XX)* $x < y \in X$. (1): $y - x \equiv h(y) - h(x)$, çift. $w = x + 1 \in X$ ($X$ aralık) ve $x < w < y$; (1) ile $i(w) \not\equiv j \pmod 2$, $i(w) \neq j$. $i(w) < j$ ise $(0, w)$ yolu $H_j$'den ayrıktır, $0 < x < w < y$: (O2) $d(x, y) \equiv y - x + 2(w - x) = y - x + 2$. $i(w) > j$ ise $(w, L)$ yolu ayrıktır, $x < w < y < L$: $d(x, y) \equiv y - x + 2(y - w) \equiv y - x + 2$. İkisinde de $h(x) + h(y) - 2\lambda \equiv h(y) - h(x) + 2$, $2\lambda \equiv 2h(x) - 2 \equiv 0$.
- *(MX)* $m$ alt $M$, $x \in X$. (O1), (1), (2): $h_m + h(x) - 2\lambda \equiv x - m + \tau \equiv j + h(x) - m \equiv h_m + h(x)$, $2\lambda \equiv 0$. Üst $M$: yansıma.
- *(MM)* $m < m'$ iki alt $M$. $w = \ell_2$: $i(w) > j$ (Adım 2), $(w, L)$ yolu $H_j$'den ayrık ve $m < m' < w < L$: (O2) seri, $d(m, m') \equiv m' - m \equiv h_m - h_{m'}$ ((2) ile). $h_m + h_{m'} - 2\lambda \equiv h_m - h_{m'}$, $2\lambda \equiv 2h_{m'}$. Ayrıca $(0, m)$ aynı-sınıf çifti ile $(w, L)$: $0 < m < w < L$ seri, yollar ayrık: $g + h_m \equiv m \pmod 4$, (2) ile $2g \equiv 2m$, $h_m \equiv g - m$ çift. Aynısı $m'$ için: $h_{m'}$ çift, $\lambda$ çift. İki üst $M$: yansıma.

$H_j$'nin birden çok yaprağı varsa kökü (derinlik $1$) iki dallıdır ve iki dalından birer yaprak $\lambda = 1$ verir: çelişki. Demek her $H_j$ tek yapraktır, $h = 1$.

*Adım 4 ($M = \{0, L\}$).* Alt bir $m$ olsaydı $h_m = 1$ tek olurdu; oysa (MM)'nin ikinci hesabı (tek bir $m$ için de geçerlidir) $h_m$'nin çift olduğunu söyler. Çelişki; üst için yansıma. Demek $M = \{0, L\}$, $X = [1, L - 1]$, $N = L - 1 \ge 7$ ve $v_i$'nin yaprağı $x_i$ için
$$(3) \quad x_i \equiv i + 1 - \tau \pmod 4, \quad x_i \equiv i \pmod 2, \quad d(x_i, x_j) = |i - j| + 2.$$

*Adım 5 (sıra).* İddia: $i < j, i \equiv j \pmod 2 \Rightarrow x_i > x_j$. Önce, $i < j$ için (3): $x_i < x_j$ ise $d(x_i, x_j) \equiv (x_j - x_i) + 2$; $x_i > x_j$ ve $i \equiv j \pmod 2$ ise $d(x_i, x_j) = j - i + 2 \equiv (x_i - x_j) + 2$ (çünkü $2(j - i) \equiv 0$). Yani aynı pariteli her indis çiftinde
$$(4) \quad d(x_i, x_j) \equiv |x_i - x_j| + 2 \pmod 4.$$
$i < j$ aynı pariteli, $x = x_i < y = x_j$ olsun; $k$ aynı paritede üçüncü bir indis, $z = x_k$ ($z \equiv x \equiv y \pmod 2$; $N \ge 7 \ge 6$ olduğundan $k$ vardır).
- $k < i$: $(0, z)$ yolu $x$–$y$ yolundan ayrıktır. $z < x$ seri ve $x < z < y$ çapraz ($2(z - x) \equiv 0$) durumlarında (O2) $d(x, y) \equiv y - x$ der, (4)'e aykırı. $z > y$ ise $x$–$z$ çiftine (indisler $k < i$) yolu ayrık olan $(y, L)$ ile bak: $x < y < z < L$, $d(x, z) \equiv z - x + 2(z - y) \equiv z - x$, (4)'e aykırı.
- $k > j$: yansıma ile aynı.
- $i < k < j$: $z > x$ ise $(i, k)$ çifti $x < z$ ve üçüncü indis $j > k$ ile "$k > j$" durumuna girer: çelişki. $z < x$ ise $z < y$, $(k, j)$ çifti ve üçüncü indis $i < k$ ile "$k < i$" durumu: çelişki. İddia kanıtlandı.

*Adım 6.* $[1, L - 1]$'in tek etiketleri tek indislere, çiftleri çift indislere gider (3) ve her paritede azalan sıradadır (Adım 5); $L$ çift olduğundan tek etiketler $1..L - 1$, tek indisler $1..L - 1$; çift etiketler $2..L - 2$, çift indisler $2..L - 2$. Demek $x_i = L - i$. (3): $L - i \equiv i + 1 - \tau$, $2i \equiv L - 1 + \tau \pmod 4$ her $i$ için; $i = 1$ ve $i = 2$ çelişir. $\square$

## 5. Teorem C

**Teorem C.** $G$ 3-bağlantılı kübik çizge, $e \in E(G)$, $C$ $e$'den geçen çevresel çevrim, $c = |C| \ge 5$ tek ve $G - V(C)$ ağaç olsun ($n = 2c - 2$). $C$'den en çok iki ayrık kulakla (tek, seri ya da çapraz) $e$'den geçen, boyu $\equiv 0 \pmod 4$ olan ve boyu $\equiv 2 \pmod 4$ olan çevrimler elde edilir.
*İspat.* Karşı örnek $\text{kati}(\tau)$, $\tau \in \{1, 3\}$ sağlar (§1). $c \ge 19$: Lemma 4, Lemma 5, Sonuç 5.1 ve Lemma 6 çelişir. $c \le 17$: tam tarama (§6), bütün ağaçlarda, $c = 5, 7, \dots, 17$'de $\text{kati}(\tau)$ etiketlemesi bulmaz. $\square$

($c = 3$: $G = K_4$; $e$'den geçen çevrimler $3, 3, 4, 4$: $2 \pmod 4$ yok; dışlama gereklidir.) Teorem A ($c$ çift, `proof-even-c-tree-bridge.md`) ile: **$B$ ağaçsa ve $G \neq K_4$ ise (PE2) her $c$ için doğrudur.**

## 6. Küçük $c$: tam tarama (HESAP)

Etiketleme sayıları otomorfizmler bölünmeden verilmiştir (bağımsız denetim `audit-odd-c-tree-bridge.md` bütün tabloyu ve ek olarak $c = 19$'daki $5.098$ ağacı da bağımsız programla doğrulamıştır).

| $c$ ($n$) | Ağaç sayısı | Tek kulakla $0 \pmod 4$ yok | Tek kulakla $2 \pmod 4$ yok | İki kulakla biri yok |
|---|---|---|---|---|
| 5 (8) | 1 | 8 | 0 | 0 |
| 7 (12) | 2 | 32 | 64 | 0 |
| 9 (16) | 6 | 112 | 0 | 0 |
| 11 (20) | 18 | 1.168 | 20.960 | 0 |
| **13 (24)** | 66 | 25.624 | 0 | **0** |
| 15 (28) | 265 | – | – | 0 |
| 17 (32) | 1.132 | – | – | 0 |

Bu tarama bütün ağaçları kapsadığından $c \le 17$ kısmı Lemma 2 ve 3'e bağlı değildir. $n = 24$'ün ağaç köprülü dilimi ($c = 13$) iki kulakla istisnasızdır; tek kulak $25.624$ etiketlemede yetmez.

**Lemma 6'nın yan sınaması (çift $c$).** İki sınıf da boş olmayan $\text{kati}(\tau)$ etiketlemeleri: $c = 8, 12, 16$ için $\tau = 1$'de $8$'er etiketleme (tek yörünge), $\tau = 3$'te $0$; $c = 10, 14$ için $\tau = 3$'te $8$ (tek yörünge), $\tau = 1$'de $0$. Hepsinde $M = \{0, L\}$ ve ağaç tırtıldır; etiketler omurga boyunca ikişer takaslı merdivendir (ör. $c = 10$'da $7, 8, 5, 6, 3, 4, 1, 2$). Adım 1–5'in öngördüğü tam budur: her paritede azalan. Bu takaslı eşleşme $|X| = c - 2$'nin çift olmasını ister; $c$ tekken Adım 6'nın çelişkisi budur.

## 7. Tek kulağın yetmediği etiketlemeler

- Yörünge ($T'$ otomorfizmine kadar) sayıları: $c = 5: 1$; $c = 7: 8 + 2 = 10$; $c = 9: 12$; $c = 11: 1.297 + 86 = 1.383$; $c = 13: 1.088$ (yansıma ayrıca bölünmedi).
- **Sonsuz aile (KANITLI, elle): her tek $c \ge 5$.** $TL_c$ ("üçgen kapaklı merdiven"): omurga $v_1 \dots v_{L-1}$, $v_i$'nin yaprağı $i$, ayrıca $v_1$'e $0$, $v_{L-1}$'e $L$. $1 \le i < j \le L - 1$: $d = j - i + 2$, $D = 0$. $(0, i)$: $d = i + 1$, $D = -1$. $(i, L)$: $d = L - i + 1$, $D = -1$. $(0, L)$: $d = L$, $D = -2$. Tek $D$ yalnız $-1$: tek kulaklı çift boy yalnız $c + 1$. İki kulak: $(0, 1)$ [$D = -1$] ile $(2, 3)$ [$D = 0$] seri ve ayrık: $c + 3$. Yani her tek $c \ge 5$'te tek kulak yetmeyen ağaç köprü vardır; Teorem C'deki "iki" keskindir. ($c = 5..41$ doğrudan hesapla da sınanmıştır.)

## 8. Açık kalan güçlendirmeler

- Hedefin içinde açık alt durum kalmamıştır.
- Lemma 3 ve Lemma 5'in sonlu sayımlarının bu ispat içindeki hâli program çıktısına dayanır (elle okunur veya Lean doğrulamalı değildir).
- "Tam 2 fark" biçimi (PE2★) burada ele alınmamıştır; yalnız mod 4 verilir.
- Tek kulağın yetmediği etiketlemelerin tam sınıflaması yoktur; yalnız $c \le 13$ dökümü ve $TL_c$ ailesi vardır.
- $c$ tek ve $B$ çevrimli durumu bu dosyanın kapsamı dışındadır (bkz. `proof-odd-c-bridge-with-cycle.md`).
