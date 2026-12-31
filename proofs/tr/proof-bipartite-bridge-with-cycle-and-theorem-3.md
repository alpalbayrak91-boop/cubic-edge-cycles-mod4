DURUM: KISMÎ

# İki parçalı çevrimli köprülerde tek kulak (Teorem 1–2), genel köprüde iki kulak (Teorem 3) ve tek uzunlukta çevrimli köprüler

24 Aralık 2026 · TASLAK. Bağımsız dış okuma ve insan uzman okuması yapılmadı; yazın taraması yapılmadı (öncelik iddiası yok). Etiketler: KANITLI (tam ispat bu dosyada; dış teoremler adıyla) · HESAP · SANI · [BOŞLUK].

## 0. Sonuç

| ifade | durum |
|---|---|
| **Teorem 1.** $c$ çift, $B$ bir çevrim içeriyor ve $B$ İKİ PARÇALI $\Rightarrow$ $D \equiv 0 \pmod 4$ tek kulağı var (her $n$, her $\mu$) | KANITLI ([LM] Theorem 4.3 ve 4.4 ile) |
| **Teorem 2.** $c$ tek, $B$ iki parçalı ve $B$'de $G$'ye göre çevresel, boyu $4$'e bölünen bir $Z$ var $\Rightarrow$ $D \equiv 1$ ve $D \equiv 3$ kulakları (aynı uç çiftinde) var | KANITLI (dış teorem yok) |
| **Teorem 3.** $c$ çift ve $c \ge 4\mu + 14$ ($\mu = |E(B)| - |V(B)| + 1$, $B$'nin bağımsız çevrim / çevrimsellik sayısı) $\Rightarrow$ en çok İKİ kulakla tanık var | KANITLI, Lemma K'ya dayanır (Lemma K bilgisayar destekli) |
| Sonuç 3.2. $c$ çift, $\mu = 1 \Rightarrow$ en çok iki kulakla tanık, her $c$ | KANITLI + HESAP ($c \le 16$, tek program) |
| **Önerme 4.** Tek çevrimli $B$, $|Z|$ tek, $D \equiv 0$ kulağı yok $\Rightarrow$ $|Z| \le 11$ ve en çok iki kapı dışında her dal $1$, $2$ ya da $4$ yapraklı belirli biçimde | KANITLI + HESAP (sonlu soyut sistem, iki program) |
| GAP-1, $c$ çift, $B$ iki parçalı değil (tek uzunlukta çevrim var) | **AÇIK** [BOŞLUK-1] |
| GAP-1, $c$ tek, Teorem 2 dışında kalanlar | **AÇIK** [BOŞLUK-2] |

Teorem 1 ile [BOŞLUK-1], $c$ çift hâlinin tamamıdır: $c$ çiftken GAP-1 $\Leftrightarrow$ "$B$'de tek uzunlukta çevrim varsa $D \equiv 0$ kulağı var". `proof-even-c-tree-bridge.md` içindeki Teorem A ile birlikte: $c$ çift ve $B$ iki parçalı (ağaç dahil) ise $e$'den $0$ ve $2 \pmod 4$ boylu çevrimler geçer.

[LM] = Lyngsie–Merker, *Cycle lengths modulo $k$ in large $3$-connected cubic graphs*, Adv. Comb. 2021:3 (arXiv:1904.05076); ifadeler tam metinden okundu, ispatları yeniden denetlenmedi.
- **4.3:** $G$ $2$-bağlantılı, altkübik, $x, y, z$ dışındaki her köşe derece $3 \Rightarrow$ uzunlukları $1$ ya da $2$ farklı iki $x$–$y$ yolu var.
- **4.4:** $G$ $2$-bağlantılı, tam $x_1, x_2, y, z$ derece $2$, ötekiler derece $3$; $x_1, x_2$ komşu değil ve bir $4$-çevrimin karşılıklı köşeleri değil $\Rightarrow$ uzunlukları $1$ ya da $2$ farklı iki $x_1$–$x_2$ yolu var.

## 1. Kurulum ve ortak lemmalar

$H := G - E(C)$: $B$ artı yapraklar $u_0 \dots u_L$ ($u_i$, $b_i$'ye asılı). $B$'nin her köşesi $H$'de derece $3$'tür. $d_G(W)$: $W \subset V(B)$'den çıkan kenar sayısı (yaprak kenarları dahil). $G$ $3$-kenar-bağlantılı olduğundan boş olmayan her $W \subset V(B)$ için $d_G(W) \ge 3$. "Katı$(0)$": hiçbir kulakta $D \equiv 0 \pmod 4$ değil. **Bacak**: $Z \subset B$ çevriminin bir $z_p$ köşesinden bir yaprağa, içi ve sonu $Z$ dışında yol.

**Lemma 1.1 (çevresel $Z$; KANITLI).** $B$ bir çevrim içeriyorsa $B$'de öyle bir $Z$ çevrimi var ki $G - V(Z)$ bağlantılıdır ve $Z$ kirişsizdir. Dolayısıyla her $z \in Z$'nin $Z$ dışı tek kenarı vardır, $H - V(Z)$'nin her bileşeni en az bir yaprak içerir, her yaprak $Z$'den bir bacakla, her $z$ bir bacakla erişilir.

*İspat.* $Z \subset B$'yi, $G - V(Z)$'nin $C$'yi içeren $X$ bileşeni en büyük olacak biçimde seç. Bir $z$'nin $Z$ dışı kenarı $X$'e gitmesin: kiriş ya da başka bir $Y$ bileşeni. $Y$'nin (kirişin) en az iki tutunması $y_1, y_2 \in Z$ vardır. $X$'in $Z$'de bir $x$ tutunması var ($G$ bağlantılı) ve kübiklikten $x \ne y_1, y_2$. $x$'i içeren açık $y_1$–$y_2$ yayını $Y$'den geçen yolla değiştir: $Z' \subset B$, $G - V(Z')$ içinde $X \cup \{x\}$ bağlantılı; en büyüklükle çelişir. Demek bütün $Z$ dışı kenarlar $X$'e gider, başka bileşen yoktur. $H - V(Z)$'nin yapraksız bir bileşeni $C$'ye değmezdi, yani $X$'ten ayrı olurdu. Son iki iddia $B$'nin bağlantılılığından. $\blacksquare$

**Lemma 1.2 (evre; KANITLI).** $B$ iki parçalı, $\chi$ $2$-renklemesi, $\pi(i) := \chi(b_i) + i \pmod 2$. Katı$(0)$ ise aynı evreli $i \ne j$ için $B$'deki HER $b_i$–$b_j$ yolu $|R| \equiv |i - j| + 2 \pmod 4$. ($D$ çift ve $\not\equiv 0$.) Sınıflar $A, \bar{A}$; $P$ bir sınıf, $\bar{P}$ öteki.

**Lemma 1.3 (renk sayımı; KANITLI).** $B$ iki parçalıysa, $a_\chi = b_i$'si $\chi$ renkli etiket sayısı olmak üzere $a_0 \equiv a_1 \pmod 3$.

*İspat.* $|E(B)| = 3n_0 - a_0 = 3n_1 - a_1$. $\blacksquare$

**Lemma 1.4 ($3$-kapılı bölge; KANITLI, [LM] 4.3).** $B$ iki parçalı, $W \subset V(B)$, $d_G(W) = 3$ ve $G[W]$ çevrim içeriyorsa Katı$(0)$ bozulur.

*İspat.* $W$ ve $V \setminus W$ bağlantılıdır (değilse parçalardan birinin kesimi $\le 1$). $V \setminus W$'yi $\omega$'ya büz: kübik, $3$-kenar-bağlantılı, $|W| > 1$ olduğundan üç çıkışın $W$'deki uçları farklı (ortak uç $g$ olsaydı $d_G(W \setminus \{g\}) \le 2$). Çizge basit ve $3$-bağlantılı; $G[W] = (\text{bu çizge}) - \omega$ $2$-bağlantılı, tam üç derece-$2$ köşesi var. Kenar-Menger: $W$'den $C$'ye üç kenar-ayrık yol var; üç çıkışı kullanırlar, $B \setminus W$'de köşe-ayrıktırlar (derece $3$), farklı yapraklarda biterler. Üç yaprağın ikisi $i, j$ aynı evrede. Çıkışları arasında $W$ içinde uzunlukları $1$ ya da $2$, iki parçalılıktan tam $2$ farklı iki yol var: uzunlukları $2$ farklı iki $b_i$–$b_j$ yolu. Lemma 1.2 ile çelişir. $\blacksquare$

**Lemma 1.5 (köprü kenarı; KANITLI).** $B$ iki parçalı ve çevrimli, Katı$(0)$, $|P| \ge 3$, $j \in P$ sınıfının en küçük ya da en büyük etiketi değil. O zaman $B$'nin öyle bir $f_j$ köprü kenarı (bridge) var ki $H - f_j$'nin $u_j$'yi içeren $W_j$ bileşeninde $P$'den yalnız $j$, $\bar{P}$'den en az bir yaprak var.

*İspat.* $w = b_j$. (a) $w$'nin başka bir $u_y$ yaprağı varsa $f_j = w$'nin tek $B$-kenarı, $W_j = \{w, u_j, u_y\}$. $y \in P$ olsaydı $|j - y| \equiv 2$; $P$'de, $j$ $y$ ile $k$ arasında kalacak bir $k$ var; $w$–$b_k$ yolunun boyu $\equiv |j - k| + 2$ ve $\equiv |y - k| + 2 = |j - k| + |y - j| + 2$: $|y - j| \equiv 0$, çelişki.

(b) Değilse $w$'nin iki $B$-komşusu $w_1, w_2$ var. *İddia:* $H - w - u_j$'de $\{w_1, w_2\}$'den $P \setminus \{j\}$'nin iki farklı yaprağına köşe-ayrık iki yol yoktur. Olsun; uçlar $i, k$. $i$ ile $k$, $j$'nin farklı yanlarındaysa: $w$'den uzunluklar $\equiv |j - i| + 2$ ve $\equiv |k - j| + 2$, birleşik $b_i$–$b_k$ yolunun boyu $\equiv |k - i| + 4 \equiv |k - i|$: çelişki. Aynı yandaysalar $j$'nin öteki yanından $l \in P$ al; $u_l$'den iki yolun birleşimine bir yol çek ($H$ bağlantılı; $w$'ye ancak $w_1$ ya da $w_2$'den girilir, yani önce yollardan birine değer), değdiği yolu $l$'ye çevir: yeni ayrık çiftin uçları $j$'nin iki yanında; çelişki. Menger: tek bir $v$ köşesi ayırır. $H - w - u_j$'nin her bileşeni $w_1$ ya da $w_2$'yi içerdiğinden her yaprak erişilirdir; $|P \setminus \{j\}| \ge 2$ olduğundan $v$ yaprak değildir, derecesi $3$'tür. $W_0 := \{w, u_j\} \cup \{(H - w - u_j - v)\text{'de } \{w_1, w_2\} \setminus \{v\}\text{'den erişilenler}\}$: $W_0$'dan çıkan kenarlar yalnız $v$'ye gider, $W_0$'da $P \setminus \{j\}$ yaprağı yok, $v$'nin $W_0 \cup \{v\}$ dışına en az bir kenarı var. $v$–$W_0$ kenarı bir taneyse $f_j$ o kenar, $W_j = W_0$; iki taneyse $f_j$ $v$'nin üçüncü kenarı, $W_j = W_0 \cup \{v\}$. Öteki yanda $P$'den $\ge 2$ yaprak olduğundan $f_j$ bir yaprak kenarı değildir. Son: $d_G(W_j \cap B) \ge 3$ ve çıkan kenarlar $f_j$, $w u_j$ ve $W_j$'nin öteki yaprak kenarlarıdır: en az bir yaprak daha var, $\bar{P}$'de. $\blacksquare$

**Lemma 1.6 (saf bileşenler $\Rightarrow$ küçük sınıf; KANITLI).** Lemma 1.5'in varsayımlarında $M \subset V(B)$ boş değil, $G[M]$ bağlantılı ve köprü kenarsız, yapraklar $H - M$'nin bileşenlerinde ve her bileşenin yaprakları tek evreli ("saf") olsun. O zaman $|P| \le 3$; ayrıca $|P| \ge 3$ ise $P$'nin uç olmayan $j$'si için $M \subset W_j$ ve $W_j$'nin tümleyeni $P \setminus \{j\}$'yi içerir.

*İspat.* $f_j \notin G[M]$, öyleyse $M \subset W_j$ ya da $M \cap W_j = \emptyset$. İkincide $W_j$, $H - M$'nin tek bir bileşenindedir ama iki evreden yaprak içerir: çelişki. İki farklı uç-olmayan $j, j' \in P$ olsun ($|P| \ge 4$). $U, U' := W_j, W_{j'}$ tümleyenleri; $U \supseteq P \setminus \{j\}$, $U' \supseteq P \setminus \{j'\}$. Bir bağlantılı çizgenin iki köprü kenarının yanları iç içe ya da ayrık (veya tümleyenleri ayrık) olur; $M$ iki tümleyenin de dışında ve $U \cap U' \supseteq P \setminus \{j, j'\} \ne \emptyset$, öyleyse $U \subset U'$ ya da $U' \subset U$. $U \subset U'$ ise $j' \in U \subset U'$, ama $j' \in W_{j'}$: çelişki; öteki simetrik. $\blacksquare$

## 2. Teorem 1

**Teorem 1 (KANITLI, [LM] 4.3 ve 4.4 ile).** $G$ $3$-bağlantılı kübik, $C$ çift boylu çevresel çevrim, $e \in C$, $B = G - V(C)$ iki parçalı ve bir çevrim içeriyor. O zaman $D \equiv 0 \pmod 4$ olan bir kulak vardır. (İspat $c \notin \{3, 5\}$ için geçerli.)

*İspat.* Katı$(0)$ varsay. $Z$: Lemma 1.1; $k = |Z|$ çift; konumlar $0 \dots k-1$; $E, O$: çift ve tek konumlu köşeler.

**(İ)** $z_p, z_q$'dan köşe-ayrık iki bacak aynı evreli $i, j$'ye gitsin; $\delta$, $Z$'deki bir yay. $\delta$ ve $k - \delta$ yayları aynı uçlara iki yol verir; Lemma 1.2: $k \equiv 2\delta \pmod 4$. Yani $4 \mid k$ ise $\delta$ çift, $k \equiv 2$ ise $\delta$ tek.

**Adım 1: her durumda $|A|, |\bar{A}| \le 3$.**

*Durum $4 \mid k$.* $P$ sınıfı için: $H - V(Z)$'ye, $E$'nin $Z$ dışı kenarlarına bağlı $s_E$ ve $O$'nunkilere bağlı $s_O$ ekle. $\{s_E, s_O\}$'dan $P$'ye köşe-ayrık iki yol, zıt pariteli konumlardan ayrık iki $P$-bacağı verirdi: (İ) ile çelişki. Menger: tek köşe $x$ hepsini keser. $x = s_E$: (a) $O$'dan $P$'ye bacak yok; $x = s_O$: (b) $E$'den yok; $x$ bir yaprak ya da iç köşe $v$: (c) $H$'nin tek bir $f_P$ kenarı $Z$'yi bütün $P$ yapraklarından ayırır ($x$ yaprak ise $P = \{x\}$ ve $f_P$ onun kenarı; $x = v$ ise $v$'nin, $H - v$'de $Z$'den erişilen $A_0$ kümesine giden $1$ ya da $2$ kenarı var ve $P$ tarafına en az bir kenarı var: bir taneyse $f_P$ odur, iki taneyse $f_P$ $v$'nin üçüncü kenarıdır). ($\bar{A} = \emptyset$ ise $\bar{A}$ için (c) boş olarak doğrudur, $M_{\bar{A}} = V(H)$.)
– İki sınıf da (c): $M_P := H - f_P$'nin $Z$'yi içeren bileşeni; $M_A \cap M_{\bar{A}}$ yapraksızdır ve ondan çıkan kenarlar $\subset \{f_A, f_{\bar{A}}\}$: $d_G \le 2$, çelişki.
– $P$ (c), $\bar{P}$ (c) değil: $\bar{P} = \emptyset$ ise (c) boş olarak sağlanırdı; dolayısıyla $\bar{P} \ne \emptyset$. Simetriyle $O$'dan $\bar{P}$'ye bacak yok. $o \in O$'nun bağlı olduğu $Q$ bileşeninin yaprakları (var, Lemma 1.1) yalnız $P$'de. $f_P$'nin $Z$'siz yanı bağlantılıdır, bütün $P$ yapraklarını içerir ve $H - V(Z)$'nin tek bir bileşenindedir; $Q$, $P$ yaprağı içerdiğinden o bileşen $Q$'dur. $Q$ saf $P$, öteki bileşenler saf $\bar{P}$.
– İkisi de (c) değil: her köşenin bacağı olduğundan ikisi birden (a) ya da ikisi birden (b) olamaz; $E$ yalnız bir sınıfa, $O$ yalnız ötekine ulaşır. Bütün bileşenler saf.

Lemma 1.6 ($M = V(Z)$) ile $|A|, |\bar{A}| \le 3$.

*Durum $k \equiv 2 \pmod 4$.* $\varepsilon \in \{E, O\}$ ve $P$ için $H_\varepsilon := H - (\text{öteki paritedeki } Z \text{ köşeleri})$. (İ): $\varepsilon$'den $P$'ye $H_\varepsilon$'de ayrık iki yol yok. Menger'den, yukarıdaki gibi ($x = z_p \in \varepsilon$ ise $f = z_p$'nin $Z$ dışı kenarı), ya $\varepsilon$'den $P$'ye yol yok ya da tek bir $f_\varepsilon^P$ kenarı $\varepsilon$'yi $P$'den ayırır. $F_\varepsilon := \{f_\varepsilon^A, f_\varepsilon^{\bar{A}}\}$ (var olanlar); $M_\varepsilon := H_\varepsilon - F_\varepsilon$'de $\varepsilon$'den erişilenler; $M := M_E \cup M_O$. $M \supset Z$ yapraksız, $G[M]$ bağlantılı, $M$'den çıkan her kenar $F_E \cup F_O$'da: $d_G(M) \le 4$. $d_G(M) = 3$ Lemma 1.4 ile olanaksız; öyleyse $d_G(M) = 4$, dört kenar farklı ve hepsi $M$'den çıkıyor. $G[M]$'nin köprü kenarı olsaydı iki yanın kesimleri toplamı $6$, her biri $3$ olur, $Z$'yi içeren yan Lemma 1.4 ile çelişirdi.

$R$, $H - M$'nin bir bileşeni olsun. $R$'de yaprak var (yoksa $d_G(M \cup R) \le 4 - 3 = 1$). $f_\varepsilon^P$, $M$'yi $R$'ye bağlayan bir çıkış olsun (bu kenar $F_\varepsilon$'dedir). $f_\varepsilon^P$'nin $M$'deki ucu $w \in M_\varepsilon$ olmalıdır: eğer $w \notin M_\varepsilon$ ise $w \in M_{\varepsilon'}$ ($\varepsilon' \ne \varepsilon$) olur; $w \notin Z$ olduğundan (çünkü $Z \cap M_{\varepsilon'} = \varepsilon'$, ve $f_\varepsilon^P$, $H_\varepsilon$'nin bir kenarı olduğundan $\varepsilon'$'ye bitişik olamaz) $f_\varepsilon^P$, $H_{\varepsilon'}$'nin de bir kenarıdır ve $M_{\varepsilon'}$'den dışarı çıkar, dolayısıyla $f_\varepsilon^P \in F_{\varepsilon'}$ olur; oysa $F_E \cup F_O$'nun dört kenarı birbirinden farklıdır, çelişki. Şimdi $R$'de $\bar{P}$ yaprağı olsaydı $\varepsilon$'den $M_\varepsilon$ içinden $w$'ye, $f_\varepsilon^P$ ve $R$ içinden bu $\bar{P}$ yaprağına, $f_\varepsilon^{\bar{P}}$'yi kullanmayan bir yol olurdu ($f_\varepsilon^{\bar{P}}$, $M$'nin çıkışıdır, $R$'nin içinde değildir): $f_\varepsilon^{\bar{P}}$'nin $H_\varepsilon$'de $\varepsilon$'yi $\bar{P}$'den ayırmasıyla çelişki. $R$ saf. Lemma 1.6: $|A|, |\bar{A}| \le 3$.

**Adım 2: $|P| = 3$ ise $P = \{a, a + 1, a + 2\}$.** Uç olmayan $j$ için $W_j$ tümleyeni $U$, $M$'yi (ya da $Z$'yi) içermez, bağlantılıdır, saf bir bileşendedir; yaprakları tam $\min P, \max P$. $d_G(U \cap B) = 3$; Lemma 1.4 ile $U \cap B$ çevrimsiz: $n'$ köşeli ağaç için $3n' - 2(n' - 1) = 3$, $n' = 1$. $\min P$ ve $\max P$ aynı köşeye bağlı: $0 \equiv (\max - \min) + 2$. $c \le 6$ olduğundan $\max - \min \le 5$, yani $2$.

**Adım 3: sayım.** $\bar{A} = \emptyset$ olsaydı $|A| = c \ge 4$, Adım 1 ile çelişir. $c$ çift, $c \in \{4, 6\}$. $s := A$'nın evresi; $A$'da $\chi(b_i) = s + i$, $\bar{A}$'da $s + i + 1$.
– $c = 6$: $\{0,1,2\} \mid \{3,4,5\}$. $s$ renkli: $0, 2, 3, 5$; öteki: $1, 4$. $4 \not\equiv 2 \pmod 3$: Lemma 1.3 ile çelişki.
– $c = 4$, $(3,1)$: $\{0,1,2\} \mid \{3\}$ ya da $\{1,2,3\} \mid \{0\}$: renk sayıları $(3, 1)$: çelişki.
– $c = 4$, $\{0,2\} \mid \{1,3\}$: $(4, 0)$: çelişki.
– $c = 4$, $\{0,1\} \mid \{2,3\}$ ya da $\{0,3\} \mid \{1,2\}$: bir $B$ köşesi $p$ iki yaprak taşısaydı $d_G(B \setminus \{p\}) = 3$ ve $B \setminus \{p\}$ çevrimli: Lemma 1.4. Öyleyse $B$'nin tam dört derece-$2$ köşesi var. $B$'nin köprü kenarı olsaydı yanların kesimleri $3 + 3$, biri çevrimli: Lemma 1.4. $B$ altkübik, köprü kenarsız, bağlantılı: $2$-bağlantılı. $i, i + 1$ aynı evreli olsun ($0,1$ ya da $1,2$): bütün $b_i$–$b_{i+1}$ yolları $\equiv 3 \pmod 4$; komşu değiller (boy $1$ olurdu), $4$-çevrimde karşılıklı değiller (boy $2$ olurdu). [LM] 4.4 + iki parçalılık: boyları tam $2$ farklı iki yol var; çelişki. $\blacksquare$

*Not.* Adım 1–2'nin $4 \mid k$ ve $k \equiv 2$ kısımları etiketlerin ardışıklığını kullanmaz: seyrek etiketlerde de $|A|, |\bar{A}| \le 3$, yani $c \le 6$.

**HESAP (seyrek iki parçalı arama).** İki parçalı çevrimli $B$, $|B| = 4 \dots 10$ ($\mu \le 4$), $c \le 10$, $G$ $3$-kenar-bağlantılı, etiketler $0 \dots c+2$ ($|B| \le 8$) ya da $0 \dots c+1$ ($|B| = 9, 10$): bulunan bütün katı örneklerin sınıf boyları $(2,2), (2,3), (3,3)$; $c \ge 7$'de $0$. Sınır keskin. Teorem 1'in kendisi $n \le 20$ tam sayımıyla uyumlu. $c = 5$ istisnası gerçektir ($n = 14, c = 5, \mu = 3$ örneği).

**HESAP (dört kapılı iki parçalı tarama).** Dört derece-$2$ köşeli iki parçalı $B$, $|B| \le 16$: kapıların iki çifti de "sıkı" olan $4$ örnek var ($|B| = 4, 8, 12, 16$), hepsinde çiftlerin uçları aynı renkte ve kalan $2$; Adım 3'ün zıt renkli durumu yok.

## 3. $c$ tek: Teorem 2

**Teorem 2 (KANITLI).** $C$ tek boylu çevresel, $B$ iki parçalı ve $B$'de, $G - V(Z)$ bağlantılı, kirişsiz, $|Z| \equiv 0 \pmod 4$ bir $Z$ çevrimi varsa, aynı $(i, j)$ için $D \equiv 1$ ve $D \equiv 3$ kulakları vardır; tek kulak tanığı var.

*İspat.* İki evre de boş değil: hepsi tek evrede olsaydı renk sayıları $(c \pm 1)/2$ olur, fark $1$: Lemma 1.3. Karşıt evreli $i, j$ için $D$ tektir. $\{s_E, s_O\}$'yu Adım 1'deki gibi, $A$ yapraklarını $t_A$'ya, $\bar{A}$ yapraklarını $t_{\bar{A}}$'ya birleştirerek kur. $\{s_E, s_O\}$'dan $\{t_A, t_{\bar{A}}\}$'ya köşe-ayrık iki yol olmasaydı tek bir $x$ keserdi: $x = s_E$ ya da $s_O$ olamaz (her $z$'nin bacağı var); $x = t_A, t_{\bar{A}}$ olamaz (öteki evrenin yaprağı $Z$'den erişilir); $x$ bir yaprak $u_i$ olamaz (çünkü $c \ge 3$ olduğundan başka yapraklar vardır ve $Z$'den $H - u_i$'de erişilirler); $x$ iç köşe ise (Adım 1 (c)) tek bir kenar $Z$'yi bütün yapraklardan ayırır: yapraksız yanın $d_G$'si $1$, çelişki. Öyleyse zıt pariteli konumlardan karşıt evreli $i, j$'ye ayrık iki bacak var; $\delta$ tek, iki yayın farkı $k - 2\delta \equiv 2 \pmod 4$. $\blacksquare$

**HESAP (Teorem 2 sınaması).** $|B| \le 12, c \le 9, \mu \le 5$: böyle $Z$'li $1.538$ köprü, $158.822$ iki-sınıflı evre dağılımı: ihlal $0$.

*Kalan ($c$ tek, $B$ iki parçalı).* $B$'deki bütün $G$-çevresel çevrimler $\equiv 2 \pmod 4$ ise aynı ağ argümanı yalnız şunu verir: $E$ ve $O$'nun her biri ya tek evreye ulaşır ya da tek bir kenarla bütün yapraklardan ayrılır; ikisi birden ayrılamaz ($2$-kesim) ve ikisi birden aynı tek evreye ulaşamaz. Bu iki biçim dışlanmadı: [BOŞLUK-2a].

## 4. Genel köprü: Teorem 3 (iki kulak)

**Teorem 3 (KANITLI; Lemma K'ya dayanır).** $c$ çift, $B$ herhangi bir köprü, $\mu = |E(B)| - |V(B)| + 1$ ($B$'nin bağımsız çevrim sayısı) ve $c \ge 4\mu + 14$ ise $C$'den en çok iki ayrık kulakla boyu $\equiv c + 2 \pmod 4$ olan çevrim elde edilir. ($n = 2c - 2 + 2\mu$.)

*İspat.* Katı$(0)$ varsay (yoksa tek kulak yeter). $T$, $B$'nin kapsayan ağacı; $T''$, $T + \{u_i\}$'nin bütün $u_i$'leri içeren en küçük altağacı; iç dereceler $2$ ya da $3$. $T''$ yolları $B$ yollarıdır; $d = T''$ uzaklığı, $\chi$, $T''$'nin renklemesi, sınıflar $\chi + \text{etiket}$. `proof-even-c-tree-bridge.md` içindeki Lemma 3.1, 3.2 (aynı sınıfta $d(a, b) \equiv |a - b|$; etiketi ortanca olanın ortanca köşeye uzaklığı çift) dereceyi kullanmaz, aynen geçer. $N(j)$, $T''$'de derece $2$ ise $j$ **kötü** olsun.

*Kötü sayısı $\le 2\mu$:* $b_j$'nin eksik kenarı ya $B - E(T)$'dedir (bir silinmiş kenar ucu) ya da budanmış bir $R$ parçasına gider; $R$'nin $r$ köşesi yaprak taşımaz, $3r = 2(r - 1) + 1 + (R\text{'deki silinmiş uç sayısı})$, yani $r + 1 \ge 2$ silinmiş uç $R$'dedir. Farklı kötüler farklı uçlara eşlenir; toplam uç $2\mu$. (İki yaprak taşıyan $b$'nin tek $B$-kenarı $T''$'dedir; kötü değildir.)

*Özel dal:* $j \in X$ iyi ve uç değilse, $w = N(j)$, $T'' - w$'nin öteki iki bileşeni etiketli yaprak içerir; `proof-even-c-tree-bridge.md` içindeki Lemma 3.3 ve 3.4'ün ispatları aynen geçer: birinde $X$ yaprağı yoktur ($Q(j)$), farklı $j$'lerin $Q$'ları ayrıktır.

*$Q(j)$ türleri:* (1) $Q(j)$ tek köşe $y$: $\{j, y\}$ farkı tek bir kiraz. (2) $Q(j)$'de kötü bir ($\bar{X}$-)yaprak var. (3) $Q(j)$'nin bütün yaprakları iyi ve $Q(j)$ tek köşe değil: bir $y$ yaprağının $N(y)$'si $Q(j)$'de ve derece $3$, $w$'den uzak bileşeninde etiketli yaprak var, yani $\ge 2$ yaprak. Uç olmayan bir $y$ varsa Lemma 3.3'ü $y$'ye uygula: $Q(j)$ içindeki bileşenin yaprakları $\bar{X}$'de, demek $\bar{X}$-yapraksız olan $w$ tarafıdır ve $\bar{X} \subset Q(j)$; yoksa $Q(j)$, $\bar{X}$'nin iki ucunu içerir. İki hâlde $\min \bar{X} \in Q(j)$: ayrıklıktan en çok BİR böyle $j$.

Büyük sınıf $X$ ($|X| \ge c/2$) için tek kiraz sayısı $K \ge |X| - 2 - (X\text{'teki kötüler}) - (\bar{X}\text{'deki kötüler}) - 1 \ge c/2 - 3 - 2\mu \ge 4$. `proof-even-c-tree-bridge.md` içindeki Sonuç 4.3 (Lemma K; her köprü için, dört tek kiraz köşesi) iki kulak tanığını verir. $\blacksquare$

**Sonuç 3.2.** $c$ çift, $\mu = 1$: $c \ge 18$ Teorem 3; $c = 4 \dots 16$ tek kulak zaten yeter (HESAP: `proof-even-c-tree-bridge.md` içindeki $\mu = 1$ köprü araması; $c = 17, 18$ taramasında da katı etiketleme sayısı $0$). Tek kulak, $\mu = 1$, $|Z|$ çift: her $c$ için Teorem 1.

$\mu = 2$ için $c \le 12$ aynı aramada kapalı, $c \ge 22$ Teorem 3; $n = 2c + 2 \le 20$ de kapalı; kalan $c = 14 \dots 20$, $B$ iki parçalı değil.

## 5. Tek uzunlukta çevrim: neler zorlanıyor

**Yerel denklem (KANITLI).** $|Z| = k$ tek, köşe-ayrık iki bacak $(z_p \to a)$, $(z_q \to b)$, kapıdan yaprağa boylar $m, m'$ (yaprak kenarı dahil). $|p - q|$ ve $k - |p - q|$ yaylarından tam biri $\ell$, $\ell + m + m' \equiv a - b \pmod 2$ verir ve Katı$(0)$ altında $\ell + m + m' \equiv |a - b| \pmod 4$. Yani HER ayrık bacak çifti bir denklem taşır, ama hiçbiri tek başına çelişmez (iki parçalı durumdan fark: orada iki yay da aynı denkleme girer).

**Önerme 4 (KANITLI + HESAP).** $B$ tek çevrimli, $Z$'si tek boylu, Katı$(0)$ olsun ($c$'nin paritesi serbest). $Z$'nin her $z_p$'sine asılı dal $Q_p$, yaprakları $L_p$. $0 \notin L_p$ ve $c - 1 \notin L_p$ ise ("olağan kapı") $Q_p$ şunlardan biridir: (tip 1) tek yaprak; (tip 2) $z_p$'ye komşu tek kiraz, etiket farkı tek; (tip 4) $z_p$'ye komşu bir köşeye bağlı iki tek kiraz. Ardışık olağan kapı sayısı en çok $5$'tir; dolayısıyla $0$ ve $c - 1$ farklı kapılardaysa $k \le 11$, aynı kapıdaysa $k \le 5$.

*İspat.* $|L_p| \ge 2$ olsun. $b \in \{0, c - 1\}$ ve $i, j \in L_p$ aynı dal-sınıfındaysa (dal içi uzaklık $\equiv i - j$) $b$'ye aynı yay kullanılarak üç çift de yerel denklemi sağlar: ortanca kuralı (etiketi ortanca olanın üçlünün ağaç ortancasına uzaklığı çift) geçerlidir.

$j \in L_p$, $w = N(j)$, $D_j$: $w$'nin $Z$'den uzak öteki dalı. $D_j$'de $j$'nin sınıfından $i$ olsa: $i < j$ ise $(i, j, c - 1)$, $i > j$ ise $(0, j, i)$ üçlüsünde $j$ ortanca etiketli ve $w$ ortanca köşe, uzaklık $1$: çelişki. Demek $D_j$ hep karşı sınıftan; $|D_j| \ge 2$ olsa içinde aynı sınıftan bir $\{y < y'\}$ kirazı olur ve $(0, y, y')$ aynı çelişkiyi verir. Yani her yaprak karma (farkı tek) kirazdadır. İki kirazın ebeveynleri $p, p'$, $Z$ ile ortancaları $\nu$: her kirazda iki sınıf da vardır; aynı sınıftan $x \in p, x' \in p'$ için $b = 0$ küçük olanın, $b = c - 1$ büyük olanın $\nu$'ye uzaklığını çift yapar: $d(p, \nu)$ ve $d(p', \nu)$ tek.

$p$'den $Z$'ye giderken uzaklığı $2$ olan köşe $u$ dalda olsaydı (derece $3$), $u$'nun yan dalı tek bir yaprak olamaz (olsaydı $D_j$ bu yan dalın komşu dalı olur ve $\ge 2$ yapraklı olup her yaprağı bir karma kirazda olacağından çelişirdi; dolayısıyla yan dalda en az bir karma kiraz vardır). Bu durumda $d(p, u) = 2$ çift olurdu: çelişki. Demek $p$ dalın köküdür ya da köke komşudur. Tipler çıkar.

*Koşu sınırı (HESAP).* Koşullar yalnız kapı farkına, $k \bmod 4$'e, etiketlerin sırasına ve $\bmod 4$ kalanlarına bağlıdır; sonlu sistem. $N = 6$ ardışık olağan kapı için çözüm yok (etiketler seyrek olsa bile), $k \equiv 1, 3$: iki bağımsız programla doğrulandı — birinci program kapı sırasıyla geri izleme (tipler 1, 2, 4), ikinci program etiket sırasıyla (tip 4 yerine onun zorunlu alt parçası olan derinliği $3$ tek kiraz). $N = 5$'te çözüm var; hepsinde beş kapının en az dördü tip 1 (Petersen dizilimi ve onun tek kapısı kirazlı biçimleri). Tip 4'lü $N = 4, 5$ satırları yalnız birinci programda; $N = 6$ yokluğu iki programda. $\blacksquare$

**Sonuç (yerel).** $B$ herhangi, $Z \subset B$, $|Z| \ge 7$ tek ve $Z$'nin ardışık altı köşesi doğrudan $C$'ye bağlıysa $D \equiv 0$ kulağı vardır (aynı hesap, yalnız tip 1; $0$ ve $c - 1$ koşulu gerekmez).

## 6. Kaçan yapılar (tam olarak nerede duruyor)

**[BOŞLUK-1] $c$ çift, $B$'de tek uzunlukta çevrim.** İki parçalı ispatın üç dayanağı burada yok: evre küresel değil; $k$ tekken bir bacak çiftinin iki yayı farklı pariteli olduğundan (İ) yok; [LM] 4.3/4.4'ün "$1$ ya da $2$ farklı" yolları $1$ farkla kaçabilir.

Kaçış gerçektir, uydurma değil: **yoğunluk (etiketlerin $0 \dots c-1$ oluşu) atılırsa $c$ çiftken de katı örnekler var** ($G$ $3$-kenar-bağlantılı, $|B| \le 9$, etiketler $0 \dots c+3$):
- $c = 4, \mu = 1$: üçgen + bir köşesine asılı karma kirazlı dal: $B =$ `CV`, etiketli kapılar (köşe:etiket) $0{:}1,\; 1{:}0,\; 1{:}5,\; 2{:}4$.
- $c = 4, \mu = 2$: $B =$ `EQjO`, $1{:}0,\; 2{:}2,\; 3{:}4,\; 4{:}6$. · $c = 6, \mu = 1$: $B =$ `ECpo`, $0{:}0,\; 1{:}5,\; 2{:}2,\; 2{:}9,\; 3{:}6,\; 4{:}7$.
- $c = 7$: `F?osW`; $c = 8, \mu = 1$: `G?aJCc`, $1{:}0,\; 1{:}1,\; 2{:}4,\; 2{:}5,\; 3{:}6,\; 3{:}9,\; 4{:}7,\; 5{:}11$.

Yoğun etiketle aynı aralıkta yalnız $c = 5, \mu = 1$ (Petersen türü $2$ köprü) var. Demek [BOŞLUK-1]'in her ispatı yoğunluğu kullanmak zorunda; Teorem 1 kullanmıyor (yalnız $c \le 6$'da kullanıyor).

Tek çevrimli hâlde kaçan yapı: $0$'ı ya da $c - 1$'i taşıyan en çok iki BÜYÜK dal, içinde iç içe karma kirazlı uzun omurga ($F_m$ türü), $Z$'nin öteki ($\le 10$) kapısı küçük. Bu omurganın $c$'ye göre dönemli davranışı ($F_m$'de $c \to c + 8$) kapatılmadı; HESAP: $c \le 18$'de örnek yok.

**[BOŞLUK-2] $c$ tek.** (a) $B$ iki parçalı, bütün $G$-çevresel çevrimler $\equiv 2 \pmod 4$ (§3 sonu); (b) $B$ iki parçalı değil: tek uzunlukta çevrimli ve $2$-bağlantılı $B$ kısmi teoremleri denendi, KANITLANMADI.

Bu boşlukların hiçbirinde yoğun etiketli karşı örnek bilinmiyor ($n \le 20$ tam sayım ve köprü-önce arama, bkz. `proof-even-c-tree-bridge.md` §8).

## 7. Ağaç lemmalarının $B - f$'ye geçişi

`proof-even-c-tree-bridge.md` içindeki ağaç lemmalarının genel köprüye geçişi:
- Lemma 3.1, 3.2, 3.7: aynen geçer (derece kullanılmıyor).
- Lemma 3.3, 3.4: $N(j)$ kapsayan ağaçta derece $3$ ise aynen geçer.
- Lemma 3.5: $Q(j)$'de kötü yaprak yoksa aynen geçer.
- Lemma 3.6: $K \ge c/2 - 3 - 2\mu$ (Teorem 3).
- Lemma 4.1, Lemma K: her köprüde zaten geçerli.

---

*Not:* Bu kamuya açık temiz sürüm, ilgili denetim raporundaki (`audit-bipartite-bridge-with-cycle.md`) bir küçük boşluk onarımını (Teorem 1 Adım 1, $k \equiv 2 \pmod 4$ durumunda $R$'nin saflığında $w \in M_\varepsilon$ gerekçesi) ve dört küçük yazım düzeltmesini (Adım 1 $4 \mid k$ orta durumunda $\bar{P} \ne \emptyset$, Teorem 2'de $x \ne u_i$, Teorem 3'te $\mu = |E(B)| - |V(B)| + 1$ tanımı, Önerme 4'te yan dalın tek yaprak olamaması) doğrudan ispatın içine işler.
