# Çift Çevresel Çevrim, Ağaç Köprü ve İki Kulak (Teorem A ve Lemma K)

**Durum:** Çalışma notu (24–25 Aralık 2026). İnsan uzman hakemliği yapılmamıştır; yenilik iddiası yoktur. Bilgisayar destekli adımlar ve bağımsız denetim kapsamı aşağıda açıkça belirtilmiştir.

**Özet.** Ana başlangıç sorusu olan *(PE-çift)* ("her çift çevresel $C$ çevrimi ve her $e \in E(C)$ için $D(R) \equiv 0 \pmod 4$ olan tek kulak vardır") **YANLIŞTIR**: $18$ köşeli, köprüsü ağaç olan bir karşı örnek vardır ($c = 10$; $n \le 18$ tam sayımında tek istisna). Üstelik istisna tek değildir: **Önerme 2.1** ile her $m \equiv 0 \pmod 4$ için $n = 4m + 2$ köşeli ($18, 34, 50, \dots$) açık bir karşı örnek ailesi $F_m$ vardır (elle, durum durum; $m \le 40$ hesapla doğrulanmıştır); yani tek kulak sonsuz sıklıkta yetmez. Bu nedenle hedef "en çok iki ayrık kulak", **(PE2)** olarak güncellenmiştir.

Bu dosyada kanıtlanan ana sonuç (bilgisayar destekli, her lemma yazılı): **Teorem A** — $C$ çift çevresel çevrim ve $G - V(C)$ ağaç ise, bütün $c$ değerleri için, $C$'den en çok iki ayrık kulakla uzunluğu $\equiv c + 2 \pmod 4$ olan çift bir çevrim elde edilir; yani böyle bir $C$'nin her kenarında $K1 \wedge K2$ doğrudur ((PE2)'nin "çift $C$, ağaç köprü" durumu tam kapanmıştır). Araçlar: tek kulak katılığının yapı lemması (karma kiraz sayısı $K \ge c/2 - 3$; elle) ve "soyut kiraz sistemi" (iki kulak katılığında $K \le 3$; bağımsız programlarla tam sayım), ayrıca her köprü için geçerli **Lemma K** (çift $C$'de dört "tek kiraz köşesi" varsa iki kulak tanığı vardır).

Etiketler: **KANITLI** (tam ispat aşağıda) · **HESAP** (bilgisayar sayımı) · **TASLAK-KANIT** (yazıldı ama hesapla sınanamadı) · **[GAP-n]** (açık adım).

## 0. Döküm: hangi ifade ne durumda

| İfade | Durum | Yer |
|---|---|---|
| (PE-çift) her çift çevresel $(C, e)$ için $D \equiv 0$ tek kulağı | **YANLIŞ** ($n = 18$, $c = 10$, köprü ağaç) | §2 |
| Önerme 2.1: $F_m$ ailesi ($m \equiv 0 \pmod 4$; $n = 18, 34, 50, \dots$) (PE-çift)'e karşı örnektir | **KANITLI** (elle; $m \le 40$ HESAP) | §2 |
| (PE-çift′) "tek istisna $18$ köşeli örnek" | $n \le 20$'de doğru (HESAP); genelde **YANLIŞ** ($n = 34$: üç etiketleme yörüngesi) | §2, §6 |
| Teorem A: $C$ çift, köprü ağaç $\Rightarrow$ en çok iki kulakla tanık (her $c$) | **KANITLI** (bilgisayar destekli; `audit-even-c-tree-bridge.md` ile denetlendi) | §3–§5 |
| Lemma K: çift $C$, herhangi köprü, $4$ tek kiraz köşesi $\Rightarrow$ iki kulak tanığı | **KANITLI** (bilgisayar destekli; denetlendi) | §4 |
| Önerme 8.1: $B$ tek bir çevrim, $c$ çift $\Rightarrow$ tek kulak tanığı | **KANITLI** (elle) | §8 |
| Tek kulak katı ağaç etiketlemeleri ($\tau = 0$): $c \le 18$'de yalnız $c = 3, 10, 18$ | $c \le 24$ HESAP; tam sınıflama [GAP-3] | §6, §11 |
| $C$ tek, köprü ağaç $\Rightarrow$ iki kulak tanığı ([GAP-2]) | **KANITLI** (ayrıca bkz. `proof-odd-c-tree-bridge.md` ve §7 tarihli ek) | §7 |
| Köprüde çevrim $\Rightarrow$ tek kulak tanığı (PE-çevrimli, [GAP-1]) | Kısmen kapalı (`proof-bipartite-bridge-with-cycle-and-theorem-3.md`, `proof-odd-c-bridge-with-cycle.md`); genel hâl AÇIK | §8 |
| (PE2★) her çevresel $(C, e)$: $\le 2$ kulakla TAM 2 farklı iki çift çevrim | $n \le 18$ HESAP; ispat yok [GAP-4] | §9 |
| Tek kulakla hiçbir çevresel çevrimi tanıklı olmayan kenarlar $= TL_c$ ailesi ($n = 4k$) | $n \le 20$ HESAP + aile için elle doğrulama | §9 |
| (Q) ve Lemma Q-Parite: $e = xy$ üçgende değil, $x$ $e$'siz $4$-çevrimdeyse $K1^\star(e)$ | **KANITLI** (tarihli ek, 25 Aralık 2026; $n \le 20$ HESAP) | §13 |

*Not (tarihli ekler, 25 Aralık 2026):* §7 ve §10'daki `[GAP-2]` kapanış notu ile §13'teki `(Q)` / `Lemma Q-Parite` bölümü, ana Teorem A denetiminden (`audit-even-c-tree-bridge.md`) sonra eklenmiştir; `audit-even-c-tree-bridge.md` yalnızca §1–§5'i kapsar.

## 1. Kurulum, uzunluk formülleri, katılık koşulları

$G$ 3-bağlantılı kübik çizge, $e = st \in E(G)$, $C$ $e$'den geçen çevresel çevrim (kirişsiz, $G - V(C)$ bağlantılı), $c = |C|$, $P = C - e = u_0 \dots u_L$ ($L = c - 1$, $u_0 = s$, $u_L = t$), $B = G - V(C)$ ("köprü"), $b_i = u_i$'nin $B$'deki tek komşusu olsun.

**Kulak** $(i, j, R)$: $i < j$ ve $R$, $B$ içinde $b_i$–$b_j$ yolu ($b_i = b_j$ ise $R$ tek köşe, $|R| = 0$); $D(R) := |R| - (j - i)$. İki kulak **ayrık**: $R_1$ ve $R_2$ köşe-ayrık. **Seri**: $j_1 < i_2$. **Çapraz**: $i_1 < i_2 < j_1 < j_2$.

**Lemma 1.1 (uzunluklar; KANITLI).** (a) Tek kulak: $e \cup P[0, i] \cup u_i b_i R b_j u_j \cup P[j, L]$ bir çevrimdir, uzunluğu $c + 2 + D$. (b) Ayrık seri iki kulak: uzunluk $c + 4 + D_1 + D_2$. (c) Ayrık çapraz iki kulak: $e$, $P[0, i_1]$, kulak 1, $P$'nin $u_{j_1}$'den $u_{i_2}$'ye geri yürünmesi, kulak 2, $P[j_2, L]$ bir çevrimdir; uzunluğu $c + 4 + D_1 + D_2 + 2(j_1 - i_2)$.

*İspat.* Sayım: (a) $1 + i + (|R| + 2) + (L - j)$. (b) aynı, iki kez. (c) $1 + i_1 + (|R_1| + 2) + (j_1 - i_2) + (|R_2| + 2) + (L - j_2) = c + 4 + |R_1| + |R_2| + i_1 + j_1 - i_2 - j_2 = c + 4 + D_1 + D_2 + 2(j_1 - i_2)$. Köşeler farklıdır: $P$ parçaları $[0, i_1], [i_2, j_1], [j_2, L]$ ayrık, $R$'ler ayrıktır. İç içe ($i_1 < i_2 < j_2 < j_1$) iki kulak aynı çevrimde kullanılamaz. $\square$
*(HESAP: $6.569$ açık çevrim kurulumu, yoğun ve seyrek etiketlerle; hepsi formülle uyumludur.)*

