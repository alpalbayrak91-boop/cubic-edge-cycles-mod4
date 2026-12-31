HÜKÜM: Teorem 5, Teorem 6, Sonuç 7 ve Lemma 7.1 ÇÜRÜTÜLEMEDİ (yanlış $0$; küçük ve onarılmış boşluk $1$; yazım $3$); iki parçalı olmayan $\mu \ge 2$ köprüler, dosyanın söylediği gibi, açık. İnsan uzman okuması YOK.

# Tek $c$, çevrimli köprüler (Teorem 5–6): bağımsız düşman okuması

25 Aralık 2026 · TASLAK.

**Denetlenen:** `proof-odd-c-bridge-with-cycle.md` (`COMMITMENTS.sha256` özeti: `950f5c9a69734d9e1c24f23f9ea175471f0ad5904af86cf31822dd44d2d479d2`, denetimin başında ve sonunda aynı). Yazarın kodu okunmadı. İspat metni ve oradaki sayılar denetçinin kendi kodundan ÖNCE okundu: bağımsızlık kod düzeyindedir, sonucu bilmeme düzeyinde değil.

## 1. Hüküm tablosu

| ifade | etiketi | hüküm | dayanak |
|---|---|---|---|
| §1: (R), Kraft (K), $\bmod 15$ | – | DOĞRU | elle |
| §1: $Z$, $B$'nin çevrimli her $2$-kenar-bağlantılı parçasında seçilebilir | – | DOĞRU | değiştirme $Z \cup Y$-yolunun ($\theta$) içinde kalır; ayrıca $n \le 14$'te $6.697$ parça, ihlal $0$ |
| Teorem 5 | KANITLI | ÇÜRÜTÜLEMEDİ | bütün adımlar elle yeniden türetildi (§2) |
| Lemma 6.0, 6.1, 6.2, 6.3 | (KANITLI) | DOĞRU | elle; 6.3 ayrıca hesapla |
| Lemma 6.4 | (KANITLI) | BOŞLUK (küçük, onarıldı) | $(*)$ fazla genel yazılmış (§3) |
| Lemma 6.5, 6.6, 6.7 | (KANITLI) | DOĞRU | elle + hesap; iki YAZIM (§4) |
| İndirgeme 6.8, Lemma 6.9 | (KANITLI) | DOĞRU | elle + hesap |
| Teorem 6, Sonuç 7 | KANITLI | ÇÜRÜTÜLEMEDİ | yukarıdakiler + Teorem 2 |
| Lemma 7.1 | KANITLI | ÇÜRÜTÜLEMEDİ | elle; $n \le 14$'te $4.785$ köprü, ihlal $0$ |
| "C2 bu köprülerde tek kulakla, GAP-2'ye koşulsuz" | – | DOĞRU | $c$ tek; $D \equiv 1$ ve $3$ boyları $c + 3$ ve $c + 5$, yani iki farklı çift kalan |
| `[BOŞLUK-2b']` | AÇIK | doğru etiketlenmiş | bu denetimde de ispat ya da karşı örnek yok |

KOŞULLU etiketli ifade dosyada yok. Dış teorem çağrısı da yok: Lyngsie–Merker 4.3 ve 4.4, Teorem 5–6'da ve dayandıkları `proof-bipartite-bridge-with-cycle-and-theorem-3.md` içindeki Lemma 1.1, 1.3, Teorem 2'de kullanılmıyor; bu yüzden denetlenecek hipotez yok. Teorem 2'nin ispatı da burada yeniden okundu (bir $u_i$ yaprağının ayırıcı olamayacağı orada yazılı değil; $c \ge 3$ yetiyor): sorun yok.

## 2. Teorem 5, adım adım