**Katılık.** "$e$ katı": $e$'den geçen bütün çift çevrimler mod 4'te aynı $r$ kalanındadır (daha zayıf ve doğrudan biçim: $C$'den en çok iki ayrık kulakla $r + 2 \pmod 4$ kalanında çift çevrim çıkmaz). $\tau := r - c \pmod 4$. Lemma 1.1'den:
- **(S1)** her kulak için $D \not\equiv \tau$;
- **(S2)** ayrık seri çift için $D_1 + D_2 \not\equiv \tau + 2$;
- **(S3)** ayrık çapraz çift için $D_1 + D_2 + 2(j_1 - i_2) \not\equiv \tau + 2$ (hepsi mod 4).

"$\text{Katı}_2(\tau)$": $\text{(S1)} \wedge \text{(S2)} \wedge \text{(S3)}$. "S1-katı": yalnız (S1).
- $c$ çiftse $C$'nin kendisi çifttir, $r \equiv c$, **$\tau = 0$**; tanık $=$ uzunluğu $\equiv c + 2 \pmod 4$ olan çift çevrim: $D \equiv 0$ tek kulağı, ya da $D_1 + D_2 \equiv 2$ seri çifti, ya da $D_1 + D_2 + 2(j_1 - i_2) \equiv 2$ çapraz çifti.
- $c$ tekse $\tau \in \{1, 3\}$; tanık $=$ farklı kalanda iki çift çevrim; tek kulakla: $D$ kümesi mod 4'te $1$ ve $3$'ü birlikte içerir.

**Ağaç modeli.** $B$ ağaçsa $T' := G - E(C)$ bir ağaçtır; yaprakları $u_0, \dots, u_L$, iç köşeleri ($B$'nin köşeleri) derece 3; $|B| = c - 2$, $n = 2c - 2$. Yaprakları etiketleriyle ($0..L$) gösteririz; $d = T'$ uzaklığı. $(i, j)$ kulağı tektir: $D_{ij} = d(i, j) - 2 - (j - i)$; iki kulak ayrıktır $\Longleftrightarrow$ $T'$ yolları köşe-ayrıktır. **Kiraz**: ortak komşulu iki yaprak ($B$'nin iki tutunmalı yaprağı $p$; kulak $R = \{p\}$, $D = -g$, $g =$ etiket farkı). **Seyrek model** (yalnız sınama ve ifade genelliği için): etiketler farklı tam sayılar; §3–§4 lemmaları etiketlerin ardışık olmasını kullanmaz.

## 2. (PE-çift) YANLIŞ: 18 köşeli karşı örnek ve sonsuz $F_m$ ailesi

- `graph6`: `Qs?G@DI@?g?GO@?aCAG_?A?c?SO`; `nauty` kanonik biçimi `Qs?GGO@?_G@?OHCBAI@D?GC@?GG`.
- $C = u_0 \dots u_9$, $e = u_0 u_9$; köprü 8 köşeli ağaç $T$: merkez kenarı $z z'$; $z' \sim a, q_1$; $a \sim u_0, p_1$; $p_1 \sim u_3, u_8$; $q_1 \sim u_4, u_7$; $z \sim a', q_2$; $a' \sim u_9, p_2$; $p_2 \sim u_1, u_6$; $q_2 \sim u_2, u_5$. Kirazlar $\{3, 8\}, \{4, 7\}, \{2, 5\}, \{1, 6\}$; tek yapraklar $0$ ve $9$. Evre sınıfları (§3): $\{0, 3, 4, 5, 6, 9\}$ ve $\{1, 2, 7, 8\}$.
- Bütün tek kulakların $D$ değerleri: $\{-7, -6, -5, -3, -2, -1, 1, 2, 3\}$; mod 4: $\{1, 2, 3\}$. **$D \equiv 0$ kulağı yoktur.** Tek kulaklı çift çevrim uzunlukları $\{6, 10, 14\}$ (hepsi $\equiv 2 \pmod 4$).
- İki kulakla tanık **vardır**: seri kulaklar $(0, 1)$ [$D = 3$] ve $(3, 8)$ [kiraz, $D = -5$]: uzunluk $10 + 4 + 3 - 5 = 12$; $C$ ile birlikte $10$ ve $12$ (fark tam 2). En çok iki kulakla çift uzunluklar $\{6, 10, 12, 14, 16, 18\} =$ $e$'den geçen bütün çift çevrim uzunlukları (kaba kuvvet). Yani $K1^\star$ bu kenarda doğrudur.
- Denetimler: (1) Geri izleme: $c = 10$'da $11$ ağaçtan birinde $32$ katı etiketleme vardır; ağacın otomorfizm grubu $32$ elemanlıdır ve etiketlemelere serbest etkir: otomorfizme kadar tek yapıdır. (2) Çizge kurulup 3-bağlantılı ve kübik olduğu, bütün kulak yolları ve $e$'den geçen bütün çevrimler kaba kuvvetle doğrulandı. (3) Çizgede $328$ $(e, \text{çift çevresel } C)$ çiftinin $1$'i tanıksızdır. (4) $n = 18$ tam sayımı: $4.066.100$ çift $(C, e)$ içinde $D \equiv 0$ kulağı olmayan tam $1$ çift vardır.
- Not: $i \mapsto 9 - i$ yansıması ağacın iki yarısını değiştirir; örnek, aşağıdaki ailenin $m = 4$ üyesidir.

**Önerme 2.1 (sonsuz karşı örnek ailesi; KANITLI, elle).** $m \ge 4$, $m \equiv 0 \pmod 4$, $L = 2m + 1$ olsun. $F_m$: omurga yolu $s_1 \dots s_m$; her $s_t$'ye bir kiraz ebeveyni $p_t$; $p_t$'nin yaprak etiketleri $1 \le t \le m - 2$ için $\{t + 2, L - t\}$, $t = m - 1$ için $\{2, m + 1\}$, $t = m$ için $\{1, m + 2\}$; ayrıca $s_1$'e tek yaprak $0$, $s_m$'ye tek yaprak $L$. $G_m := F_m +$ yapraklardan etiket sırasıyla geçen $C$ çevrimi ($c = 2m + 2 \equiv 2 \pmod 8$, $n = 4m + 2$), $e = u_0 u_L$. O zaman $G_m$ kübik ve 3-bağlantılıdır, $C$ çift çevresel çevrimdir, köprü ağaçtır ve **hiçbir tek kulakta $D \equiv 0 \pmod 4$ değildir**. ($m = 4$: §2 örneği; $m = 8$: $n = 34$.)

*İspat.* Uzaklıklar: aynı kiraz $2$; $s_t \neq s_u$ kirazlarının yaprakları $|t - u| + 4$; $0$ ile $s_t$ kirazı $t + 2$; $L$ ile $s_t$ kirazı $m - t + 3$; $d(0, L) = m + 1$. $D = d - 2 - |\text{etiket farkı}|$. $m$ çift ve $m \equiv 0 \pmod 4$ ile bütün çift türleri:
(1) aynı kiraz: $D = -g$, $g = 2m - 1 - 2t, m - 1, m + 1$: tek.
(2) $1 \le t < u \le m - 2$: $(t+2, u+2)$ ve $(L-t, L-u)$: $D = 2$; $(t+2, L-u)$ ve $(L-t, u+2)$: $D = 2u + 3 - 2m$: tek.
(3) $t \le m - 2$ ile $s_{m-1}$ ($d - 2 = m + 1 - t$): $(t+2, 2)$: $D = m + 1 - 2t$ tek; $(t+2, m+1)$: $D = 2$; $(L-t, 2)$: $D = 2 - m \equiv 2$; $(L-t, m+1)$: $D = 1$.
(4) $t \le m - 2$ ile $s_m$ ($d - 2 = m - t + 2$): $(t+2, 1)$: $D = m + 1 - 2t$ tek; $(t+2, m+2)$: $D = 2$; $(L-t, 1)$: $D = 2 - m \equiv 2$; $(L-t, m+2)$: $D = 3$.
(5) $s_{m-1}$ ile $s_m$ ($d - 2 = 3$): $(2, 1)$ ve $(m+1, m+2)$: $D = 2$; $(2, m+2)$ ve $(m+1, 1)$: $D = 3 - m$ tek.
(6) $0$ ile $s_t$ kirazı ($d - 2 = t$): $(0, t+2)$: $D = -2$; $(0, L-t)$: $D = 2t - 2m - 1$ tek; $t = m - 1$: $(0, 2)$: $m - 3$ tek, $(0, m+1)$: $-2$; $t = m$: $(0, 1)$: $m - 1$ tek, $(0, m+2)$: $-2$.
(7) $L$ ile $s_t$ kirazı ($d - 2 = m - t + 1$): $(t+2, L)$: $D = 2 - m \equiv 2$; $(L-t, L)$: $D = m + 1 - 2t$ tek; $t = m - 1$: $(2, L)$: $3 - 2m$ tek, $(m+1, L)$: $2 - m \equiv 2$; $t = m$: $(1, L)$: $1 - 2m$ tek, $(m+2, L)$: $2 - m \equiv 2$.
(8) $(0, L)$: $D = m - 1 - (2m + 1) = -m - 2 \equiv 2$.

Hepsinde $D \not\equiv 0 \pmod 4$. 3-bağlantılılık: iç köşeleri derece 3 olan ağaç $+$ yapraklarından geçen çevrim her zaman 3-kenar-bağlantılıdır (iki $C$ kenarı, bir $C$ $+$ bir ağaç kenarı, iki ağaç kenarı silinince bağlantı kalır: $T'$'den iki kenar silinince oluşan her parça yaprak içerir); kübik çizgede bu 3-bağlantılılıktır. $\square$

**Ek (KANITLI, elle): $F_m$'de iki kulak tam-2 verir.** $(0, 1)$ kulağı (yol $s_1 \dots s_m, p_m$; $D = (m + 2) - 2 - 1 = m - 1$) ile $s_t$, $t = m/2 - 1$, kirazı ($R = \{p_t\}$, $D = -(2m - 1 - 2t) = -(m + 1)$) seri ve ayrıktır: uzunluk $c + 4 + (m - 1) - (m + 1) = c + 2$. Yani $G_m$'de $e$'den $c$ ve $c + 2$ uzunlukta çevrimler geçer: $K1^\star$ bu kenarlarda doğrudur ($m = 4$'te §2'deki $12$'lik çevrim).