| adım | hüküm | denetlenen nokta |
|---|---|---|
| 1(a), (b) | DOĞRU | $k \equiv 2$: $\delta$ çiftken iki yayın farkı $2$, $\delta$ tekken iki yay aynı kalan; $|p - q|$ formülü |
| 1(c), Menger | DOĞRU | $Z$ kirişsiz ve $k$ çift: $H - O$'da $E$ köşesinin tek komşusu dış komşusu, yani $s$'den çıkan yollar gerçekten bacak. Ayırıcı $z \in E$, yaprak ya da $t_A / t_{\bar{A}}$ olamıyor. $v$'den sonraki parça $S_0$ dışında, ortak $v \to a$ parçası iyi tanımlı |
| 1(c), $\{f_E, f_O\}$ | DOĞRU | $Z$'den yaprağa her yolun son $Z$ köşesinden sonrası bir bacak; kesim $G$'de en çok $2$ kenar |
| 1(c), son hesap | DOĞRU | $O$'nun bacakları $a$'nın bileşeninden ayrı bileşenlerde; $[q, p \text{ ile } p' \text{ arasında}]$ iki yayda farklı |
| 1(d), (e), (f) | DOĞRU | (f)'de $Z$, $Z'$'nün tek bir dalında; bu dal hem $E$ hem $O$ dallarını taşıyor |
| 2, $m$ paritesi, $\#\sigma - \#\rho$, $(\diamond)$, (N) | DOĞRU | $(\diamond)$'in işaretleri elle açıldı |
| 2, $O_\sigma$ ve $E_\sigma$ boş değil | DOĞRU | $\{b, b'\} = \{0, L\}$ her $O$-dalında olmak zorunda, en az üç $O$-dalı var |
| 2, (ii) türü dal var | DOĞRU | $A$'da $\rho$ yoksa $E = E_\sigma$ olduğundan istenen $p, p'$ var |
| 3 | DOĞRU | $y \pm 1$ aralığın içinde ve $\bar{A}$'da |
| 4 | DOĞRU | almaşık $\pm 1$ toplamı $\{0, \pm 1\}$; gereken $3 \pmod 5$ |

## 3. BOŞLUK (küçük, onarıldı): Lemma 6.4, $(*)$

**Yer.** "$(*)$ … öteki yan … tek elemandır, düğümün altındaki $W$ parçasının en büyüğüdür."

**Neden.** Öteki yanın $Y$ içermediği ve bütün elemanlarının düğümün altındaki $Y$'lerden büyük olduğu doğru. Tek eleman olduğu ise yalnız düğümün altındaki $W$ parçası ARDIŞIK bir aralıksa çıkar. Ardışık değilse yanlıştır: bir yanda $\{0, o + 1\}$, öteki yanda $\{o + 2, o + 4\}$ olan bir düğüm sıra koşulunu bozmaz ($o + 3$ başka yerde).

**Onarım.** "tek eleman" cümlesine "$W$ parçası ardışık bir aralıksa" eklenir: $x < x'$ öteki yanda olsaydı $x + 1 \in Y$ düğümün altında ve $x$'ten büyük olurdu. Bütün kullanımlar tek tek denetlendi: kök ($W$'nin tamamı), $(\alpha)$'da $X^0 \cup (W \setminus \max W)$, $(\beta)$'da $U \supset W$ ve $T \supset W'$: hepsinde $W$ parçası ardışık. $(\alpha)$'daki $\{\max W\}$ ve $S$'deki $\{u\}$ kullanımları $(*)$'ın yalnız "öteki yan $\subset W \cap X$" kısmına dayanıyor. Sonuç etkilenmiyor. *(Kamuya açık temiz sürümde bu onarım ve aşağıdaki üç yazım düzeltmesi `proof-odd-c-bridge-with-cycle.md` içine işlenmiştir.)*

## 4. Yazım

1. Lemma 6.7: "$x > y$ ise ($x$ tek, $y$ çift)". $\mathcal{E}$ bütünüyle $\mathcal{O}$'nun altındaysa $x$ çift, $y$ tek de olabilir. Hesap yalnız paritelerin karşıt olmasını kullanıyor; (I)'de $x > y$ hiç yok, (II)'de $o < e$ alınıyor. Etkisiz.
2. Lemma 6.6, $N = \emptyset$: "hemen ardındaki etiket dışarıdadır" cümlesi, en küçük dış etiketin $L$ olduğu durumda anlamsız. O zaman tek dış etiket vardır, $k = 2$; $k \ge 3$ bunu dışlıyor. Bir cümle eklenmeli.
3. Lemma 6.1 (A1), (A2) ve 6.2'de "$Q$ dışında etiket var" varsayımı ($k \ge 2$) yazılmalı.

## 5. Lemma 6.x için özellikle zorlanan noktalar

- 6.0: $\beta$ iki yanda ya da tek yanda; iki durum da tam. 6.3: tipler tek pariteli olunca $m$'ler aynı pariteli, $h \equiv \max + H$.
- 6.4 durum ağacı: kök $>$ / kök $<$ $(\alpha)$, $(\beta)$; $U \cap X^0$ boş / dolu; $S$'nin $2$ ve $3$ derinliği. Eksik dal bulunmadı. Mod 15: $1 + \{1, 2, 4, 8\}$ içinde $2$'nin kuvveti yalnız $2$.
- 6.6: $q_0 < n_0$, $n_0 < q_0 < y$, $q_0 > y$ ayrımı tam; T2'de $y$ tekliği $s_y = 1$'den. 6.7(II): $\tau = 1$ ve $3$ için $c_X, d_Y$ ve $h$ pariteleri yeniden hesaplandı.
- 6.8: silinen etiketler bir önek ya da sonek; sayıları $4$'ün katı ($M, x - 1, o - 1 \equiv 0$). $m \bmod 4$, tip ve $r$ korunuyor.
- 6.9: yansıma $\kappa$'yı $1$ artırır ($\kappa = 1$ seçimi geçerli); $\kappa' = 1$ bütün kirazlara yayılıyor; "hepsi tekil"de $k \equiv \tau$ ($U, V$) ve $k \equiv \tau + 2$ (çift örtü) ayrımı tam.

## 6. Yoğunluk kullanılıyor mu? EVET

Seyrek örnekler teoremleri yoğunluksuz gerçekten bozuyor; bağımsız denetim programı da buluyor. Örnek (etiket:kapı/$m \bmod 4$):
$c = 5, k = 3, \tau = 1$: $0{:}0/1,\; 1{:}1/3,\; 3{:}1/2,\; 5{:}1/3,\; 6{:}2/1$ ($2$ ve $4$ eksik). Tek $c = 5, 7, 9$'da $N = c + 2$ konumla $|Z|$ tek örnekler var; $c = 5$ ve $7$ için $N = c + 1$'de yok (önceki aramalarla uyumlu).

İspatların yoğunluğu kullandığı yerler:
- Teorem 5: iki evrenin boş olmaması (renk sayıları $(c \pm 1)/2$); Adım 2'de $b + 1$, $1$ ve $L - 1$ etiketlerinin varlığı; Adım 3'te $y \pm 1$.
- Teorem 6: 6.3 ("aradaki etiketler $Q$'dadır"), 6.5, 6.6 ("her etiket $X, Y$ ya da dışarıda"), 6.7(I), 6.9'da $1$ ve $4$ etiketleri ile "$1, 3, \dots, L' - 1$ hepsi $q$". Yukarıdaki örnek 6.3'te takılır: olağan dal $\{1, 3, 5\}$, aradaki $2$ ve $4$ hiç yok.

Demek seyrek örnekler bu ispatı çürütmüyor.

## 7. Bağımsız hesaplar

| sınama | kapsam | sonuç | yazarın sayısıyla |
|---|---|---|---|
| Kübik çizge tam taraması | $n = 8 \dots 18$ bütün $3$-bağlantılı kübik çizgeler, tek çevresel $C$, bütün $e$ | iki parçalı $945.466$, $\mu = 1$ ve $|Z|$ tek $1.075.480$, öteki $1.879.194$ çift; $D \equiv 1$ yok $0$, $D \equiv 3$ yok $0$ | aynı |
| Aynı, Lemma 7.1 | $n = 8 \dots 14$, bütün çevresel $C$ | $4.785$ köprü, ihlal $0$ | aynı |
| Tek çevrimli tam model | tek çevrimli $B$'nin TAM modeli (gerçek ağaç, (1), (2)), yoğun etiket: $c = 3 \dots 9$ bütün $k$; $c = 11, 13, 15$ bütün tek $k$ | çözüm $0$ | $c \le 15$ için önceki aramalarla uyumlu |
| Dal sınıflandırması | 6.3, 6.5, 6.6, 6.7(I): $L = 2 \dots 12$, bütün $Q$ ($0 \notin Q, L \in Q$ yansımayla), dışarıdakiler birbirinden bağımsız | BAŞKA sınıfı $0$; T2, T3, kiraz, saf hepsi çıkıyor | $L = 10, 12$ sayıları aynı |
| Adım 2–4 gevşek model | $k = 6, c = 6 \dots 13$; $k = 10, c = 11$ | $c = 10$'da her $(\varepsilon, \tau)$ için $16$, $c = 12$'de $48$, ötekilerde $0$; hepsinde (ii) türü dal var, ardışıklık/almaşma ihlali $0$; $\bmod 15$ Kraft'la $0$ | $c = 6, 8, 10$ aynı; $c = 12$ yeni |
| İndirgeme 6.9 taraması | $k = 3 \dots 11$ (tek), $L' \le 2k + 2$ | çözüm $0$ | aynı |

Duyarlılık: Tek çevrimli model seyrek etikette çözüm buluyor; dal sınıflandırması ve gevşek modelin olumlu sınıfları dolu. İndirgeme 6.9 taraması hiçbir ayarda çözüm vermedi ($L$ tek denemesi dahil); onun duyarlılığı gösterilmiş DEĞİL, ama $c \le 15$'i tek çevrimli tam model ayrıca kapsıyor.

Düzeltme kaydı: Tek çevrimli modelin ilk denetim sürümünde $\tau = 0$ (çift $c$) için parite koşulu ters yazılmıştı; çift $c = 4, 6$ seyrek satırları düzeltilmiş sürümle yenilendi. Tek $c$ satırları iki sürümde de aynı koşulu kullanıyor.

Yeniden üretilmeyenler: $n = 22, 24$ ve $c = 17, 19$ aramaları; $F_m$ ailesinin $L \le 12$ dışında kalan kısmı; "seyrek etikette olağan kapı dizileri sınırsız uzar" notu (hiçbir ispatta kullanılmıyor).

## 8. En zayıf adım

1. Lemma 6.4'ün elle durum ağacı (bulunan tek boşluk da orada) ve 6.6'nın buna bağlı $|Y| \ge 2$ kolu. Hesap desteği $L \le 12$.
2. Teorem 5'in $\mu \ge 2$ kısmı Adım 1'in (c)–(f) indirgemesine dayanıyor. Bunu sınayan tek hesap çizge-önce sayım ($n \le 18$); orada varsayım hiç gerçekleşmediğinden ara adımlar tek tek değil, yalnız sonuç sınandı.
3. Yenilik taraması ve insan uzman okuması yapılmadı.