*HESAP:* $m = 3..40$ için bütün $D$ değerleri doğrudan hesaplandı: $D \equiv 0$ yok $\Longleftrightarrow m \equiv 0 \pmod 4$ ($m = 4, 8, \dots, 40$); $m \le 16$'da en çok iki kulakla iki kalan da vardır (Teorem A ile uyumlu). $c = 18$ ($n = 34$) tam araması $3$ yörünge (her biri $512 = |\operatorname{Aut}|$ etiketleme) buldu: $F_8$, $F_8$'in yansıması ($i \mapsto 17 - i$) ve kendine yansıyan ikinci bir yapı (omurga boyunca kirazlar $(3,16), (4,15), (5,10), (6,9), (8,11), (7,12), (2,13), (1,14)$; tekler $0, 17$). Yani aile tek değildir.

## 3. Ağaç köprü, $\tau = 0$: yapı lemmaları (KANITLI; yoğunluk kullanılmaz)

Varsayım (bu bölüm boyunca): $T'$ bütün iç köşeleri derece 3 olan ağaç, yaprakları farklı tam sayılarla etiketli ve **S1-katı ($\tau = 0$)**: her $a \neq b$ yaprak çifti için $d(a, b) - 2 - |a - b| \not\equiv 0 \pmod 4$. $\chi$: $T'$'nin 2-renklemesi. **Evre** $\pi(a) := \chi(a) + a \pmod 2$. İki evre sınıfı: $A$ ve $B$ (etiket kümeleri olarak da). $X$ bir sınıf ise $\bar X$ öteki sınıftır. "Uç": sınıfının en küçük ya da en büyük etiketi. "Karma kiraz": iki yaprağı farklı sınıfta kiraz (eşdeğeri: etiket farkı tek, çünkü kiraz yapraklarının $\chi$'si aynıdır).

**Lemma 3.1 (F1).** Aynı sınıftan $a \neq b$ için $d(a, b) \equiv |a - b| \pmod 4$. (Farklı sınıftan çiftlerde koşul yoktur.)
*İspat.* $\pi(a) = \pi(b) \implies d(a, b) \equiv \chi(a) + \chi(b) \equiv a + b \pmod 2$; $d(a, b) - 2 - |a - b|$ çift ve $\not\equiv 0$, demek $\equiv 2$. Farklı sınıfta bu sayı tektir. $\square$

**Lemma 3.2 (F2).** Aynı sınıftan $a < b < c$ ve $m = \operatorname{ortanca}(a, b, c)$ için $d(b, m)$ çifttir ve $\ge 2$; ayrıca $d(a, m) \equiv b - a$, $d(c, m) \equiv c - b \pmod 2$.
*İspat.* $2d(b, m) = d(a, b) + d(b, c) - d(a, c) \equiv (b - a) + (c - b) - (c - a) = 0 \pmod 4$. $b$ yaprak, $m$ $a$–$c$ yolu üstünde, $m \neq b$. $2d(a, m) = d(a, b) + d(a, c) - d(b, c) \equiv 2(b - a) \pmod 4$; $c$ için simetriktir. $\square$

**Lemma 3.3 (F3, özel dal).** $X$ bir sınıf, $j \in X$ uç değil (özellikle $|X| \ge 3$), $w = j$'nin komşusu olsun. $T' - w$'nin $\{j\}$ dışındaki iki bileşeninden biri $X \setminus \{j\}$'nin tamamını içerir; öteki, $Q(j)$, hiç $X$-yaprağı içermez ve en az bir ($\bar X$-)yaprak içerir.
*İspat.* $i < j < k$, $i, k \in X$ olsun. $i$ ve $k$ farklı bileşenlerde olsaydı $\operatorname{ortanca}(i, j, k) = w$ ve $d(j, w) = 1$ tek olurdu; Lemma 3.2 ile çelişir. $j$'den küçük ve $j$'den büyük $X$-etiketleri vardır; demek hepsi aynı bileşendedir. Her bileşen $T'$'nin bir yaprağını içerir. $\square$

**Lemma 3.4 (F4).** $j \neq j'$ aynı $X$ sınıfının uç olmayan yaprakları ise $Q(j) \cap Q(j') = \emptyset$.
*İspat.* $w, w'$ komşuları olsun. $w = w'$ olsaydı bileşenler $\{j\}, \{j'\}, Q$ olur; $Q(j)$ $X$-yaprağı içermediğinden $Q(j) = Q$ ve $X \setminus \{j\} \subseteq \{j'\}$, $|X| = 2$: çelişki. $w \neq w'$. $j' \in X$ olduğundan $j' \notin Q(j)$, dolayısıyla $w' \notin Q(j)$ ($w' \in Q(j)$ olsa komşusu $j'$ de orada olurdu); simetrik olarak $w \notin Q(j')$. $v \in Q(j) \cap Q(j')$ olsaydı $v$–$w'$ yolu $Q(j)$'den çıkmak için $w$'den geçer, ama $v \in Q(j')$ olduğundan bu yolun $w'$ dışındaki köşeleri $Q(j')$'dedir: $w \in Q(j')$, çelişki. $\square$

**Lemma 3.5 (F5).** $j \in X$ uç değil ve $Q(j)$ en az iki yaprak içeriyorsa $|\bar X| \ge 2$ ve $Q(j) \supseteq \{\min \bar X, \max \bar X\}$.
*İspat.* $q$, $Q(j)$'nin $w$'ye komşu köşesi olsun. $Q(j)$'de $\bar X$'nin uç olmayan bir $y$ yaprağı olsun; $Q(j)$ tek yaprak olmadığından $w_y := N(y) \in Q(j)$. $T' - w_y$'nin $\{y\}$ dışındaki bileşenleri: $U$ ($w$'yi, dolayısıyla $j \in X$'i içerir) ve $Z \subset Q(j)$ (yaprakları $\bar X$'de, boş değil). Lemma 3.3'ü $y$'ye ($\bar X$ sınıfında) uygula: $U, Z$'den biri $\bar X$-yapraksızdır; $Z$ değil; demek $U$ $\bar X$-yapraksız ve $\bar X \setminus \{y\} \subseteq Z$: $\bar X \subseteq Q(j)$. Böyle bir $y$ yoksa $Q(j)$'nin bütün yaprakları $\bar X$'nin uçlarıdır; en az iki yaprak var, $\bar X$'nin tam iki ucu var. İki durumda da iddia sağlanır. $\square$

**Lemma 3.6 (karma kiraz sayımı).** $c \ge 4$ olsun ($c$ yaprak sayısı). Her $X$ sınıfında, uç olmayan yaprakların en çok biri dışında hepsi bir karma kirazdadır. Dolayısıyla karma kiraz sayısı $K \ge \max(|A|, |B|) - 3 \ge c/2 - 3$.
*İspat.* $Q(j)$ tek yaprak $y$ ise $y \in \bar X$, $N(y) = w$: $\{j, y\}$ karma kirazdır. $Q(j)$'si en az iki yapraklı olan iki farklı $j, j'$ olsaydı Lemma 3.5 ile ikisi de $\min \bar X$'yi içerir, Lemma 3.4 ile çelişir. $c \ge 4$ olduğundan farklı $j$'ler farklı kirazlardadır. $\square$

**Lemma 3.7 (F6, aynı sınıf kirazı).** $\{i < j\} \subset X$ bir kiraz ise $i = \min X$, $j = \max X$ ve $j - i \equiv 2 \pmod 4$.
*İspat.* $d = 2 \equiv j - i$. $k \in X$, $k < i$ olsaydı $k < i < j$'de ortanca ortak ebeveyndir, $d(i, \text{ortanca}) = 1$: Lemma 3.2 ile çelişir; $k > j$ simetriktir. $\square$

*HESAP:* $c = 4..10$ yapraklı bütün kübik ağaçlarda, $0..N$ aralığında ($N = 7..14$) bütün seyrek S1-katı etiketlemeler üretildi (toplam $67.840$ örnek; $(c, N)$ dökümü §11'de); (F1), (F3), (F4), (F5) [üç biçim: tek yaprak / $\bar X$'nin uç kirazı / $|\bar X| = 3$], (F6) ve Lemma 3.6 sayımı hepsinde doğrudur.

## 4. Soyut kiraz sistemi ve Lemma K (KANITLI; sonlu kısmı HESAP)

**Tanım.** (Herhangi bir köprü $B$ için.) $p \in V(B)$ **kiraz köşesi**: $C$'nin iki köşesine, $u_x$ ve $u_y$'ye komşu. **Tek kiraz köşesi**: $|x - y|$ tek. ($c$ çiftken $|x - y|$ ile $c - |x - y|$ aynı paritede olduğundan bu tanım $e$'nin seçiminden bağımsızdır; $B$'de en az iki köşe varsa kiraz köşesi $B$'nin yaprağıdır.)

**Lemma 4.1 (zorunlu koşullar).** $C$ çevresel, $B = G - V(C)$ (herhangi bağlantılı köprü), $p_1, \dots, p_K$ ($K \ge 2$) farklı tek kiraz köşeleri ve (S1), (S2), (S3) $\tau = 0$ ile sağlansın. $T_B$, $B$'nin bir kapsayan ağacı, $\chi$ onun 2-renklemesi, $\rho_{kl} = d_{T_B}(p_k, p_l)$ olsun. Her $k$ için uçları adlandır: $x_k \equiv \chi(p_k)$, $y_k \equiv \chi(p_k) + 1 \pmod 2$. O zaman:
- **(C0)** $x_k - y_k$ tek.
- **(C1)** $k \neq l$: $|x_k - x_l| \equiv |y_k - y_l| \pmod 4$, ve $\rho_{kl} \equiv \Delta_{kl} := |x_k - x_l| - 2 \pmod 4$.
- **(C2)** $k \neq l$, $g_k = |x_k - y_k|$: kiraz aralıkları ayrıksa $g_k + g_l \equiv 0$; çaprazsa ($\operatorname{lo}_a < \operatorname{lo}_b < \operatorname{hi}_a < \operatorname{hi}_b$) $-g_a - g_b + 2(\operatorname{hi}_a - \operatorname{lo}_b) \equiv 0 \pmod 4$.
- **(C3)** $k, l, m$ farklı; $[a, b] =$ sıralı $(x_k, y_l)$, $D_1 = \Delta_{kl} - (b - a)$, $D_2 = -g_m$, $[\operatorname{lo}_m, \operatorname{hi}_m]$ $m$'nin aralığı: $b < \operatorname{lo}_m$ ya da $\operatorname{hi}_m < a$ ise $D_1 + D_2 \equiv 0$; $a < \operatorname{lo}_m < b < \operatorname{hi}_m$ ise $D_1 + D_2 + 2(b - \operatorname{lo}_m) \equiv 0$; $\operatorname{lo}_m < a < \operatorname{hi}_m < b$ ise $D_1 + D_2 + 2(\operatorname{hi}_m - a) \equiv 0 \pmod 4$.

*İspat.* $p_k$'lar $T_B$'nin yapraklarıdır. $\rho_{kl} \equiv \chi(p_k) + \chi(p_l) \equiv x_k + x_l \equiv y_k + y_l \pmod 2$. $T_B$-yolu $R_{kl}$ boyunca $(x_k, x_l)$ kulağının $D$'si $\rho_{kl} - |x_k - x_l|$ çifttir; (S1) ile $\equiv 2$: $\rho_{kl} \equiv |x_k - x_l| - 2$. Aynısı $(y_k, y_l)$ için: (C1). Kiraz kulakları ($R = \{p_k\}$, $D = -g_k$, tek) ikişer ayrıktır; toplamları çift, (S2)/(S3) $\not\equiv 2$ ister: (C2). $(x_k, y_l)$ kulağı ($R = R_{kl}$, $D_1 = \rho_{kl} - |x_k - y_l| \equiv \Delta_{kl} - |x_k - y_l|$, tek) ile $m$ kirazı ayrıktır, çünkü $p_m$ $T_B$'nin $k, l$'den farklı bir yaprağıdır ve $R_{kl}$ üstünde olamaz; $D_1 + D_2$ çift: (C3). $\square$

Ağaç modelinde $T_B = B$, tek kiraz köşesi $=$ karma kiraz, $x_k \in A$, $y_k \in B$ (ya da tersi), $\Delta_{kl} \equiv d(p_k, p_l)$.

**Önerme 4.2 (HESAP, bağımsız programlar; ayrıca tarihli ekte Lean 4 ile analitik kanıt).** (C0)–(C3) yalnız $2K$ etiketin sıra tipine ve mod 4 kalanlarına bağlıdır (her terim iki etiketin farkının mutlak değeri ya da ikiyle çarpılmış farkıdır); her yapı, sıra ve kalanlar korunarak ardışık farkları $1..4$ olan "kanonik" konumlara sıkıştırılabilir. Kanonik yapıların (kiraz adlandırmasına kadar) sayısı: **$K = 1: 4$; $K = 2: 72$; $K = 3: 16$; $K = 4: 0$.**

*İki bağımsız sayım:* (i) $K - 1$'den artımlı genişletme (her geçerli yapıya noktalar arasına 8'er boşluk açılıp yeni kirazın iki ucu bütün konumlarda denenir, kanonikleştirilip kümelenir); (ii) düz kaba kuvvet ($4^{2K-1}$ fark dizisi $\times$ bütün eşleştirmeler $\times$ yönler; koşullar tanımdan sanal uzaklıkla yeniden yazıldı). İkisi de (ve bağımsız denetimdeki üçüncü program da) $4, 72, 16, 0$ verdi.

**Sonuç 4.3 (Lemma K; KANITLI, bilgisayar destekli).** $C$ çift çevresel çevrim ve $B = G - V(C)$'de en az $4$ tek kiraz köşesi varsa, $C$'den en çok iki ayrık kulakla uzunluğu $\equiv c + 2 \pmod 4$ olan çift bir çevrim elde edilir. Özellikle $C - e$'nin dört kenarı, tepe köşeleri $B$'de olan dört üçgenin tabanıysa $e$'den $0$ ve $2 \pmod 4$ çevrimler geçer.
*İspat.* Tanık yoksa (S1)–(S3) $\tau = 0$ ile sağlanır; Lemma 4.1 dört kiraza (C0)–(C3)'ü verir; Önerme 4.2: olanaksız. $\square$

*Sınama:* Seyrek modelde bulunan $728$ iki-kulak-katısı örneğin ($120 + 56 + 424 + 128$; $K = 0..3$) karma kirazları (C0)–(C3)'ü sağlar (yanlış ret yok); $K = 3$ gerçekten olur ($c = 6$ yıldız ağacı), $K = 4$ hiç olmaz. Gerçek örnekte sınama: S1-katı ve $m$ karma kirazlı $F_8, F_{12}, F_{16}$ ağaçlarında (§2) $4$ kirazlık her alt ailede ($70 + 495 + 1.820 = 2.385$ alt aile), yalnız Lemma 4.1'in kullandığı kulak çiftleriyle, uzunluğu $\equiv c + 2 \pmod 4$ olan iki-kulak çevrimi açıkça kuruldu ve hepsinde bulundu.

## 5. Teorem A

**Teorem A (KANITLI; bilgisayar destekli).** $G$ 3-bağlantılı kübik, $e \in E(G)$, $C$ $e$'den geçen çift çevresel çevrim ve $G - V(C)$ bir ağaç olsun. O zaman $C$'den en çok iki ayrık kulakla (tek kulak, seri çift ya da çapraz çift) elde edilen, $e$'den geçen ve uzunluğu $\equiv c + 2 \pmod 4$ olan çift bir çevrim vardır. Özellikle $e$'den hem $0$ hem $2 \pmod 4$ uzunlukta çevrim geçer ($K1 \wedge K2$ bu $e$'de doğrudur).

*İspat.* $c \ge 4$. Tanık olmasın: ağaç modelinde (S1)–(S3), $\tau = 0$ ile sağlanır; özellikle etiketleme S1-katıdır. Lemma 3.6: karma kiraz sayısı $K \ge c/2 - 3$. Karma kirazların ebeveynleri tek kiraz köşeleridir; Lemma 4.1 ve Önerme 4.2: $K \le 3$. Demek $c \le 12$. Tam arama (§11, iki bağımsız yöntem; bağımsız denetimde $c \le 24$'e kadar): $c \le 12$ çift iken S1-katı etiketlemeler yalnız $c = 10$'daki $32$ etiketlemedir (tek yörünge) ve $32$'sinin hepsinde seri iki kulakla $12$ uzunlukta çevrim açıkça kuruldu (§2; (S2) bozulur). Çelişki. $\square$

*Notlar.* (1) İspat $c$'nin çiftliğini yalnız "$\tau = 0$ ilgili durumdur" diye kullanır; birleşimsel ifade (her $c \ge 4$ için: $D \equiv 0$ tek kulağı, ya da $D_1 + D_2 \equiv 2$ seri, ya da $\dots \equiv 2$ çapraz çift vardır) tek $c$ için de doğrudur ama orada $K1 \wedge K2$ için anlamı yoktur. (2) Yapı lemması ve soyut sistem yoğunluk kullanmadığından sonuç seyrek etiketlerde de $c \ge 13$ için geçerlidir; seyrek iki-kulak katıları küçük $c$'de vardır ($c = 4, 6, 7$). (3) Teorem "fark tam 2" vermez; tanık mod 4'tedir.

**Sonuç 5.1.** $e$, köprüsü ağaç olan çift bir çevresel çevrimin kenarıysa $K1 \wedge K2$ $e$'de doğrudur. (Böyle çizgeler: $n = 2c - 2$, "ağaç $+$ yapraklarından geçen çevrim".)

**Sonuç 5.2 (tek kulak; HESAP).** Köprüsü ağaç olan çift $C$'de $D \equiv 0$ tek kulağı $c \le 24$ içinde yalnız $c = 10$ (bir yörünge) ve $c = 18$ (üç yörünge) örneklerinde yoktur; Önerme 2.1 ile her $c \equiv 2 \pmod 8$, $c \ge 10$ için olmayan örnek vardır. Hepsinde iki kulak yeter (Teorem A).

## 6. Tek kulak sınıflaması için ek yapı (KANITLI lemmalar; sınıflamanın kendisi [GAP-3])

§3 varsayımı (S1-katı, $\tau = 0$) sürer.

**Lemma 6.1 (R1).** $j \in X$ uç değil; $J(j) := j$'ye en yakın, "$j$ ile başka iki $X$-yaprağının ortancası" olan köşe. O zaman $d(j, J(j))$ çifttir.
*İspat.* $j$–$J(j)$ yolunun ara köşelerinin yan dalları $X$-yapraksızdır (yoksa daha yakın bir ortanca olurdu); $J(j)$'deki öteki iki dal $W_1, W_2$'nin her biri $X$-yaprağı içerir ve $X \setminus \{j\} \subseteq W_1 \cup W_2$. $m = \min X$, $M = \max X$. $m, M$ farklı dallardaysa $(m, j, M)$; aynı daldaysa ($W_1$ diyelim), $a' \in W_2 \cap X$ için $a' > j$ ise $(m, j, a')$, $a' < j$ ise $(a', j, M)$ üçlüsünde $j$ ortanca etiketlidir ve ortanca köşe $J(j)$'dir; Lemma 3.2. $\square$

**Lemma 6.2 (R2).** $|A|, |B| \ge 4$ olsun (Lemma 3.3–3.4 ile $||A| - |B|| \le 2$ olduğundan $c \ge 10$ yeter). $j \in X$ uç değilken $j$–$J(j)$ yolunun $N(j)$ ve $J(j)$ dışındaki ara köşelerinin yan dallarındaki bütün yapraklar $\bar X$'nin uçlarıdır. Sonuç: her sınıfta $d(j, J(j)) \ge 4$ olan uç-dışı yaprak en çok bir tanedir ve onda $d = 4$'tür; ötekilerde $d(j, J(j)) = 2$.
*İspat.* Yan dal $Y$, ara köşe $v$'de; $Y$ $X$-yapraksız. $y \in Y$, $\bar X$'de uç olmasın; Lemma 3.3'ü $y$'ye uygula. $Y = \{y\}$ ise $N(y) = v$; $v$'nin $j$ tarafındaki dalı $Q(j)$'yi ($\bar X$-yaprağı) içerir, demek $\bar X$-yapraksız dal $J(j)$ tarafıdır, en az iki $X$-yaprağı içerir; Lemma 3.5 ispatındaki ayrım: ya yaprakları tam $\{\min X, \max X\}$ ya da $X \subseteq$ o dal; $j$ orada değil: $X = \{j, \min X, \max X\}$, $|X| = 3$: çelişki. $Y$'de en az iki yaprak varsa $N(y) \in Y$ ve $N(y)$'nin $\{y\}$ dışındaki iki dalının ikisi de $\bar X$-yaprağı içerir (biri $Y$'nin kalanı, öteki $Q(j)$'yi içeren taraf): Lemma 3.3 ile çelişki. Farklı $(j, \text{ara köşe})$ çiftlerinin yan dalları ayrıktır ($J(j)$'nin altında tek $X$-yaprağı vardır; iki "alt" bileşen kesişemez), her biri $\bar X$'nin iki ucundan en az birini içerir: toplam en çok 2 yan dal; ara köşe sayısı $d(j, J(j)) - 2$ çifttir. $\square$

**Lemma 6.3 (uçlar).** (i) Bir $z$ köşesine iki karma kiraz $\{i, y\}, \{i', y'\}$ ($i, i' \in A$) bağlıysa $i \equiv i'$ ve $y \equiv y' \pmod 4$; $i$ ile $i'$ arasındaki $A$-etiketleri $i$ ile aynı paritededir. (ii) Bir $z$'ye bir karma kiraz ile bir aynı-sınıf kirazı birlikte bağlı olamaz.
*İspat.* (i) $d(i, i') = 4$ ve Lemma 3.1; $a \in A$, $i < a < i'$ için $d(a, i) = d(a, i') \implies a - i \equiv i' - a \pmod 4$. (ii) $\{u, v\} \subset X$ kirazı ve karma kirazın $X$'teki yaprağı $i$ için $|i - u| \equiv |i - v| \equiv 0$, oysa $|u - v| \equiv 2 \pmod 4$. $\square$

*HESAP:* R1 $234.560$, R2 $7.200$ yan dal ($|A|, |B| \ge 4$ olan $108.560$ sınıfta), çift karma kiraz $54.048$ sınamada doğrudur.

Sınıflama açıktır: **[GAP-3]**. Bilinenler: $c \le 24$'te S1-katı etiketlemeler yalnız $c = 3$ ($K_4$), $c = 10$ ($1$ yörünge) ve $c = 18$ ($3$ yörünge; yansımaya kadar $2$) için vardır; Önerme 2.1 her $c \equiv 2 \pmod 8$ için en az bir tane verir; bulunanların hepsi "iki ucunda birer tek yaprak, her omurga köşesinde bir karma kiraz" biçimindedir (§3, §6 lemmalarıyla uyumlu: uç-dışı her yaprak karma kirazda). Beklenti (SANI, zayıf dayanak): S1-katı ağaç etiketlemesi ancak $c = 3$ ya da $c \equiv 2 \pmod 8$ iken vardır. Teorem A sayesinde $K1 \wedge K2$ için sınıflama gerekmemektedir.

## 7. $C$ tek ($\tau$ tek), köprü ağaç: yapısal sonuçlar ve [GAP-2] kapanışı

$T'$ kübik ağaç, yapraklar $0..L$ (yoğun), $c$ tek ($L$ çift), $\tau \in \{1, 3\}$. $A, B$ evre sınıfları.

**Lemma 7.1 (sayım; KANITLI).** $\alpha := (A\text{'daki çift etiket sayısı}) - (\text{tek etiket sayısı})$, $\beta$ aynısı $B$ için. Her etiketli kübik ağaçta $\alpha - \beta \equiv 0 \pmod 3$ ve $\alpha + \beta = [c \text{ tek}]$. $c$ tekse $\alpha \equiv \beta \equiv 2 \pmod 3$; özellikle iki sınıf da boş değildir.
*İspat.* $\chi = 0$ yaprakları: $A$'nın çiftleri ve $B$'nin tekleri; $\chi = 1$: $A$'nın tekleri, $B$'nin çiftleri. Kenarları iki renk sınıfından say: $c_0 + 3n_0 = c_1 + 3n_1 \implies \alpha - \beta = c_0 - c_1 \equiv 0 \pmod 3$. $\square$

**Lemma 7.2 ($\text{katı}_2(\tau \text{ tek})$'in açılımı; KANITLI).** (O1) farklı sınıftan $a, b$ için $d(a, b) \equiv |a - b| + \tau \pmod 4$. (O2) aynı sınıftan $\{x < y\}$ ile farklı sınıftan $\{u < v\}$, $T'$ yolları ayrık: seri ise $d(x, y) \equiv y - x$; çapraz $u < x < v < y$ ise $d(x, y) \equiv y - x + 2(v - x)$; $x < u < y < v$ ise $d(x, y) \equiv y - x + 2(y - u)$; iç içe ise koşul yok. (İki aynı-sınıf ya da iki farklı-sınıf kulağı birbirine koşul koymaz.)
*İspat.* Farklı sınıf: $D$ tek, (S1) ile $D \equiv \tau + 2$. Aynı sınıf: $D$ çift. (S2)/(S3) toplamı ancak biri tek biri çiftken $\tau + 2$ paritesindedir; $D_{\text{çift}} \not\equiv 0$, yani $\equiv 2$ (seri) ya da $D_{\text{çift}} + 2(j_1 - i_2) \equiv 2$ (çapraz). $\square$

**Önerme 7.3 (HESAP).** $\tau$ tek için karma kiraz soyut sistemi ((M0) $g \equiv 2 - \tau$; (M1) $|a_k - b_l| \equiv |b_k - a_l|$, $\Delta_{kl} \equiv |a_k - b_l| + \tau - 2$; (M2) aynı-sınıf kiraz-arası kulak ile üçüncü kiraz) $K = 1, 2, 3, 4$ için $2, 28, 8, \mathbf{0}$ geçerli yapı verir ($\tau = 1$ ve $\tau = 3$ ayrı ayrı). Yani $\text{katı}_2(\tau \text{ tek})$'te karma kiraz sayısı $\le 3$.

**Lemma 7.4 (aynı sınıf kirazı; KANITLI, elle).** $\text{Katı}_2(\tau \text{ tek})$, yoğun etiket, iki sınıf da boş değilken $S = \{x < y\} \subset X$ aynı-sınıf kirazı, $g = y - x$ olsun. O zaman üç türden biridir: (S2) $\{0, L\}$, $L \equiv 2 \pmod 4$, $\bar X \subseteq \text{tek etiketler}$; (S0a) $\{0, L\}$, $L \equiv 0 \pmod 4$, $\bar X \subseteq \text{çift etiketler}$; (S0b) $g \equiv 0 \pmod 4$, $X = \{x, y\} \cup \{x + \text{tek}, < y\}$, $\bar X =$ geri kalan her şey. Sonuç: en çok bir aynı-sınıf kirazı vardır.
*İspat.* (O1) ve $d(a, x) = d(a, y)$: $\bar X$'nin $[x, y]$ dışındaki her $a$'sı $g \equiv 0$, içindeki her $a$'sı $g \equiv 2(a - x) \pmod 4$ verir. (O2), $S$'ye değmeyen farklı-sınıf çifti $(u < v)$ ile: seri $\implies g \equiv 2$; $u < x < v < y \implies v - x \equiv 1 + g/2$; $x < u < y < v \implies y - u \equiv 1 + g/2 \pmod 2$. $g \equiv 2$: $\bar X \subset (x, y)$, $a - x$ tek; $x > 0$ olsa $(0, a)$ çapraz çifti $v - x$ çift ister: çelişki; $y < L$ simetrik: tür (S2). $g \equiv 0$: $[0, x - 1]$ ve $[y + 1, L]$ tek sınıflı; içerideki çift-kaydırmalı etiketler $E$ ($x + 2 \in E$) dışarıdaki her etiketle aynı sınıfta; $\bar X$'nin içerideki elemanları $E$'de. Dış boş değilse ortak sınıf $X$ olamaz ($\bar X = \emptyset$ çıkar): (S0b); dış boşsa (S0a). Teklik: iki farklı kirazın tür çiftleri sınıf kümelerinin biçimiyle çelişir ((S0b)'de $X$ hem $x$ hem $x + 1$'i içerir, $\bar X$'de 3'lük boşluk vardır). $\square$

**Sonuç 7.5.** $\text{Katı}_2(\tau \text{ tek})$ bir etiketlemede $T'$'nin en çok $4$ kirazı vardır ($\le 3$ karma, $\le 1$ aynı-sınıf): köprü ağacı $T$'nin en çok $4$ yaprağı vardır (yol, üç ayaklı ya da $H$ biçimli; kolları boyunca tek yapraklar).

**Lemma 7.6 (KANITLI, elle).** $c \ge 7$ tek iken $\text{katı}_2(\tau)$'de $|A| \ge 2$ ve $|B| \ge 2$.
*İspat.* $A = \{a\}$ olsun. $a$'yı içermeyen her kiraz $B$'de aynı-sınıf kirazıdır; Lemma 7.4'te (S0b) $|\bar X| \ge 2$ ister, demek böyle her kiraz $\{0, L\}$'dir. En az iki kiraz var, $a$ en çok birindedir: $T'$, uç kirazları $\{a, b_1\}$ ve $\{0, L\}$ olan tırtıldır; omurga $s_1 \dots s_m$ ($m = c - 2$), tekler $\ell_t$ ($2 \le t \le m - 1$). (O1): $|a - \ell_t| \equiv t + 1 - \tau$, $a \equiv L - a \equiv m + 1 - \tau$. $r < t$ ve $\ell_r, \ell_t > a$ olsun; $E = (a, \ell_r)$ kulağı (yol $s_1 \dots s_r$). $\ell_t < \ell_r$ ise $F = (0, \ell_t)$ (yol $s_t \dots s_m$) $E$ ile ayrık ve çapraz: $D_F + 2(\ell_t - a) \equiv 2$ gerekir, ama $D_F + 2(\ell_t - a) = m - t + (\ell_t - a) - a \equiv 0$. $\ell_r < \ell_t$ ise $F' = (\ell_t, L)$ $E$ ile ayrık ve seri: $D_{F'} \equiv 2$ gerekir, ama $D_{F'} = m - t - (L - a) + (\ell_t - a) \equiv 0$. Demek etiketi $a$'dan büyük en çok bir tek yaprak var; ters çevrilmiş etiketlemede ($i \mapsto L - i$; katılık korunur) aynısı: $a$'dan küçük en çok bir. $m - 2 \le 2$, $c \le 6$. $\square$

**Lemma 7.7 (ortanca paritesi; KANITLI).** $\{x < y\} \subset X$ aynı sınıf, $z \in \bar X$, $\mu = \operatorname{ortanca}(z, x, y)$ ve $\{x, y\}$ seri-etkin olsun ($T'$ yolu $\{x, y\}$ yolundan ayrık, etiket aralığı $[x, y]$'den ayrık bir farklı-sınıf çifti var). O zaman: $z < x < y \implies d(\mu, x)$ çift; $x < y < z \implies d(\mu, y)$ çift; $x < z < y \implies d(z, \mu)$ tek.
*İspat.* (O2): $d(x, y) \equiv y - x$. (O1): $d(x, y) = d(z, x) + d(z, y) - 2d(z, \mu) \equiv |z - x| + |z - y| + 2 - 2d(z, \mu) \pmod 4$. $z < x < y$: $2(x - z) + 2 \equiv 2d(z, \mu)$, $d(z, \mu) \equiv x - z + 1 \equiv d(z, x) \pmod 2$. $x < z < y$: $2 \equiv 2d(z, \mu)$. $\square$

*Not ([GAP-2] tam kapanışı):* [GAP-2]'nin bilgisayar destekli bağımsız ispatı ve denetimi `proof-odd-c-tree-bridge.md` ve `audit-odd-c-tree-bridge.md` dosyalarındadır. Ayrıca 24–25 Aralık 2026 tarihli bir ek çalışmada, hiçbir sonlu $c$ arama sınırına dayanmadan beş makro ağaç topolojisinin ($(0,2,0)$ tırtıl, $(0,1,1)$ yol, $(1,3,0)$ ve $(1,2,1)$ üç-ayaklar, $(2,3,1)$ $H$-ağacı) tamamının tüm tek $c \ge 5$, $\tau \in \{1, 3\}$ için elendiği ve Lean 4 (sıfır Mathlib bağımlılıklı, standart aksiyomlarla) biçimsel doğrulaması üretildiği raporlanmıştır; bu tarihli ek henüz ayrı bir bağımsız insan/hakem denetiminden geçmemiştir.

## 8. Köprüde çevrim varken: gözlemler ve küçük kanıtlı durum ([GAP-1])

**HESAP.** $n \le 20$ tam sayımında tek kulakla tanıksız kalan bütün $(C, e)$ çiftlerinde köprü **ağaçtır**. Sayılar: $n = 4: 12$ ($K_4$), $8: 2$, $12: 18$, $16: 25$, $20: 978$ [hepsi tek $C$, $c = 3, 5, 7, 9, 11$]; $n = 18: 1$ [çift $C$, $c = 10$]; $n = 6, 10, 14: 0$. Köprüsü çevrim içeren tanıksız çift: $0$ ($n \le 18$'de toplam $8.324.797$ $(C, e)$ çifti; $n = 20$'de $72.272.736$ çift $C$'nin hepsi tek kulak tanıklı, $76.879.699$ tek $C$'nin $978$'i tek kulakla tanıksız, iki kulakla tanıksız $0$).

**Uyarı (HESAP).** "$0 \in D$ kümesi" ifadesi $c$'nin paritesinden bağımsız değildir: $c$ tek ve köprü çevrimliyken $D \equiv 0$ kulağı olmayan çiftler vardır ($n = 8: 2$ [$c = 3$]; $n = 10: 76$ [$c = 5$, Petersen türü, $\mu(B) = 1$]; $n = 14: 4$ ve $n = 18: 4$ [$c = 5$]). Çift $c$'de "$D \equiv 1$ ya da $3$ eksik" sıradandır (iki parçalı çizgeler). Yani [GAP-1]'in ispatı pariteyi ya da $c \ge 6$'yı kullanmak zorundadır.

**HESAP: köprü-önce arama ($n \le 20$ sayımının ötesi).** $B$ verilir (bağlantılı, en büyük derece 3), her $v$'nin $3 - \deg(v)$ tutunma yuvasına $0..c-1$ etiketleri dağıtılır ($c = 3|B| - 2|E(B)|$, $n = |B| + c$); S1-katı($\tau$) bütün etiketlemeler geri izlemeyle bulunur; $G$'nin 3-bağlantılılığı ayrıca süzülür (süzgeç şarttır: 3-bağlantılı olmayan $G$'lerde çevrimli köprülü katı örnekler vardır, ör. $n = 12, c = 4$; $n = 22, c = 10$). $\mu = |E(B)| - |B| + 1$.

| $\mu$ | $\tau = 0$: $G$'si 3-bağlantılı S1-katı $(B, \text{etiketleme})$ | Kapsam |
|---|---|---|
| $1$ ($n = 2c$) | $c = 5$: var ($3$ köprü; Petersen türü); $c = 4$ ve $c = 6..18$: YOK | bütün tek çevrimli $B$, $c \le 18$ ($25.788$ köprü $c = 16$'da) |
| $2$ ($n = 2c + 2$) | $c = 4..12$: YOK | bütün iki çevrimli $B$, $|B| \le 14$ |
| $3$ ($n = 2c + 4$) | $c = 5$: var ($1$ köprü; $n = 14$); $c = 4, 6, 7, 8, 9$: YOK | $|B| \le 13$ |
| $4, 5$ | $c = 4..7$ ($\mu = 4$), $c = 4$ ($\mu = 5$): YOK | $|B| \le 13, 12$ |

$\tau$ tek ($c$ tek; "$D \equiv \tau$ kulağı yok"): $\mu = 1$ için $c = 5, 7, 9, 11, 13$'te hiç katı etiketleme yoktur. $\mu = 2$ ($c = 5, 7, 9, 11$), $\mu = 3$ ($c = 5, 7, 9$), $\mu = 4$ ($c = 5$) için katı etiketlemeler vardır ama hiçbirinin $G$'si 3-bağlantılı değildir.

**Önerme 8.1 (KANITLI).** $B$ tek bir çevrimse (her köşesi tek tutunmalı; $n = 2c$) ve $c$ çiftse $D \equiv 0$ tek kulağı vardır.
*İspat.* $\theta(i)$: $b_i$'nin $B$ üzerindeki konumu (mod $c$), $\delta = (\theta(j) - \theta(i)) \bmod c$; $(i, j)$'nin iki kulağı $D = \delta - (j - i)$ ve $c - \delta - (j - i)$. Tanık yok de. $c \equiv 0 \pmod 4$: $j - i$ tekken $\delta \notin \{\pm(j - i)\}$, $\delta$ çift; $\theta(i) \equiv \theta(j) \pmod 2$ her farklı pariteli $i, j$ için; bütün $\theta$'lar aynı paritede: $\theta$ birebir-örten, çelişki. $c \equiv 2 \pmod 4$: $j - i$ çiftken $\delta \notin \{0, 2\}$, $\delta$ tek; $0, 2, 4$ indisleri ikişer farklı paritede $\theta$ ister: çelişki ($c \ge 6$). $\square$ ($c = 5$'te beş köşeli yıldız dizilimi, Petersen, gerçek istisnadır: tek $c$.)

**Gözlem 8.2 (TASLAK-KANIT; sınanmadı).** $B$ iki parçalı ve S1-katı ($\tau = 0$) ise evreler $\pi(i) = \chi(b_i) + i$ iyi tanımlıdır; aynı evreli $i < j$ için bütün $b_i$–$b_j$ yolları $\equiv j - i + 2 \pmod 4$ uzunluktadır; uç olmayan ve $b_j$'si tek tutunmalı her $j$ için, $b_j$'nin iki komşusunu $B - b_j$'de aynı evreli öteki bütün tutunma köşelerinden ayıran tek bir $v_j$ köşesi vardır (kapsayan ağaçları değiştirerek Lemma 3.3 $+$ Menger). Bu, "özel dal"ın çevrimli köprülere genellemesidir (tam iki parçalı ispat için bkz. `proof-bipartite-bridge-with-cycle-and-theorem-3.md`).

## 9. Bütün çevresel çevrimleri tek olan kenarlar ve tam-2 farkı (PE2★)

**Tek çevresel çevrimli kenarlar ve $TL_c$ ailesi.** Çift çevresel çevrimi olmayan kenar sayısı: $n = 8: 11$; $10: 23$; $12: 147$; $14: 574$; $16: 4.829$; $18: 34.481$. Bunların üç örnek dışında hepsinde bir tek çevresel çevrim tek kulakla tanıklıdır ($D \ni 1$ ve $3$). Hiçbir çevresel çevrimi tek kulakla tanıklı olmayan kenarlar: $K_4$'ün $6$ kenarı, $n = 8, 12, 16, 20$'de birer kenar ($n = 18$'de yok).

**Çözümleme (HESAP + elle).** Örneklerin tamamı tek bir ailedir: **$TL_c$** ($c$ tek), "üçgen kapaklı merdiven": köşeler $u_0 \dots u_{c-1}, b_1 \dots b_{c-2}$; kenarlar $u_i u_{i+1}$, $e = u_0 u_{c-1}$, $b_t b_{t+1}$, $u_0 b_1, u_1 b_1$, $u_i b_i$ ($2 \le i \le c - 3$), $u_{c-2} b_{c-2}, u_{c-1} b_{c-2}$; $n = 2c - 2$. $TL_3 = K_4$, $TL_5 \cong \text{GCZJd\_}$, $TL_7 \cong \text{K?ABEDoM?wP\_}$, $TL_9 \cong \text{O???C@\_oKaL?DOI\_@o?k?}$. $e$'den tam iki çevresel çevrim geçer, ikisinde de köprü yol-ağaçtır ve $D$ kümesi tam $\{-2, -1, 0\}$'dır. Tek kulaklı çift uzunluk yalnız $c + 1$'dir. İki kulak: $(0, 1)$ kirazı [$D = -1$] ile $(2, 3)$ basamak kulağı [$D = 0$] seri ve ayrıktır: uzunluk $c + 3$. Yani $TL_c$'de ($c \ge 5$) $e$'den $c + 1$ ve $c + 3$ uzunlukta çevrimler geçer (fark tam 2).

**Farkı TAM 2 için ne gerekir (HESAP, $n \le 18$ TAM).** $S_1 / S_2 := C$'den en çok $1 / 2$ ayrık kulakla elde edilen çift uzunluklar kümesi ($C$ çiftse $c$ dahil); "tam-2": kümede $\ell$ ve $\ell + 2$.

| $n$ | $(C, e)$ çift $C$ | $S_1$ tam-2 | $D = 0$ TAM | $(C, e)$ tek $C$ | $S_1$ tam-2 | $S_2$ tam-2 (çift $+$ tek) |
|---|---|---|---|---|---|---|
| 6 | 48 | 48 | 48 | 6 | 6 | hepsi |
| 8 | 60 | 60 | 60 | 89 | 87 | hepsi |
| 10 | 540 | 540 | 536 | 307 | 307 | hepsi |
| 12 | 2.188 | 2.188 | 2.104 | 2.654 | 2.636 | hepsi |
| 14 | 23.346 | 23.346 | 22.520 | 18.415 | 18.415 | hepsi |
| 16 | 233.580 | 233.580 | 224.628 | 261.614 | 261.573 | hepsi |
| 18 | 4.066.100 | 4.066.099 | 3.952.780 | 3.715.838 | 3.715.838 | hepsi |

Kenar düzeyi (ilk tutan tür): $T1E =$ çift çevresel $C$'de $D = 0$ tam tek kulak; $T1 =$ bir çevresel $C$'nin $S_1$'inde tam-2 ($T1E$ dışı); $T2 =$ ancak iki kulakla.

| $n$ | $T1E$ | $T1$ | $T2$ | yok |
|---|---|---|---|---|
| 8 | 37 | 10 | 1 | 0 |
| 10 | 183 | 27 | 0 | 0 |
| 12 | 826 | 199 | 1 | 0 |
| 14 | 6.322 | 839 | 0 | 0 |
| 16 | 60.538 | 7.333 | 1 | 0 |
| 18 | 768.179 | 54.457 | 0 | 0 |

Okuma: (i) $K1^\star$ için "$D(R) = 0$ tam eşitliği" kenarların yüzde $77$–$93$'ünde çalışır ama gerekli değildir. (ii) Tek $C$'de mod 4 tanıklı ama tam-2 tanıksız tek kulak durumu yalnız $n = 16$'da $16$ çifttir. (iii) İki kulak yalnız $TL_c$ kenarlarında zorunludur. (iv) **(PE2★):** $G \neq K_4$, $e$, $e$'den geçen her çevresel $C$ için $S_2$'de tam-2 çifti vardır ($n = 6..18$'de $8.324.785$ çiftin hepsinde). İspat yoktur (**[GAP-4]**).

## 10. Açık adımlar

- **[GAP-1] (PE-çevrimli):** $C$ çevresel, $B = G - V(C)$ bir çevrim içeriyorsa tek kulak tanığı vardır ($c$ çift: $D \equiv 0$; $c$ tek: $D \equiv 1$ ve $D \equiv 3$). İki parçalı $B$ ve $\mu = 1$ durumları `proof-bipartite-bridge-with-cycle-and-theorem-3.md` ve `proof-odd-c-bridge-with-cycle.md` dosyalarında kapanmıştır; genel iki parçalı olmayan çevrimli köprüler açıktır.
- **[GAP-2]:** $C$ tek, köprü ağaç $\implies$ en çok iki kulakla iki çift kalan. Kapanıştır (bkz. `proof-odd-c-tree-bridge.md` ve §7 tarihli ek).
- **[GAP-3]:** S1-katı ($\tau = 0$) kübik ağaç etiketlemelerinin tam sınıflaması ($c \le 24$ HESAP: yalnız $c = 3, 10, 18$; her $c \equiv 2 \pmod 8$ için $F_m$ var; tam sınıflama açık).
- **[GAP-4] (PE2★):** Mod 4 yerine tam-2 farkı için ispat açık.

## 11. Hesap sınamaları özeti

- **$n = 4..18$ tüm 3-bağlantılı kübik çizgeler (`geng`):** tüm $(e, \text{çevresel } C)$ çiftleri ($n = 18$: $30.468$ çizge, $822.636$ kenar, $7.781.938$ çift); iki bağımsız programla tam uyum.
- **Kübik ağaçlar ($c = 3..18$, S1-katı $\tau = 0$):** $c = 3: 6$, $c = 10: 32$, $c = 18: 1.536$ ($3$ yörünge); öteki $c$'ler $0$. ($c \le 12$ iki bağımsız yöntemle; bağımsız denetimde $c \le 24$'e kadar genişletildi.)
- **Soyut kiraz sistemi ($\tau = 0$):** iki bağımsız programla $K = 1..4 \mapsto 4, 72, 16, 0$. ($\tau = 1, 3$: $2, 28, 8, 0$.)
- **Seyrek S1-katı etiketlemeler:** $(c, N) = (4,7), (5,8), (6,9), (6,11), (7,10), (7,13), (8,10), (8,14), (9,12), (10,12)$ — toplam $67.840$ örnekte (F1)–(F6), Lemma 3.6 ve (C0)–(C3) doğrulandı; ayrıca $58.008$ örnekte R1, R2 ve uç lemması doğrulandı.
- **Yoğun $\text{katı}_2$ (doğrudan tanım):** $\tau = 0$, $c = 4..14$: $0$; $\tau$ tek ve $c$ tek, $c = 5..9$: $0$.
- **Lemma 7.4 ve 7.6 sınamaları:** $\tau = 1, 3$, $c = 5..11$'de sırasıyla $1.096$ ve $400$ etiketleme ($3.288$ çift) doğrulandı.
- **Köprü-önce arama:** §8 tablosu; 3-bağlantılılık süzgeci ile.

Sınanamayan: Gözlem 8.2 (çevrimli, iki parçalı, S1-katı örnek bulunmadığı için).

## 12. Öteki bölümlere aktarılan temel araçlar

1. **Soyut yerel sistem yöntemi:** Ayrıklığı ağaç biçiminden bağımsız kulak aileleri için katılık koşulları yalnız sıra tipi ve mod 4 kalana bağlıdır; sonlu sayım üst sınır verir ($\tau = 0$ ve $\tau$ tek için $K \le 3$).
2. **Lemma K** (Sonuç 4.3): çift $C$, herhangi köprü, dört tek kiraz köşesi $\implies$ iki kulak tanığı.
3. **Yapı lemmaları** (§3, §6): S1-katı ağaç köprüde evre sınıfları, özel dal, $K \ge c/2 - 3$, düzgünlük (R1, R2), uçlar.
4. **Sayım lemması 7.1:** tek $c$'de iki evre sınıfı da boş değildir, $\alpha \equiv \beta \equiv 2 \pmod 3$.
5. **$F_m$ ve $TL_c$ aileleri:** tek kulağın hem çift $C$ hem tek $C$ için sonsuz sıklıkta yetmediğinin açık tanıkları.

## 13. Tarihli ek (25 Aralık 2026): (Q) İfadesi ve Lemma Q-Parite

*Not: Bu bölüm, ana Teorem A denetiminden (`audit-even-c-tree-bridge.md`) sonra eklenmiştir.*

**Lemma Q-Parite (KANITLI; $n \le 20$ HESAP: $429.864$ 3-bağlantılı kübik çizgede $3.605.694$ $(G, e, C)$ üçlüsünde $0$ ihlal).**
$G \neq K_4$ 3-bağlantılı basit kübik çizge, $e = xy \in E(G)$ hiçbir üçgende yer almayan bir kenar ve $C = x x_1 a x_2 x \subseteq G - y$ bir $4$-çevrim olsun. O zaman $F := G - V(C)$ bağlantılıdır, $S := (N_G(x_1) \cup N_G(x_2)) \cap V(F)$ boştan farklıdır ve $F$ içinde $y$'den bir $z \in S$'ye giden **tek uzunlukta basit bir yol** vardır.

**Sonuç ((Q) İfadesi; KANITLI).**
$G \neq K_4$ 3-bağlantılı kübik, $e = xy$ üçgende değil ve $x$ köşesi $e$'yi içermeyen bir $4$-çevrimdeyse $K1^\star(e)$ doğrudur: $e$'den geçen, boyları çift ve farkı tam $2$ olan iki çevrim vardır.

*İspat.*
1. **$C$ indüklenmiştir ve $F = G - V(C)$ bağlantılıdır ($|\delta_G(V(C))| = 4$).**
   $G \neq K_4$ basit kübik çizge olduğundan $|V(G)| \ge 6$ ve $|V(F)| \ge 2$'dir. $x$'in komşuları $N_G(x) = \{y, x_1, x_2\}$ ve $a \neq y$ olduğundan $xa \notin E(G)$. Eğer $x_1 x_2 \in E(G)$ olsaydı $N_G(x_1) = \{x, a, x_2\}$ ve $N_G(x_2) = \{x, a, x_1\}$ olur, $V(C)$'den dışarıya en çok $2$ kenar ($xy$ ve $a$'nın üçüncü kenarı) çıkardı; $|V(F)| \ge 2$ olduğundan bu bir 2-kenar-kesimi verir ve 3-bağlantılılıkla çelişir. Demek $C$ indüklenmiştir ve $x, x_1, x_2, a$'nın her birinin $G - V(C)$'ye tam bir kenarı vardır: $|\delta_G(V(C))| = 4$. Bu dört kenarın $G - V(C)$'deki uçları sırasıyla $y, z_1, z_2, b$ olsun ($e = xy$ üçgende olmadığından $y \notin \{z_1, z_2\}$; $z_1 = z_2$ ya da $b \in \{y, z_1, z_2\}$ olabilir). $G$ 3-kenar-bağlantılı olduğundan $G - V(C)$'nin her bağlantılı bileşeni $V(C)$'ye en az $3$ kenar gönderir; toplam kenar sayısı $4 < 6$ olduğundan $G - V(C)$ tek bileşendir: $F = G - V(C)$ bağlantılıdır ve $S = \{z_1, z_2\} \subseteq V(F)$ boştan farklıdır.
2. **Çelişki varsayımı ve blok-kesim ağacı indirgemesi ($F$ iki parçalıdır).**
   Çelişki için $F$ içinde $y$'den hiçbir $z \in S$'ye tek uzunlukta basit yol olmadığını varsayalım. $F$'nin blok-kesim ağacı $\mathcal{T}(F)$ üzerinde, $y$ ile $S$'nin köşelerini birbirine bağlayan minimal alt ağacın içerdiği tüm blokların köşe birleşimi $U \subseteq V(F)$ olsun.
   - *Her $B \subseteq U$ bloğu iki parçalıdır:* $B$, $y$'den bir $z \in S$'ye giden bir basit yol üzerindeki bir blok ve yolun $B$'ye giriş-çıkış köşeleri $u \neq v \in V(B)$ olsun. Eğer $B$ iki parçalı olmasaydı ($|V(B)| \ge 3$, 2-bağlantılı ve tek uzunlukta bir $Q$ çevrimi içerir), Menger teoremiyle $\{u, v\}$'den $V(Q)$'ya iki köşe-ayrık yol bulunur; her birini $V(Q)$ ile ilk kesişiminde keserek $V(Q)$'ya içten ayrık ($V(R_1) \cap V(Q) = \{p\}$, $V(R_2) \cap V(Q) = \{q\}$, $p \neq q$) iki köşe-ayrık yol $R_1 (u \leadsto p)$ ve $R_2 (v \leadsto q)$ elde edilir. $Q$'nun iki $(p,q)$-yayı zıt paritede olduğundan $R_1 \cdot \text{yay} \cdot R_2^{-1}$ birleşimleri $B$ içinde hem çift hem tek uzunlukta basit $(u,v)$-yolları verir. Yolun $B$ parçasını bunlardan uygun olanıyla değiştirerek $F$'de tek uzunlukta basit bir $(y,z)$-yolu elde edilir: çelişki.
   - Bir çizgedeki her çevrim tek bir blokta yer aldığından, $U$'daki tüm blokların iki parçalı olması $F[U]$'nun tek uzunlukta çevrim içermediğini ve dolayısıyla iki parçalı olduğunu verir. $y \in A$ olacak biçimde $F[U]$'nun iki-renklemesi $(A, B)$ olsun; $F[U]$ bağlantılı olduğundan ve tek $(y, z)$-yolu olmadığından $S = \{z_1, z_2\} \subseteq A$'dır.
   - *$U = V(F)$:* Eğer $F - U$ boş olmasaydı, bir $K$ bileşeni $\mathcal{T}(F)$ yapısı gereği $U$'ya tek bir kesme köşesi $v^* \in U$ ile tutunurdu. $y, z_1, z_2 \in U$ olduğundan $x, x_1, x_2$'nin $K$'ye kenarı yoktur; $K$'nin $V(C)$'ye gidebilecek tek komşusu $a$'dır. Dolayısıyla $N_G(K) \subseteq \{v^*, a\}$ olup $x \notin K \cup \{v^*, a\}$ ve $K \neq \emptyset$ iken en çok $2$ köşeli bir ayırıcı küme çıkar: $G$'nin 3-bağlantılılığıyla çelişir. Sonuç olarak $U = V(F)$, yani tüm $F$ iki parçalıdır ve $y, z_1, z_2 \in A$'dır.
3. **Mod-3 eksiklik sayımıyla çelişki.**
   $F$'nin iki-renklemesi $(A, B)$ için $d_A := |E_G(A, V(C))| = \sum_{v \in A}(3 - \deg_F(v))$ ve $d_B := |E_G(B, V(C))| = \sum_{v \in B}(3 - \deg_F(v))$ olsun. $3|A| - d_A = |E(F)| = 3|B| - d_B \implies d_A \equiv d_B \pmod{3}$. Öte yandan $d_A + d_B = |\delta_G(V(C))| = 4$ ve $xy, x_1 z_1, x_2 z_2$ kenarlarının $V(C)$ uçları farklı olduğundan bu üç farklı kenar $A$'ya düşer ($d_A \ge 3$). Dolayısıyla $(d_A, d_B) \in \{(4, 0), (3, 1)\}$ olur; ne $4 \equiv 0 \pmod 3$ ne de $3 \equiv 1 \pmod 3$ sağlanır. Çelişki.
4. **(Q) sonucunun çıkarımı.**
   (Q) hipotezindeki $x$'ten geçen ve $e = xy$'yi içermeyen $4$-çevrim $C$, $N_G(x) = \{y, x_1, x_2\}$ olduğundan zorunlu olarak $x_1, x_2$'yi içerir; dördüncü köşesi $a = y$ olsaydı $xx_1y$ üçgeni $e$'yi içerirdi, dolayısıyla $C \subseteq G - y$ sağlanır ve Lemma Q-Parite doğrudan uygulanır. Lemma Q-Parite'nin verdiği tek uzunluklu basit $(y, z)$-yolu $P \subseteq F$ (diyelim $z = z_1 \in N_G(x_1)$) alındığında,
   $$Z_1 := x x_1 z_1 P y x \quad (|Z_1| = |P| + 3), \qquad Z_2 := x x_2 a x_1 z_1 P y x \quad (|Z_2| = |P| + 5)$$
   $e = xy$'den geçen, boyları çift ve farkları tam $2$ olan iki basit çevrimdir. $\square$
