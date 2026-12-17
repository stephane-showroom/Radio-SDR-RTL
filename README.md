# Chaîne SDR RTL2832U + R828D

15 décembre 2026 — Stéphane Gonzalez

## 0. Vue d'ensemble

Une clé RTL-SDR enchaîne trois étages : un **front-end** passif (protection, alimentation d'antenne, aiguillage de bande), un **tuner R828D** qui ramène le signal RF vers une fréquence intermédiaire (FI) basse, et le **RTL2832U** qui numérise la FI, la transpose en bande de base I/Q puis l'envoie en USB. En mode SDR, toute la démodulation DVB-T du RTL2832U (FFT, égalisation, FEC) est **court-circuitée** : seuls ADC $\rightarrow$ DDC $\rightarrow$ Resampler $\rightarrow$ USB servent.

![Synoptique annoté de la chaîne SDR](img/synoptique_SDR.png)

Synoptique annoté. Les chapitres 2 à 5 suivent sa numérotation : **F0** référence d'horloge TCXO 28,8 MHz commune, **F1** front-end (F1.1 à F1.6), **F2** tuner R828D (F2.1 à F2.4), **F3** RTL2832U (F3.1 à F3.14), avec un sous-chapitre Digital Down Conversion pour F3.4, F3.5 et F3.6. Dans F2, la numérotation part de la PLL (F2.1) et remonte vers l'entrée RF (F2.4) ; le signal, lui, traverse F2.4 $\rightarrow$ F2.3 $\rightarrow$ F2.2. L'ADC principal (F3.2) est un ADC 8 bits.

### Paramètres clés à retenir

| Grandeur | Valeur | Source |
| --- | --- | --- |
| Quartz / horloge de référence | 28,8 MHz (fondamental) | Datasheet §12.4 |
| Tolérance quartz spécifiée | ±30 ppm stabilité, ±30 ppm tolérance | Datasheet tableau 38 |
| Tolérance de suivi du démodulateur DVB-T | ±100 ppm | Datasheet §9.10 |
| Fréquence d'échantillonnage de l'ADC | 28,8 MHz ($f_s$ ADC = $f_{crystal}$) | Datasheet §9.3 / 9.9 |
| FI supportées (DVB-T) | 36,125 / 36,167 MHz, 4,57 MHz (low-IF), Zero-IF | Datasheet §1, §7.1 |
| FI utilisée par le R82xx en mode SDR | 3,57 MHz | librtlsdr (`R82XX_IF_FREQ`) |
| Débit I/Q en sortie USB (mode SDR) | 2,4 MS/s typique, 3,2 MS/s max | librtlsdr |
| Format des échantillons USB | 8 bits non signés, I/Q entrelacés | librtlsdr |
| Consommation | 7 mA sur 3,3 V, 202 mA sur 1,2 V | Datasheet tableau 36 |

### Conventions de la note

- $f_{xtal} = 28{,}8\ \mathrm{MHz}$ : fréquence du quartz, égale à la fréquence d'échantillonnage de l'ADC.
- $f_{IF}$ : fréquence intermédiaire en sortie tuner ; $f_{IF\_D}$ : la même après sous-échantillonnage.
- $f_s$ : débit d'échantillons complexes en sortie (mode SDR).
- $R_s$ : débit symbole (baud) ; $T = 1/R_s$ : durée symbole.
- Chaque sous-fonction est décrite en quatre temps : **rôle**, **fonctionnement**, **équations / registres**, **dimensionnement** (ce qu'il faut calculer ou vérifier).

Les valeurs marquées « librtlsdr » ne figurent pas dans la datasheet ; elles proviennent du pilote open source rtl-sdr, qui configure la puce pour le mode SDR.

## 1. Rappels théoriques indispensables au dimensionnement

### 1.1 Signal complexe I/Q

Tout signal modulé réel peut s'écrire avec une amplitude $A(t)$ et une phase $\varphi(t)$ variables autour d'une porteuse $f$ :

$$
s(t) = A(t)\cos\left[2\pi f t + \varphi(t)\right]
$$

En développant le cosinus d'une somme, on fait apparaître deux composantes en quadrature :

$$
s(t) = \underbrace{A(t)\cos\varphi(t)}_{I(t)}\cos(2\pi f t) - \underbrace{A(t)\sin\varphi(t)}_{Q(t)}\sin(2\pi f t)
$$

L'enveloppe complexe regroupe $I$ et $Q$ en un seul nombre, et le signal réel en est la partie réelle après remontée sur porteuse :

$$
z(t) = I(t) + jQ(t) = A(t)\,e^{j\varphi(t)} \qquad s(t) = \mathrm{Re}\left\{ z(t)\,e^{j2\pi f t} \right\}
$$

- **I (In-phase)** : projection sur le cosinus de référence.
- **Q (Quadrature)** : projection sur le sinus, déphasé de 90°.
- Amplitude : $A = \sqrt{I^2 + Q^2}$.
- Phase : $\varphi = \mathrm{atan2}(Q, I)$, définie sur $]-\pi, \pi]$. On utilise $\mathrm{atan2}$ et non $\arctan(Q/I)$, qui ne distingue pas les quadrants.

**Intérêt pour le dimensionnement** : $z(t)$ ne contient que la bande utile, sans porteuse. Son spectre n'est pas symétrique, ce qui permet de distinguer les fréquences positives et négatives autour de 0 Hz.

### 1.2 Transposition de fréquence (mixing)

Multiplier le signal à $f_c$ par un oscillateur local (OL) à $f_{LO}$ produit la somme et la différence des fréquences :

$$
\cos(2\pi f_c t)\cdot\cos(2\pi f_{LO} t) = \tfrac{1}{2}\cos\big(2\pi (f_c - f_{LO})t\big) + \tfrac{1}{2}\cos\big(2\pi (f_c + f_{LO})t\big)
$$

- Le terme $\lvert f_c - f_{LO}\rvert$ est la fréquence utile ramenée (FI ou bande de base).
- Le terme $f_c + f_{LO}$ est éliminé par un filtre passe-bas (LPF).
- **Fréquence image** : avec un mélangeur réel, un signal à $f_{LO} - f_{IF}$ tombe aussi à $f_{IF}$. Il doit être filtré avant le mélangeur (ou rejeté par un mélangeur à réjection d'image).
- Avec un mélange complexe par $e^{-j2\pi f_{LO} t}$, il n'y a qu'un seul terme $f_c - f_{LO}$ : c'est ce que fait le DDC du RTL2832U (F3.4).

### 1.3 Échantillonnage : Nyquist-Shannon

Pour échantillonner sans repliement (aliasing), il faut distinguer deux cas :

| Cas | Condition sur $f_s$ | Exemple dans la chaîne |
| --- | --- | --- |
| Signal réel de 0 à $f_{max}$ | $f_s > 2 \cdot f_{max}$ | ADC du RTL2832U sur la FI réelle |
| Signal complexe I/Q de bande $B$ ($-B/2$ à $+B/2$) | $f_s \ge B$ (complexe) | Sortie USB I/Q du mode SDR |
| Signal réel passe-bande (sous-échantillonnage) | $f_s > 2 \cdot B$, bande sans chevauchement d'une zone de Nyquist | FI 36 MHz échantillonnée à 28,8 MHz |

En pratique on prend une marge : $f_s \approx 1{,}25$ à $2 \times B$ en complexe, pour laisser de la place aux flancs du filtre anti-repliement et aux dérives de fréquence.

### 1.4 Débit binaire, débit symbole et bande occupée

- **Débit binaire** $R_b$ (bit/s) : nombre de bits utiles transmis par seconde.
- **Débit symbole** $R_s$ (baud) : nombre de changements d'état (amplitude, phase, fréquence) par seconde.
- Pour une modulation à $M$ états : $R_s = R_b / \log_2(M)$. BPSK : 1 bit/symbole ; QPSK : 2 ; 8PSK : 3 ; 16QAM : 4.

Avec un filtre de mise en forme en cosinus surélevé (raised cosine) de facteur de retombée (roll-off) $\alpha$, la bande occupée vaut :

$$
B_{utile} \simeq R_s\,(1 + \alpha) \qquad 0 \le \alpha \le 1
$$

$\alpha$ n'est pas une marge d'observation : c'est l'excès de bande du filtre d'émission par rapport à la bande minimale de Nyquist ($R_s$). Valeurs typiques : 0,2 à 0,35.

**Exemple** : QPSK à 200 kbit/s, $\alpha = 0{,}35 \rightarrow R_s = 100\ \mathrm{kBd} \rightarrow B = 100\ \mathrm{kHz} \times 1{,}35 = \mathbf{135\ \mathrm{kHz}}$. En I/Q complexe, $f_s \ge 135\ \mathrm{kHz}$ suffit théoriquement ; avec 4 échantillons par symbole pour la synchronisation, on vise $f_s = 400\ \mathrm{kS/s}$.

### 1.5 Modulations numériques : types et obtention des symboles

Une modulation numérique fait varier une caractéristique d'une porteuse (amplitude, fréquence ou phase) pour transporter des bits. Un **symbole** est l'état choisi pendant une durée $T$ ; avec $M$ états possibles, il porte $k = \log_2(M)$ bits.

![Porter des bits sur une sinusoïde : ASK, FSK, BPSK, QPSK et 16-QAM](img/fig_modulations_temps.png)

#### Les familles de modulation

| Famille | Ce qui varie | Variantes | Bits par symbole | Points forts / points faibles | Exemples d'usage |
| --- | --- | --- | --- | --- | --- |
| ASK / OOK | Amplitude | OOK (tout ou rien), 2-ASK, M-ASK | 1 (OOK) | Très simple ; sensible au bruit et aux variations de niveau | Télécommandes et capteurs ISM 433 MHz |
| FSK | Fréquence | 2-FSK, 4-FSK, MSK, GFSK | 1 à 2 | Amplitude constante (amplificateur non linéaire possible), robuste ; peu efficace en bande | Bluetooth (GFSK), radiomessagerie, radiosondes |
| PSK | Phase | BPSK, QPSK, 8PSK, DBPSK | 1 à 3 | Bonne robustesse au bruit ; demande une récupération de porteuse | GPS (BPSK), DVB-S (QPSK), liaisons satellites |
| QAM | Amplitude et phase | 16-QAM, 64-QAM, 256-QAM | 4 à 8 | Très efficace en bande ; demande un SNR élevé | DVB-T, câble, Wi-Fi, 4G |

- **ASK / OOK** : le bit module l'amplitude. En OOK, « 1 » = porteuse émise, « 0 » = silence.
- **FSK** : le bit choisit la fréquence, $f_0$ ou $f_1$. En MSK, l'écart entre les deux fréquences vaut $1/(2T)$, le minimum pour qu'elles restent orthogonales sur un symbole ; la GFSK lisse en plus les transitions par un filtre gaussien pour réduire la bande occupée.
- **PSK** : le bit (ou le groupe de bits) choisit la phase. L'amplitude reste constante.
- **QAM** : on choisit à la fois l'amplitude et la phase, ce qui revient à choisir indépendamment $I$ et $Q$ sur une grille.

#### Constellations

Chaque symbole est un nombre complexe $s = I + jQ$, représenté par un point du plan I/Q (chapitre 1.1). Son amplitude vaut $\sqrt{I^2 + Q^2}$ et sa phase $\mathrm{atan2}(Q, I)$.

![Constellations OOK, BPSK, QPSK, 8PSK, 16-QAM et 64-QAM](img/fig_constellations.png)

- **Normalisation** : on règle les points pour que l'énergie moyenne par symbole vaille 1. QPSK : $(\pm 1 \pm j)/\sqrt{2}$ ; 16-QAM : niveaux $\{\pm 1, \pm 3\}/\sqrt{10}$ ; 64-QAM : niveaux $\{\pm 1, \pm 3, \pm 5, \pm 7\}/\sqrt{42}$.
- **Distance minimale entre points** (énergie moyenne = 1) : BPSK 2 ; QPSK 1,41 ; 16-QAM 0,63 ; 64-QAM 0,31. Plus les points sont serrés, plus il faut de SNR pour ne pas les confondre (tableau du chapitre 6.1).
- **Codage de Gray** : deux points voisins ne diffèrent que d'un bit. L'erreur la plus probable (confondre deux voisins) ne coûte alors qu'un seul bit.

#### Obtenir les symboles à l'émission

1. **Regrouper les bits** par paquets de $k = \log_2(M)$ bits.
2. **Mapping** : chaque paquet est converti en un point $(I, Q)$ par une table de correspondance (codage de Gray). En 16-QAM, chaque axe porte 2 bits : `00` $\rightarrow -3$, `01` $\rightarrow -1$, `11` $\rightarrow +1$, `10` $\rightarrow +3$.
3. **Mise en forme** : un filtre en racine de cosinus surélevé (roll-off $\alpha$) transforme la suite de points en signaux continus $I(t)$ et $Q(t)$. La bande occupée vaut $B \approx R_s \cdot (1 + \alpha)$ (chapitre 1.4).
4. **Modulateur IQ** : $s(t) = I(t)\cos(2\pi f_c t) - Q(t)\sin(2\pi f_c t)$ (chapitre 1.1).

**Exemple QPSK** : les bits `1 0 1 1 0 0` donnent les paquets « 10 », « 11 », « 00 ».

| Paquet | Phase | Symbole $(I, Q)$ |
| --- | --- | --- |
| 10 | $-45^\circ$ | $(+1, -1)/\sqrt{2}$ |
| 11 | $-135^\circ$ | $(-1, -1)/\sqrt{2}$ |
| 00 | $+45^\circ$ | $(+1, +1)/\sqrt{2}$ |

#### Retrouver les symboles à la réception

1. **Transposition en bande de base I/Q** : tuner (F2) puis DDC (F3.4 à F3.6).
2. **Filtre adapté** : le même filtre en racine de cosinus surélevé ; il maximise le SNR et, combiné au filtre d'émission, annule l'interférence entre symboles aux bons instants.
3. **Synchronisation du rythme** : prendre un échantillon par symbole, au centre de l'œil (F3.8).
4. **Correction de fréquence et de phase porteuse** : la constellation cesse de tourner (F3.8).
5. **Décision** : choisir le point de la constellation le plus proche, puis relire ses bits dans la table inverse ; ou calculer des décisions souples (F3.11).

Cas sans constellation exploitable :

- **ASK / OOK** : on compare l'enveloppe $\sqrt{I^2 + Q^2}$ à un seuil.
- **FSK** : on mesure la fréquence instantanée à partir de la rotation de phase entre deux échantillons I/Q successifs, $\Delta\varphi = \arg(z[n] \cdot z^*[n-1])$, puis on compare à zéro (au-dessus = $f_1$, en dessous = $f_0$).

### 1.6 OFDM : sous-porteuses de données et sous-porteuses pilotes

L'OFDM (Orthogonal Frequency Division Multiplexing) n'envoie pas un seul signal rapide, mais des milliers de signaux lents en parallèle, chacun sur sa propre sous-porteuse. Chaque sous-porteuse transporte un symbole (QPSK ou QAM) par symbole OFDM.

- **Orthogonalité** : les sous-porteuses sont espacées de $\Delta f = 1/T_u$, $T_u$ étant la durée utile d'un symbole OFDM. Au sommet de chacune, toutes les autres passent par zéro : elles se chevauchent sans se gêner (illustration ①).
- **Réalisation** : l'émetteur calcule une IFFT sur les $N$ symboles à envoyer ; le récepteur fait une FFT (F3.9) pour les séparer.
- **Pourquoi** : chaque sous-porteuse est très lente ($T_u = 896\ \mu\mathrm{s}$ en mode 8k). Un écho de quelques dizaines de $\mu\mathrm{s}$ ne déborde que sur l'intervalle de garde (F3.9). Un évanouissement sélectif n'affecte que quelques sous-porteuses, corrigées une à une (F3.10) et par le code correcteur (F3.12).

![OFDM : spectre des sous-porteuses et grille temps-fréquence DVB-T](img/fig_ofdm.png)

#### Les quatre types de sous-porteuses DVB-T

| Type | Rôle | Position | Modulation | Nombre par symbole (2k / 8k) |
| --- | --- | --- | --- | --- |
| Données | Transportent le flux MPEG-2 après codage | Toutes les porteuses restantes | QPSK, 16-QAM ou 64-QAM, la même pour toutes, choisie par l'opérateur (option hiérarchique possible) | 1 512 / 6 048 |
| Pilotes continus | Synchronisation : écart de porteuse entier, phase commune, écart d'horloge | Mêmes indices à chaque symbole (liste fixée par la norme) | BPSK renforcée : amplitude $\pm 4/3$, signe connu | 45 / 177 |
| Pilotes dispersés | Estimation du canal, donc égalisation (F3.10) | Une porteuse sur 12, décalée de 3 à chaque symbole (motif répété tous les 4 symboles) | BPSK renforcée : amplitude $\pm 4/3$, signe connu | $\approx 142$ / $\approx 568$ |
| TPS | Annoncer les paramètres (mode, intervalle de garde, constellation, rendement) | Indices fixes | DBPSK : toutes les TPS d'un symbole portent le même bit ; une trame de 68 symboles forme un message | 17 / 68 |

- **Pilotes renforcés** : leur amplitude de $4/3$ (+2,5 dB en puissance) les rend plus fiables que les données. Leur signe suit une séquence pseudo-aléatoire connue du récepteur, qui sait donc exactement ce qu'il doit recevoir.
- **Pourquoi BPSK pour les pilotes et QAM pour les données** : les pilotes doivent être exploitables avant que le canal soit connu, donc avec la modulation la plus robuste. Pour les données, l'opérateur arbitre entre débit et robustesse : QPSK pour la réception mobile, 64-QAM pour la réception fixe sur antenne de toit.

| Constellation des données (8 MHz, GI = 1/4, mode 8k) | Rendement du code | Débit utile |
| --- | --- | --- |
| QPSK | 1/2 | 4,98 Mbit/s |
| 16-QAM | 1/2 | 9,95 Mbit/s |
| 64-QAM | 2/3 | 19,91 Mbit/s |

#### « Aligner les symboles » : qui fait quoi

| Besoin | Moyen utilisé | Fonction |
| --- | --- | --- |
| Trouver le début de chaque symbole (fenêtre FFT) | Corrélation sur le préfixe cyclique | F3.8 |
| Corriger l'écart de porteuse, partie fractionnaire | Phase de la corrélation sur le préfixe cyclique | F3.8 |
| Corriger l'écart de porteuse, partie entière | Positions connues des pilotes continus | F3.8 |
| Corriger l'écart d'horloge d'échantillonnage | Pente de la phase des pilotes continus selon l'indice de porteuse | F3.8, F3.7 |
| Corriger le canal sur chaque porteuse | Pilotes dispersés, puis interpolation | F3.10 |
| Connaître les paramètres de démodulation | Décodage des TPS | F3.10 |

## 2. F0 — Référence d'horloge TCXO 28,8 MHz (1 ppm)

Une seule référence de 28,8 MHz cadence les deux PLL de la clé : celle du tuner (F2.1), qui fabrique l'oscillateur local, et celle du RTL2832U (F3.1), qui fabrique l'horloge d'échantillonnage de l'ADC. Conséquence directe : l'erreur sur la fréquence porteuse et l'erreur sur la cadence d'échantillonnage ont la même valeur en ppm.

- **Rôle** : fournir une fréquence de référence stable et précise à toute la chaîne.
- **Principe du TCXO** (Temperature Compensated Crystal Oscillator) : un oscillateur à quartz dont la dérive en température est compensée (réseau de correction qui ajuste la fréquence selon la température mesurée). On obtient une précision de l'ordre du ppm, contre plusieurs dizaines de ppm pour un quartz non compensé.
- **ppm (partie par million)** : 1 ppm = 1 Hz d'écart par MHz.

$$
\Delta f_{porteuse} = \varepsilon_{ppm} \times 10^{-6} \times f_{RF} \qquad f_{s,\,r\acute{e}elle} = 28{,}8\ \mathrm{MHz} \times \left(1 + \varepsilon_{ppm} \times 10^{-6}\right)
$$

| Référence | Écart à 433,92 MHz | Écart à 1090 MHz |
| --- | --- | --- |
| TCXO 1 ppm | 434 Hz | 1,09 kHz |
| Quartz ±30 ppm (spéc. datasheet RTL2832U) | 13,0 kHz | 32,7 kHz |

- **Exigences quartz côté RTL2832U (datasheet tableau 38)** : 28,8 MHz en mode fondamental, stabilité et tolérance ±30 ppm, capacité de charge 20 pF, $C_0 \le 5\ \mathrm{pF}$, $\mathrm{ESR} \le 30\ \Omega$, rapport cyclique 40–60 %. Un oscillateur externe (TCXO) peut attaquer directement la broche XI. Le démodulateur DVB-T tolère ±100 ppm grâce à son suivi de timing.
- **Choix de la source** : les GPIO1 et GPIO5 du RTL2832U sont lus au démarrage pour sélectionner la source d'horloge (0 = 28,8 MHz).

**Dimensionnement** :

- **Écart de porteuse** : $\Delta f = \varepsilon \cdot 10^{-6} \cdot f_{RF}$, à comparer à la bande du signal et à la plage d'acquisition de la boucle de porteuse (F3.8).
- **Écart d'échantillonnage** : la même erreur $\varepsilon$ décale le débit en sortie du resampler (F3.7) et la cadence symbole vue par le synchroniseur (F3.8).
- **Distribution** : une source unique alimente deux PLL ; soigner le routage (pistes courtes, éloignées de l'entrée RF), car les harmoniques de 28,8 MHz peuvent apparaître comme raies parasites dans le spectre reçu.
- **Stabilité** : laisser le TCXO atteindre sa température de fonctionnement avant une mesure fine ; corriger l'écart résiduel par la valeur de ppm de librtlsdr.

## 3. F1 — Front-end

Le front-end ne modifie pas l'information : il capte, protège, alimente et aiguille le signal vers la bonne entrée du tuner. Son critère principal est la **perte d'insertion**, car chaque dB perdu avant le LNA (F2.4) s'ajoute directement au facteur de bruit du récepteur.

### F1.1 — Antenne RF

- **Rôle** : convertir le champ électromagnétique en tension, sous une impédance de $50\ \Omega$.
- **Principe** : une antenne résonne quand sa longueur électrique est une fraction de la longueur d'onde $\lambda = c / f$. Un monopôle quart d'onde mesure $L \approx \lambda/4$ (17,3 cm à 433,92 MHz, environ $0{,}95 \times \lambda/4$ en pratique à cause du facteur de raccourcissement).
- **Dimensionnement** : bande couverte, ROS (VSWR) dans la bande, gain (dBi), polarisation. La puissance reçue se calcule par l'équation de Friis : $P_r = P_e + G_e + G_r - 20\log_{10}(4\pi d/\lambda)$ (en dB).

#### Bilan de liaison : équation de Friis (transmission)

La puissance reçue est égale à la puissance émise, plus les gains des deux antennes, moins la perte due à la distance. On l'écrit en dB pour transformer les multiplications en additions.

1. **L'émetteur rayonne dans toutes les directions** : une puissance $P_e$ se répartit sur une sphère de surface $4\pi d^2$. L'antenne d'émission de gain $G_e$ concentre cette puissance dans une direction.
2. **L'antenne de réception capte une surface équivalente** (ouverture effective) $A_r$, proportionnelle à son gain $G_r$ et à $\lambda^2$.
3. **La puissance reçue est le produit des deux**.

$$
S = \frac{P_e\,G_e}{4\pi d^2} \qquad A_r = \frac{G_r\,\lambda^2}{4\pi} \qquad P_r = S \cdot A_r = P_e\,G_e\,G_r \left(\frac{\lambda}{4\pi d}\right)^2
$$

4. **Passage en dB** : $10\log_{10}$ transforme les produits en sommes ; le terme au carré donne $20\log_{10}$, et l'inverser change le signe.

$$
P_r\,[\mathrm{dBm}] = P_e\,[\mathrm{dBm}] + G_e\,[\mathrm{dBi}] + G_r\,[\mathrm{dBi}] - \underbrace{20\log_{10}\left(\frac{4\pi d}{\lambda}\right)}_{FSPL}
$$

- $P_e$ et $P_r$ en dBm (0 dBm = 1 mW) ; $G_e$ et $G_r$ en dBi (gain par rapport à une antenne isotrope).
- **FSPL** (Free Space Path Loss, affaiblissement en espace libre) : 20 et non 10, car la puissance décroît en $1/d^2$ ; doubler la distance coûte 6 dB.
- $\lambda$ apparaît parce qu'à gain égal, une antenne capte une surface plus petite quand la fréquence monte. Ce n'est pas l'air qui atténue davantage les hautes fréquences.

Forme pratique, $d$ en km et $f$ en MHz :

$$
FSPL\,[\mathrm{dB}] = 20\log_{10}(d_{km}) + 20\log_{10}(f_{MHz}) + 32{,}44
$$

**Exemple** : 433,92 MHz, 1 km, émetteur de 10 mW (10 dBm), deux dipôles à 2,15 dBi.

| Terme | Valeur |
| --- | --- |
| $\mathrm{FSPL} = 0 + 52{,}75 + 32{,}44$ | 85,2 dB |
| $P_r = 10 + 2{,}15 + 2{,}15 - 85{,}2$ | $-70{,}9\ \mathrm{dBm}$ |
| Sensibilité du récepteur (exemple du chapitre 7) | $\approx -104{,}5\ \mathrm{dBm}$ |
| Marge de liaison | $\approx 34\ \mathrm{dB}$ |

La marge absorbe les obstacles, les évanouissements (fading) et les pertes de câble (F1.2). La formule suppose une propagation en vue directe, sans obstacle ni réflexion, et des antennes adaptées et bien orientées. À ne pas confondre avec la formule de Friis du **bruit** (F2.4) : même auteur, autre sujet.

### F1.2 — Connecteur SMA

- **Rôle** : liaison coaxiale $50\ \Omega$ entre câble d'antenne et carte.
- **Dimensionnement** : perte du connecteur (faible, $< 0{,}1\ \mathrm{dB}$ en UHF) et surtout perte du câble = atténuation linéique (dB/m à la fréquence) $\times$ longueur.

### F1.3 — Protection ESD

- **Rôle** : interrupteur ultra-rapide (diode TVS ou réseau de diodes) placé en parallèle entre la ligne de signal et la masse.
- **Principe** : la diode reste bloquée tant que la tension reste sous son seuil ; au-delà, elle conduit et dérive la décharge vers la masse en quelques nanosecondes.
- **Dimensionnement** : la capacité parasite de la diode charge la ligne. À 1,7 GHz, 1 pF présente une réactance de $94\ \Omega$, comparable à $50\ \Omega$ : il faut des composants de quelques dixièmes de pF pour l'UHF. La tension d'écrêtage doit rester sous la tension maximale admissible par le LNA.

### F1.4 — Bias-Tee (4,5 V commandé par logiciel)

- **Rôle** : superposer une tension continue sur l'âme du coaxial pour alimenter un équipement distant (LNA de mât, antenne active, filtre actif), sans perturber la RF.
- **Principe** : une inductance laisse passer le continu vers le câble et bloque la RF ; un condensateur série laisse passer la RF vers le tuner et bloque le continu.
- **Commande** : le GPIO4 du RTL2832U est prévu pour l'alimentation d'antenne (datasheet §10.2, coupé par défaut).
- **Dimensionnement** :
  - Inductance : $X_L = 2\pi f L \ge 10 \times 50\ \Omega$ à la fréquence la plus basse ; fréquence de résonance propre au-dessus de la plus haute.
  - Condensateur : $X_C = 1/(2\pi f C) \ll 50\ \Omega$ à la fréquence la plus basse.
  - Courant : limitation et protection en court-circuit, compatibles avec les 500 mA de l'USB 2.0.

### F1.5 — Triplexeur et filtres réjecteurs (notch)

- **Rôle** : séparer un signal large bande en trois sous-bandes, chacune envoyée vers une entrée différente du R828D (qui possède trois entrées RF). Le signal HF est dirigé vers l'upconverter F1.6.
- **Principe** : trois filtres LC complémentaires (passe-bas, passe-bande, passe-haut) reliés à un nœud commun. Chaque filtre doit présenter une haute impédance hors de sa bande, pour ne pas charger les deux autres.
- **Notchs** : filtres coupe-bande étroits qui atténuent une bande précise très puissante (typiquement la FM 88–108 MHz), afin qu'elle ne sature pas le LNA.

| Bande (définition UIT) | Plage | Largeur de bande | Usages |
| --- | --- | --- | --- |
| HF | 3 – 30 MHz | 27 MHz | Radioamateurs, radiodiffusion internationale, liaisons aéro/maritimes longue distance |
| VHF | 30 – 300 MHz | 270 MHz | FM, aviation, marine, satellites météo |
| UHF | 300 MHz – 3 GHz | 2,7 GHz | TNT, 4G/5G, Wi-Fi, GPS |

- **Dimensionnement** : fréquences de coupure réelles (à relever sur le schéma de la carte), perte d'insertion en bande, isolation entre voies, réjection hors bande. Ordre d'un filtre de Butterworth pour une atténuation $A$ (dB) à la fréquence $f_s$ : $n \ge \log_{10}(10^{A/10} - 1) / \big(2 \log_{10}(f_s / f_c)\big)$.

### F1.6 — Upconverter HF (optionnel, < 24 MHz)

- **Rôle** : le R828D ne descend pas dans la HF. L'upconverter décale la HF vers le haut pour la rendre exploitable par une entrée du R828D.
- **Principe** : mélange avec un oscillateur local à 28,8 MHz, puis filtrage de la bande somme : $f_{out} = f_{HF} + 28{,}8\ \mathrm{MHz}$.
- **Conséquence logicielle** : accorder le tuner sur $f_{HF} + 28{,}8\ \mathrm{MHz}$ (ou appliquer un décalage d'affichage).
- **Dimensionnement** : filtre passe-bas d'entrée sous 28,8 MHz (sinon la VHF voisine se mélange aussi), perte de conversion, fuite d'OL à 28,8 MHz visible dans le spectre.

## 4. F2 — Tuner RF R828D

Le R828D ramène le signal RF (dizaines de MHz à plus de 1 GHz) vers une FI basse fixe, numérisable par l'ADC du RTL2832U. En mode SDR, librtlsdr règle cette FI à **3,57 MHz** et place l'oscillateur local au-dessus de la fréquence utile ($f_{LO} = f_{RF} + 3{,}57\ \mathrm{MHz}$). Ce mélange « high-side » inverse le spectre, ce que le DDC (F3.4) corrige.

Les sections suivent la numérotation du synoptique, de la PLL (F2.1) vers l'entrée RF (F2.4). Le signal parcourt la chaîne dans l'autre sens : LNA F2.4 $\rightarrow$ mélangeur F2.3 $\rightarrow$ filtre FI F2.2, avec l'oscillateur local fourni par la PLL F2.1, elle-même calée sur la référence commune F0.

### F2.1 — Synthétiseur PLL

- **Rôle** : fabriquer l'oscillateur local, stable et calé sur la fréquence demandée par le logiciel.
- **Algorithme (PLL fractionnaire)** :
  1. Un VCO produit $f_{VCO}$.
  2. Un diviseur ramène $f_{VCO} / N$ vers la fréquence de référence (TCXO).
  3. Un comparateur phase-fréquence (PFD) + pompe de charge mesure l'écart de phase entre $f_{VCO} / N$ et $f_{ref}$.
  4. Un filtre de boucle transforme cet écart en tension de commande du VCO, jusqu'au verrouillage.
  5. Pour un pas fin, $N$ est rendu fractionnaire : un modulateur sigma-delta fait alterner $N$ entre entiers voisins, dont la moyenne vaut $N_{entier} + N_{frac}$.

$$
f_{VCO} = (N_{entier} + N_{frac}) \times f_{ref} \qquad f_{LO} = f_{VCO} / D_{sortie}
$$

- **Dimensionnement** : résolution du pas, temps de verrouillage (lié à la bande de boucle), bruit de phase (il se reporte sur toute la constellation reçue).

#### Plage d'accord du R828D : limite imposée par le VCO

La plage d'accord du tuner (environ 24 MHz à 1,766 GHz) n'est pas un choix logiciel : elle découle directement de la plage du VCO et des diviseurs de sortie de la PLL. Les valeurs ci-dessous viennent du pilote librtlsdr (fichier `r82xx.c`) ; la datasheet du R828D n'est pas disponible ici.

- **Dynamique du VCO** : de 1,77 GHz à 3,54 GHz, soit exactement une octave ($f_{VCO,max} = 2 \times f_{VCO,min}$).
- **Diviseur de sortie** $D \in \{2, 4, 8, 16, 32, 64\}$ : l'oscillateur local vaut $f_{LO} = f_{VCO} / D$. Comme le VCO couvre une octave et que $D$ double à chaque pas, les plages s'enchaînent sans trou.
- **Fréquence reçue** : $f_{RF} = f_{LO} - 3{,}57\ \mathrm{MHz}$ (FI du mode SDR).

$$
f_{LO} = \frac{f_{VCO}}{D} \qquad f_{LO,max} = \frac{3{,}54\ \mathrm{GHz}}{2} = 1{,}77\ \mathrm{GHz} \qquad f_{LO,min} = \frac{1{,}77\ \mathrm{GHz}}{64} \approx 27{,}66\ \mathrm{MHz}
$$

| Diviseur $D$ | Plage de l'OL $f_{LO}$ | Plage reçue $f_{RF}$ ($= f_{LO} - 3{,}57\ \mathrm{MHz}$) |
| --- | --- | --- |
| 2 | 885 – 1 770 MHz | 881 – 1 766 MHz |
| 4 | 442,5 – 885 MHz | 439 – 881 MHz |
| 8 | 221,3 – 442,5 MHz | 218 – 439 MHz |
| 16 | 110,6 – 221,3 MHz | 107 – 218 MHz |
| 32 | 55,3 – 110,6 MHz | 51,7 – 107 MHz |
| 64 | 27,7 – 55,3 MHz | 24,1 – 51,7 MHz |

**Conséquences** :

- **Borne haute** : il n'existe pas de diviseur plus petit que 2. Recevoir au-dessus de 1,766 GHz demanderait un VCO au-delà de 3,54 GHz : la PLL ne se verrouille plus. Le logiciel peut demander la fréquence, le tuner ne produit pas l'OL correspondant.
- **Borne basse** : $27{,}66\ \mathrm{MHz} - 3{,}57\ \mathrm{MHz} \approx 24{,}1\ \mathrm{MHz}$, d'où la limite basse d'environ 24 MHz. En dessous, il faut l'upconverter HF (F1.6).
- **Chaîne RF** : même si l'OL pouvait monter plus haut, le LNA (F2.4), les filtres d'entrée et le mélangeur (F2.3) sont conçus pour cette plage ; au-delà, le gain chute et le bruit augmente.
- **Au-delà de 1,766 GHz** : il faut un **downconverter externe** placé avant la clé (mélangeur + oscillateur local). Exemple : avec un OL externe à 1,2 GHz, un signal à 2,4 GHz est ramené à 1,2 GHz, dans la plage du tuner. C'est le pendant de l'upconverter HF, mais vers le bas.

### F2.2 — Filtre FI et AGC

- **Filtre FI** : passe-bande centré sur la FI ; il rejette les canaux voisins et sert de filtre anti-repliement avant l'ADC (F3.2). Sa largeur est programmable par I2C.
- **AGC** : ajuste les gains LNA, mixer et VGA pour éviter la saturation sur signaux forts et garder un niveau stable sur signaux faibles. Commande soit interne au tuner, soit externe par les tensions `RF_AGC` / `IF_AGC` du RTL2832U (F3.3, mode DVB-T), soit manuelle par I2C (table de 0 à 49,6 dB dans librtlsdr).
- **Dimensionnement** : largeur FI $\ge B_{utile} + 2 \times \text{dérive de fréquence}$, et inférieure au débit de sortie choisi (F3.7) pour limiter le repliement.

### F2.3 — RF Mixer

- **Rôle** : multiplier le signal RF par l'oscillateur local (F2.1) pour le transposer en FI.
- **Principe** : multiplieur analogique (cellule de Gilbert). Le produit de deux sinusoïdes donne la somme et la différence des fréquences (chapitre 1.2) ; le filtre FI ne garde que la différence.
- **Relations** : $f_{IF} = \lvert f_{LO} - f_{RF}\rvert$. Avec $f_{IF} = 3{,}57\ \mathrm{MHz}$ et $f_{LO} = f_{RF} + 3{,}57\ \mathrm{MHz}$, la fréquence image est $f_{RF} + 7{,}14\ \mathrm{MHz}$ : un signal présent là tombe aussi à 3,57 MHz.
- **Dimensionnement** : gain de conversion, réjection d'image, fuite d'OL vers l'antenne et vers la FI.

### F2.4 — RF LNA (Low Noise Amplifier)

- **Rôle** : amplifier le signal dès l'entrée en ajoutant le moins de bruit propre possible.
- **Principe (formule de Friis)** : le premier étage fixe le bruit de toute la chaîne ; le bruit des étages suivants est divisé par le gain cumulé en amont.

$$
F_{tot} = F_1 + \frac{F_2 - 1}{G_1} + \frac{F_3 - 1}{G_1 G_2} + \dots \qquad NF = 10\log_{10}(F)
$$

- Une perte passive $L$ placée avant le LNA (câble, triplexeur, ESD) a un facteur de bruit égal à sa perte : elle s'ajoute en dB au NF.
- **Sensibilité** (puissance minimale détectable) :

$$
P_{min}\,[\mathrm{dBm}] = -174 + 10\log_{10}(B\,[\mathrm{Hz}]) + NF\,[\mathrm{dB}] + SNR_{requis}\,[\mathrm{dB}]
$$

- **Dimensionnement** : NF, gain, point de compression à 1 dB et IP3. Trop de gain LNA face à un émetteur puissant crée de l'intermodulation : un produit d'ordre 3 tombe à $2f_1 - f_2$, souvent dans la bande utile.

### Pilotage I2C du tuner

Le bus tuner (`I2C_SCLT` / `I2C_SDAT`) est isolé par défaut : il faut activer le répéteur I2C (`IIC_repeat`, page 1, offset 0x01, bit 3) avant chaque commande, puis le désactiver ; il ne se coupe pas seul après un STOP. Le bus fonctionne entre 50 et 300 kHz, avec des pull-up de $10\ \mathrm{k}\Omega$.

Séquence de démarrage typique (mode SDR) :

1. Initialiser les registres du R828D et calibrer ses filtres internes.
2. Caler l'OL sur $f_{RF} + \mathrm{FI}$ (F2.1).
3. Sélectionner l'entrée du tuner selon la bande (F1.5).
4. Régler le gain manuel ou activer l'AGC du tuner (F2.2).
5. Régler la largeur du filtre FI selon le débit de sortie.
6. Activer ou non le bias-tee (F1.4, GPIO4).
7. Côté RTL2832U : programmer `pset_iffreq`, `spec_inv` (F3.5, F3.4), `rsamp_ratio` (F3.7), puis réinitialiser le FIFO USB.

## 5. F3 — Traitement numérique (RTL2832U)

Le RTL2832U numérise la FI, la transpose en bande de base I/Q, adapte la cadence d'échantillonnage, puis, en mode TV, démodule l'OFDM DVB-T jusqu'au flux MPEG-2. En mode SDR, seuls F3.1 à F3.7 servent (avec la référence F0) : les échantillons I/Q partent directement du resampler vers l'USB (flèche « Mode SDR »).

| Fonction | Bloc | Utilisé en SDR | Utilisé en DVB-T |
| --- | --- | --- | --- |
| F3.1 | PLL Synthesiser | Oui | Oui |
| F3.2 | ADC | Oui | Oui |
| F3.3 | AGC | Numérique seulement | Oui |
| F3.4 – F3.6 | Digital Down Conversion | Oui | Oui |
| F3.7 | Resampler | Oui | Oui |
| F3.8 | Synchronizer | Non (fait en logiciel) | Oui |
| F3.9 – F3.13 | FFT $\rightarrow$ filtre PID | Non | Oui |
| F3.14 | Interface USB | Oui (I/Q) | Oui (Transport Stream) |

### F3.1 — PLL Synthesiser

- **Rôle** : produire, à partir de la référence F0, l'horloge d'échantillonnage de l'ADC et les horloges internes (DSP, USB, microcontrôleur 8051).
- **Principe** : même architecture que F2.1 (comparateur phase-fréquence, filtre de boucle, VCO, diviseurs). L'horloge d'échantillonnage vaut $f_s = 28{,}8\ \mathrm{MHz}$ : toutes les formules de registres (`pset_iffreq`, `rsamp_ratio`, `cfreq_off_ratio`) utilisent cette valeur.
- **Commande** : activation par `DEMOD_CTL` bit 7 (registre système 0x3000).
- **Dimensionnement — gigue d'horloge** : la gigue $\sigma_t$ de l'horloge d'échantillonnage limite le SNR de l'ADC, d'autant plus que la fréquence échantillonnée est haute.

$$
SNR_{gigue} = -20\log_{10}\left(2\pi\, f_{in}\, \sigma_t\right)
$$

Exemple : $f_{in} = 3{,}57\ \mathrm{MHz}$ et $\sigma_t = 10\ \mathrm{ps} \rightarrow 73\ \mathrm{dB}$, au-dessus du SQNR de l'ADC 8 bits ($\approx 50\ \mathrm{dB}$) : la gigue n'est pas limitante. Avec une FI de 36 MHz sous-échantillonnée, la même gigue donnerait 53 dB, à la limite.

### F3.2 — ADC (conversion analogique-numérique)

- **Rôle** : échantillonner la FI réelle du tuner à 28,8 MHz. L'ADC a une résolution de 8 bits, la même que celle des échantillons I/Q envoyés en USB.
- **Second ADC (VINR)** : la puce contient aussi un ADC lent de 7 bits (entrée VINR), qui mesure le niveau RF ; il ne fait pas partie du chemin du signal.
- **Entrées** : deux voies différentielles VIP/VIN (I) et VQP/VQN (Q), en **couplage AC** (condensateur externe obligatoire) ; VCMI fixe le mode commun.
- **Deux modes** : IF (un seul ADC, signal réel, cas du R828D) ou Zero-IF (deux ADC, I et Q analogiques déjà séparés par le tuner).

| Registre | Page / offset | Rôle |
| --- | --- | --- |
| `AD_EN_reg` (bit 7) | 0 / 0x08 | Active l'`ADC_I` |
| `AD_EN_reg1` (bit 6) | 0 / 0x08 | Active l'`ADC_Q` |
| `en_bbin` | 1 / 0xB1 bit 0 | 1 = Zero-IF, 0 = IF |
| `opt_adc_iq` | 0 / 0x06 `[5:4]` | Permute les voies I et Q |
| `DEMOD_CTL` bits 6 et 3 | sys 0x3000 | Activation `ADC_I`, `ADC_Q` |

**Principe du sous-échantillonnage** : un signal réel échantillonné à $f_s$ apparaît replié dans la première zone de Nyquist $[0 ; f_s/2] = [0 ; 14{,}4\ \mathrm{MHz}]$.

$$
f_{IF\_D} = \left| f_{IF} - k \cdot f_s \right| \quad k \text{ entier tel que } 0 \le f_{IF\_D} \le f_s/2
$$

| FI tuner | Zone de Nyquist | $f_{IF\_D}$ vue par le DDC |
| --- | --- | --- |
| 3,57 MHz (R828D, mode SDR) | 1re | 3,57 MHz |
| 4,57 MHz (low-IF DVB-T) | 1re | 4,57 MHz |
| 36,125 MHz (IF DVB-T) | 3e ($k = 1$) | 7,325 MHz |

**Dimensionnement** :

- Bande admissible : $[f_{IF} - B/2 ; f_{IF} + B/2]$ dans une seule zone de Nyquist. Avec $f_{IF} = 3{,}57\ \mathrm{MHz}$ : $B < 7{,}14\ \mathrm{MHz}$.
- Dynamique théorique (sinus pleine échelle) et gain de traitement obtenu en ne gardant que la bande utile $B$ :

$$
SQNR = 6{,}02\,N + 1{,}76\ \mathrm{dB} \qquad G_p = 10\log_{10}\left(\frac{f_s}{2B}\right)
$$

- Exemple : $N = 8 \rightarrow 49{,}9\ \mathrm{dB}$ ; $B = 135\ \mathrm{kHz} \rightarrow G_p \approx 20{,}3\ \mathrm{dB}$, soit $\approx 70\ \mathrm{dB}$ théoriques dans la bande. Le nombre effectif de bits (ENOB) réel est plus faible.
- Un signal fort dans la bande FI mais hors bande utile consomme la dynamique de l'ADC : c'est la limite principale d'un ADC 8 bits, gérée par le filtre FI (F2.2) et l'AGC (F3.3).

#### Bande observable instantanée et balayage logiciel

Avec un ADC à 28,8 MS/s, on ne peut pas observer toutes les plages d'un coup. À un instant donné, on ne voit qu'une fenêtre d'environ 2 à 3 MHz autour de la fréquence accordée. Pour étudier une plage entière, le logiciel doit la balayer pas à pas.

**Pourquoi la fenêtre est étroite** :

1. **Limite de Nyquist de l'ADC** : un signal réel échantillonné à 28,8 MS/s ne peut pas dépasser $f_s/2 = 14{,}4\ \mathrm{MHz}$ de largeur sans repliement. C'est déjà infiniment moins que les centaines de MHz à couvrir.
2. **L'ADC ne voit que la FI du tuner** : le R828D ramène une seule tranche du spectre autour de sa FI (3,57 MHz), filtrée par le filtre FI (F2.2). Le reste du spectre n'atteint jamais l'ADC.
3. **Le débit de sortie limite la fenêtre** : après le DDC et le resampler, le flux I/Q complexe sort à 3,2 MS/s au maximum (2,4 MS/s en pratique, pour éviter les pertes USB). En I/Q, la bande observable est égale au débit : 2,4 MHz au plus, dont environ 2 MHz exploitables une fois ôtés les bords atténués par les filtres.

**Plages à couvrir**, comparées à une fenêtre exploitable de 2 MHz (le R828D couvre environ 24 MHz à 1,766 GHz, valeur couramment annoncée pour les tuners R82xx ; la HF passe par l'upconverter F1.6) :

| Bande | Plage | Largeur de bande | Pas nécessaires (fenêtre 2 MHz) |
| --- | --- | --- | --- |
| HF (via F1.6) | 3 – 30 MHz | 27 MHz | $\approx 14$ |
| VHF | 30 – 300 MHz | 270 MHz | $\approx 135$ |
| UHF, partie couverte par le R828D | 300 MHz – 1,766 GHz | 1,466 GHz | $\approx 733$ |
| UHF, partie hors plage du R828D | 1,766 – 3 GHz | $\approx 1{,}23\ \mathrm{GHz}$ | Inaccessible par simple accord du tuner (limite du VCO, voir F2.1) : downconverter externe nécessaire |
| Plage totale du tuner | 24 MHz – 1,766 GHz | $\approx 1{,}74\ \mathrm{GHz}$ | $\approx 871$ |

$$
N_{pas} = \left\lceil \frac{f_{max} - f_{min}}{B_{exploitable}} \right\rceil \qquad T_{balayage} \approx N_{pas} \times \left(T_{accord} + T_{stabilisation} + T_{acquisition}\right)
$$

**Algorithme de balayage** (principe de l'outil `rtl_power`) :

1. Accorder l'oscillateur local du tuner sur la fréquence centrale $f_k$ (I2C vers la PLL F2.1).
2. Attendre le verrouillage de la PLL et jeter les premiers échantillons, encore perturbés par le changement de fréquence.
3. Acquérir un bloc d'échantillons I/Q et calculer plusieurs FFT, puis moyenner leurs puissances pour réduire la variance du bruit.
4. Ne garder que la partie centrale du spectre (par exemple 80 %) : on élimine les bords atténués par les filtres et, si besoin, la raie parasite au centre (offset DC).
5. Passer à $f_{k+1} = f_k + B_{exploitable}$, avec un léger recouvrement.
6. Recoller les tranches pour former le spectre complet de la plage.

**Dimensionnement du balayage** :

- **Résolution spectrale** : $RBW = f_s / N_{FFT}$. Exemple : 2,4 MS/s et FFT de 1 024 points $\rightarrow RBW \approx 2{,}34\ \mathrm{kHz}$.
- **Durée** : le temps de réaccord et de stabilisation (quelques millisecondes ou plus selon le tuner et le logiciel) s'ajoute au temps d'acquisition à chaque pas. Exemple : $20\ \mathrm{ms}$ par pas $\times 871\ \text{pas} \approx 17\ \mathrm{s}$ pour toute la plage du tuner.
- **Limite** : un balayage ne voit chaque tranche qu'une fraction du temps. Un signal bref (une trame isolée) peut passer inaperçu s'il est émis pendant qu'on observe une autre tranche. Pour surveiller un signal précis, on reste accordé sur sa fréquence plutôt que de balayer.

### F3.3 — AGC (contrôle automatique de gain)

- **Rôle** : maintenir le signal à l'entrée de l'ADC près de la pleine échelle sans saturation. Le RTL2832U mesure la puissance numérisée et renvoie au tuner deux commandes, **RF AGC** et **IF AGC** (flèches vers F2.2). Il possède aussi une AGC numérique (DAGC) après l'ADC.

**Algorithme de la boucle AGC** :

1. Mesurer la puissance moyenne des échantillons sur une fenêtre : $P[n] = \text{moyenne de } x^2$.
2. La passer en dB (le gain d'un VGA est en général linéaire en dB : la boucle est alors linéaire).
3. Calculer l'erreur par rapport à la consigne : $e[n] = P_{consigne} - P_{dB}[n]$.
4. Intégrer l'erreur avec un pas $\mu$ (registre `loop_gain`) : $g[n+1] = g[n] + \mu \cdot e[n]$.
5. Borner $g$ entre min et max (registres `*_agc_min` / `*_agc_max`), puis le convertir en tension de commande.

- Plus $\mu$ est petit, plus la boucle est lente mais stable (constante de temps $\approx 1/\mu$ mises à jour). La datasheet recommande `loop_gain2` = 20 (plage 0 à 26 ; une valeur plus grande verrouille plus lentement mais donne une tension plus stable).

**Sortie sigma-delta** : les broches `RF_AGC` et `IF_AGC` sont des sorties de modulateur sigma-delta en drain ouvert. Principe du sigma-delta du 1er ordre : un accumulateur additionne la consigne à chaque coup d'horloge ; le bit de retenue (dépassement) forme la sortie. La densité de « 1 » est proportionnelle à la consigne. Un RC passe-bas externe + pull-up en extrait la valeur moyenne, donc une tension quasi continue.

- **Dimensionnement du RC** : $f_c = 1/(2\pi RC)$ très inférieure à la fréquence du modulateur (lissage) et très supérieure à la bande de la boucle AGC (pas de retard ajouté qui la rendrait instable).

**AGC retardée (delayed AGC)** :

- Signal faible : gain RF maximal, pour garder le meilleur facteur de bruit (Friis, F2.4).
- Signal fort : au-delà du point de basculement (take-over point, **vtop**), le gain RF baisse pour protéger le VGA FI de la non-linéarité. **krf** fixe la pente de cette baisse. Si le RTL2832U ne pilote que l'IF AGC, `vtop` et `krf` ne servent pas.

| Registre | Format | Formule / rôle |
| --- | --- | --- |
| `rf_agc_min`/max, `if_agc_min`/max | `s(8,7f)`, complément à 2 | $\lfloor p \times 255 - 128 \rfloor$, $p$ = fraction du pull-up |
| `vtop1..3` | `u(6)` | $\lfloor 63 \times \text{ratio} \rfloor$ ; 0 = gain RF toujours max, 63 = pas de retard |
| `krf1..4` | `u(8,4f)` | Pente de réduction du gain RF au-delà du TOP |
| `loop_gain1` / 2 / 3 | 5 bits | Pas de la boucle : déverrouillée / verrouillée / avec interférence |
| `if_agc_val` / `rf_agc_val` | `s(14,13f)`, lecture | Commande courante ($-8192$ à $8191$) ; permet d'estimer la puissance RF |
| `polar_rf_agc` / `polar_if_agc` | bit | Inverse la polarité de la sortie |

Exemples datasheet : sortie RF bornée entre 10 % et 90 % du pull-up $\rightarrow$ `rf_agc_min` = $-103$, `rf_agc_max` = $101$. Basculement quand la commande IF passe sous $0{,}5 \times V_{dd} \rightarrow \text{vtop} = 31$.

**AGC numérique (DAGC)** : gain appliqué après l'ADC, activé par `en_dagc` ; $G = \text{dagc\_val} / 16$, soit $20\log_{10}(\text{dagc\_val}/16)\ \mathrm{dB}$. Elle ne récupère pas la dynamique perdue : si l'ADC sature ou si le signal n'occupe que 2 bits, le mal est fait avant elle.

**En mode SDR** : avec un R82xx, librtlsdr règle le gain dans le tuner par I2C (AGC interne ou gain manuel). L'option « RTL AGC » n'active que la DAGC.

### Digital Down Conversion (F3.4 – F3.6)

Le DDC convertit la FI réelle numérisée ($f_{IF\_D}$) en un signal complexe I/Q en bande de base, centré sur 0 Hz. Il réunit trois sous-fonctions : le **mélangeur en quadrature** (F3.4) multiplie le signal par un cosinus et un sinus, le **NCO** (F3.5) fournit ce cosinus et ce sinus à la bonne fréquence et la bonne phase, et les **filtres passe-bas** (F3.6) ne gardent que la bande utile. Le NCO reçoit aussi la correction « Frequency and phase Error » du synchroniseur (F3.8).

Ce que voit le spectre à chaque étape ($\mathrm{FI} = 3{,}57\ \mathrm{MHz}$, bande $B$) :

1. Après l'ADC : signal réel, donc spectre symétrique, deux copies à $+3{,}57$ et $-3{,}57\ \mathrm{MHz}$.
2. Après F3.4 : tout le spectre est décalé de $-3{,}57\ \mathrm{MHz}$ ; la copie utile arrive à 0 Hz, l'autre à $-7{,}14\ \mathrm{MHz}$.
3. Après F3.6 : seule la bande $[-B/2 ; +B/2]$ autour de 0 Hz subsiste.

#### F3.4 — Mélangeur en quadrature (multiplieurs $\otimes$ et déphasage 90°)

- **Rôle** : multiplier chaque échantillon réel $x[n]$ par le cosinus (voie I) et par le sinus (voie Q) du NCO. Le bloc « 90° » du synoptique représente le déphasage qui transforme le cosinus en sinus ; en numérique, le NCO fournit directement les deux.
- **Principe** : les deux multiplications réalisent ensemble une multiplication par une exponentielle complexe, qui décale le spectre d'un seul côté (contrairement à un mélangeur réel, qui crée somme et différence).

$$
I[n] = x[n]\cos\left(2\pi \tfrac{f_{IF\_D}}{f_s} n + \phi\right) \qquad Q[n] = -x[n]\sin\left(2\pi \tfrac{f_{IF\_D}}{f_s} n + \phi\right)
$$

$$
I[n] + jQ[n] = x[n]\cdot e^{-j\left(2\pi f_{IF\_D}\, n / f_s + \phi\right)}
$$

- **Coût** : $x[n]$ est réel, il suffit donc de 2 multiplieurs réels par échantillon, à 28,8 MHz.
- **Cas particulier** : si $f_{IF\_D} = f_s/4$ (7,2 MHz), le cosinus et le sinus ne prennent que les valeurs $1, 0, -1, 0$ : le mélange se fait sans multiplieur. Ce n'est pas le cas à 3,57 MHz (détail ci-dessous).
- **Inversion de spectre** (`spec_inv`, page 1, 0x15, bit 0) : si le tuner mélange « high-side » (cas normal du R828D), le spectre arrive inversé. On le rétablit en conjuguant le signal : $Q \rightarrow -Q$ (ce qui équivaut à changer le signe de $f_{IF\_D}$).

**Cas particulier $f_{IF\_D} = f_s/4$ : un mélangeur sans multiplieur**

Ce cas concerne le coût matériel du mélangeur, pas son principe. À chaque échantillon, le NCO avance la phase d'un pas fixe, et le mélangeur multiplie $x[n]$ par $\cos(n\,\Delta\varphi)$ (voie I) et par $-\sin(n\,\Delta\varphi)$ (voie Q).

$$
\Delta\varphi = 2\pi \frac{f_{IF\_D}}{f_s}
$$

**Si $f_{IF\_D} = f_s/4 = 7{,}2\ \mathrm{MHz}$**, le pas vaut exactement $\pi/2$ (90°). La phase ne prend que quatre valeurs qui se répètent :

| $n$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| Phase | $0^\circ$ | $90^\circ$ | $180^\circ$ | $270^\circ$ | $0^\circ$ |
| $\cos$ | 1 | 0 | $-1$ | 0 | 1 |
| $-\sin$ | 0 | $-1$ | 0 | 1 | 0 |
| $I[n] = x[n] \cdot \cos$ | $x[0]$ | 0 | $-x[2]$ | 0 | $x[4]$ |
| $Q[n] = -x[n] \cdot \sin$ | 0 | $-x[1]$ | 0 | $x[3]$ | 0 |

Multiplier par 1, 0 ou $-1$ ne demande aucun multiplieur : on recopie l'échantillon, on met un zéro ou on change le signe. Le mélangeur se réduit à un aiguillage et une inversion de signe, sans table de sinus. Comme un échantillon sur deux est nul sur chaque voie, les filtres et la décimation par 2 qui suivent se simplifient aussi.

**À 3,57 MHz**, le pas vaut $2\pi \times 3{,}57 / 28{,}8 \approx 44{,}6^\circ$. Les coefficients deviennent quelconques :

| $n$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| Phase | $0^\circ$ | $44{,}6^\circ$ | $89{,}25^\circ$ | $133{,}9^\circ$ |
| $\cos$ | 1 | 0,712 | 0,013 | $-0{,}693$ |

Il faut alors un vrai NCO (accumulateur de phase + table ou CORDIC, F3.5) et deux multiplieurs travaillant à 28,8 MHz.

**Intérêt** : sur FPGA ou ASIC, un multiplieur à haute cadence coûte de la surface, des blocs DSP et de la consommation. Les concepteurs choisissent donc souvent la FI ou la fréquence d'échantillonnage pour avoir $f_{IF} = f_s/4$. Le RTL2832U doit accepter n'importe quelle FI (3,57, 4,57 ou 36,125 MHz selon le tuner) : il embarque donc le mélangeur général.

#### F3.5 — NCO (Numerically Controlled Oscillator)

- **Rôle** : générer $\cos$ et $\sin$ à une fréquence et une phase programmables, avec une résolution très fine, pour F3.4.

**Algorithme (accumulateur de phase + table)** :

1. Un accumulateur de phase de $W$ bits (22 bits ici) ajoute à chaque coup d'horloge un mot de commande de fréquence $\mathrm{FCW}$ ; il déborde naturellement modulo $2^W$, ce qui représente un tour complet ($2\pi$).
2. Les $P$ bits de poids fort de l'accumulateur adressent une table (ROM) de cosinus et sinus. Variante sans table : l'algorithme CORDIC, qui calcule $\cos$ et $\sin$ par une suite de rotations élémentaires (additions et décalages).
3. La correction du synchroniseur (F3.8) s'ajoute au $\mathrm{FCW}$ (fréquence) et à la phase (offset).

$$
\phi[n+1] = \left(\phi[n] + FCW + \Delta FCW_{sync}\right) \bmod 2^{W} \qquad f_{NCO} = \frac{FCW}{2^{W}}\, f_s
$$

- **Résolution** : $\Delta f_{min} = f_s / 2^{22} = 28{,}8\ \mathrm{MHz} / 4\,194\,304 \approx \mathbf{6{,}87\ \mathrm{Hz}}$.
- **Raies parasites** : tronquer la phase à $P$ bits pour adresser la table crée des raies parasites à environ $-6{,}02 \times P\ \mathrm{dBc}$. Pour rester sous le bruit d'un ADC 8 bits ($\approx -50\ \mathrm{dB}$), $P \ge 9\ \text{bits}$ suffit.

**Registre `pset_iffreq`** : le $\mathrm{FCW}$ est négatif pour décaler le spectre vers le bas ; il est écrit en complément à 2 sur 22 bits (page 1, offsets 0x19–0x1B ; valeur registre $= 2^{22} + \text{pset\_iffreq}$).

$$
pset\_iffreq = -\left\lfloor \frac{f_{IF\_D}}{f_{crystal}} \times 2^{22} \right\rfloor
$$

| $f_{IF}$ tuner | $f_{IF\_D}$ | `pset_iffreq` (déc.) | Registre (hex) |
| --- | --- | --- | --- |
| 0 (Zero-IF) | 0 | 0 | `0x000000` |
| 3,57 MHz (R828D, SDR) | 3,57 MHz | $-519\,918$ | `0x381112` |
| 4,57 MHz | 4,57 MHz | $-665\,554$ | `0x35D82E` |
| 36,125 MHz | 7,325 MHz | $-1\,066\,780$ | `0x2FB8E4` |
| 36,167 MHz | 7,367 MHz | $-1\,072\,897$ | `0x2FA0FF` |

Méthode : 1) ramener $f_{IF}$ dans la 1re zone de Nyquist (F3.2) ; 2) diviser par 28,8 MHz ; 3) multiplier par 4 194 304, prendre la partie entière, changer le signe ; 4) ajouter $2^{22}$.

#### F3.6 — Filtres passe-bas (LPF) I et Q

- **Rôle** : supprimer la copie image à $-2 \cdot f_{IF\_D}$ et les canaux adjacents, et servir de filtre anti-repliement avant la décimation du resampler (F3.7). La datasheet indique qu'ils sont programmables selon la FI, la fréquence d'échantillonnage et la bande du signal ; leur architecture interne n'est pas documentée.
- **Réjection de canal adjacent** : `en_aci` (page 1, 0x15, bit 1), activée par défaut.

**Gabarit à respecter** ($f_{out}$ = débit après décimation) :

- Bande passante : jusqu'à $f_{pass} = B/2$ (+ dérive de fréquence).
- Bande coupée : à partir de $f_{stop} = f_{out} - f_{pass}$. Ce qui se trouve au-delà de $f_{stop}$ se replie hors de la bande utile ; ce qui est entre $f_{out}/2$ et $f_{stop}$ se replie seulement dans la zone de transition.
- Atténuation $A$ en bande coupée : au moins la dynamique visée ($\approx 50$ à $60\ \mathrm{dB}$ pour un ADC 8 bits).

**Algorithme et ordre du filtre FIR** : un filtre à réponse impulsionnelle finie $y[n] = \sum h[k] \cdot x[n-k]$ a une phase linéaire (pas de distorsion de la constellation). Son nombre de coefficients s'estime par la formule de Kaiser :

$$
N \approx \frac{A - 8}{2{,}285 \cdot 2\pi\, \Delta f / f_s} \qquad \Delta f = f_{stop} - f_{pass}
$$

Exemple, sortie 2,4 MS/s : $f_{pass} = 1{,}0\ \mathrm{MHz}$, $f_{stop} = 1{,}4\ \mathrm{MHz}$, $A = 60\ \mathrm{dB}$, $f_s = 28{,}8\ \mathrm{MHz} \rightarrow N \approx 261\ \text{coefficients}$, à calculer à 28,8 MHz. Trop coûteux en une fois : on décime donc en plusieurs étages.

**Architecture multi-étages classique** :

1. **Filtre CIC** (Cascaded Integrator-Comb) : $N$ intégrateurs à haute cadence, décimation par $R$, puis $N$ dérivateurs. Aucun multiplieur. Inconvénient : affaissement (droop) dans la bande passante.
2. **Filtre demi-bande** : décimation par 2, un coefficient sur deux est nul, donc deux fois moins de calculs.
3. **FIR de compensation** à basse cadence : corrige le droop du CIC et fixe la raideur finale.

$$
H_{CIC}(z) = \left(\frac{1 - z^{-R}}{1 - z^{-1}}\right)^{N}
$$

#### Compensation DC et IQ (mode Zero-IF uniquement)

En Zero-IF, le tuner fournit $I$ et $Q$ analogiques et le mélange se fait dans le tuner. Deux défauts apparaissent ; le RTL2832U les corrige automatiquement quand `en_bbin` = 1.

- **Offset DC** (`en_dc_est`) : raie à 0 Hz due à la fuite d'OL. Algorithme : moyenne glissante exponentielle $\mathrm{dc}[n] = \mathrm{dc}[n-1] + \alpha \cdot (x[n] - \mathrm{dc}[n-1])$, soustraite au signal.
- **Déséquilibre IQ** (`en_iq_est`, `en_iq_comp`) : erreur de gain $\varepsilon$ et de phase $\theta$ entre $I$ et $Q$, qui crée une image du signal à $-f$. Algorithme : estimer le gain $k = \sqrt{E[Q^2]/E[I^2]}$ (lu dans `est_kq`) et le sinus de l'erreur de phase par la corrélation normalisée $E[I\cdot Q] / \sqrt{E[I^2]\cdot E[Q^2]}$ (lu dans `est_sin`), puis réorthogonaliser : $Q_c = (Q/k - \sin\theta \cdot I) / \cos\theta$.

$$
IRR \approx 10\log_{10}\left(\frac{4}{\varepsilon^2 + \theta^2}\right) \quad (\theta \text{ en radians})
$$

Exemple : $\varepsilon = 1\ \%$ et $\theta = 1^\circ \rightarrow \mathrm{IRR} \approx 40\ \mathrm{dB}$ : un signal fort à $+f$ laisse une image 40 dB plus bas à $-f$.

### F3.7 — Resampler (rééchantillonneur)

- **Rôle** : faire passer le flux I/Q de la cadence fixe de l'ADC (28,8 MHz) à la cadence exacte demandée : fréquence d'échantillonnage OFDM en DVB-T ($64/7\ \mathrm{MHz}$ en 8 MHz), ou débit choisi en mode SDR (2,4 MS/s par exemple). Le rapport est fractionnaire ; en DVB-T il est corrigé en continu par l'erreur de timing du synchroniseur (flèche « Timing Error » depuis F3.8).

**Principe** : c'est une décimation d'un facteur non entier $R = f_s / f_{out}$. Pour chaque échantillon de sortie, on calcule la valeur du signal à un instant qui tombe entre deux échantillons d'entrée, par interpolation.

**Algorithme (interpolation pilotée par un NCO de timing)** :

1. Un accumulateur avance de $R$ (en virgule fixe, 22 bits de fraction) à chaque échantillon de sortie.
2. Sa partie entière $m$ désigne l'échantillon d'entrée de base ; sa partie fractionnaire $\mu \in [0 ; 1[$ la position entre deux échantillons.
3. Un interpolateur calcule $y = f(x[m-1], x[m], x[m+1], x[m+2], \mu)$. Forme courante : **structure de Farrow**, qui écrit l'interpolateur comme un polynôme en $\mu$ dont les coefficients sont de petits filtres FIR fixes (interpolation de Lagrange cubique par exemple).
4. L'erreur de timing ajoute une petite correction à $R$ ou à $\mu$ : le resampler « ajoute ou retire » ainsi des fractions d'échantillon pour rester calé sur les symboles.

$$
y(\mu) = \sum_{l=0}^{3} c_l\, \mu^l \qquad c_l = \sum_{k} h_l[k]\, x[m - k]
$$

**Registre `rsamp_ratio`** (page 1, 0x9F–0xA2, bits `[27:2]` ; librtlsdr masque les 2 bits faibles, `0x0FFFFFFC`) :

$$
rsamp\_ratio = \left\lfloor \frac{f_{crystal}}{f_{out}} \times 2^{22} \right\rfloor \qquad f_{out,\,r\acute{e}elle} = \frac{f_{crystal}\times 2^{22}}{rsamp\_ratio}
$$

| Usage | $f_{out}$ | $R = f_{xtal} / f_{out}$ | `rsamp_ratio` (hex) |
| --- | --- | --- | --- |
| DVB-T 8 MHz | $64/7\ \mathrm{MHz} \approx 9{,}143\ \mathrm{MHz}$ | 3,15 | `0xC99999` |
| DVB-T 7 MHz | 8 MHz | 3,6 | `0xE66666` |
| DVB-T 6 MHz | $48/7\ \mathrm{MHz} \approx 6{,}857\ \mathrm{MHz}$ | 4,2 | `0x10CCCCC` |
| SDR 3,2 MS/s | 3,2 MHz | 9 | `0x2400000` |
| SDR 2,4 MS/s | 2,4 MHz | 12 | `0x3000000` |
| SDR 2,048 MS/s | 2,048 MHz | 14,0625 | `0x3840000` |
| SDR 1,024 MS/s | 1,024 MHz | 28,125 | `0x7080000` |

**Dimensionnement (mode SDR)** :

- Plages valides (librtlsdr) : 225 001 à 300 000 S/s et 900 001 à 3 200 000 S/s. Au-delà d'environ 2,4 MS/s, des pertes d'échantillons USB apparaissent sur beaucoup de machines.
- Choix : $f_{out} \ge B_{utile} + 2 \times \Delta f_{\text{dérive}}$, plus la bande de transition des filtres F3.6. On décime ensuite en logiciel jusqu'au nombre d'échantillons par symbole voulu (2 à 8).
- Une erreur de $\varepsilon$ ppm du quartz décale aussi $f_{out}$ de $\varepsilon$ ppm ; librtlsdr peut corriger `rsamp_ratio` et l'accord du tuner à partir d'une valeur de ppm saisie.
- Qualité de l'interpolateur : l'erreur d'interpolation est un bruit ajouté ; elle diminue quand le signal est suréchantillonné ($B \ll f_{out}$).

### F3.8 — Synchronizer

- **Rôle** : estimer les écarts entre le signal reçu et la référence attendue, et les renvoyer en boucle : erreur de **fréquence et de phase** porteuse vers le NCO (F3.5), erreur de **timing** vers le resampler (F3.7). Il doit connaître la modulation attendue pour disposer des phases de référence $\theta_{ref}$. En mode SDR, ces boucles sont réalisées en logiciel ; le principe est le même.

#### Erreur de phase $\Delta\theta_E$

On calcule la phase de chaque symbole et on la compare à la référence la plus proche (décision dirigée) : $\theta = \mathrm{atan2}(Q, I)$, puis $\Delta\theta_E = \theta - \theta_{ref}$.

**Exemple BPSK** ($\theta_{ref} \in \{0, \pi\}$), $I = -0{,}8$, $Q = +0{,}6$ :

1. Amplitude : $\sqrt{(-0{,}8)^2 + 0{,}6^2} = 1{,}0$.
2. Phase : $\theta = \mathrm{atan2}(0{,}6 ; -0{,}8) = 2{,}498\ \mathrm{rad}$ ($143{,}1^\circ$).
3. Référence la plus proche : $\pi$ (symbole « 1 »).
4. Erreur : $\Delta\theta_E = 2{,}498 - 3{,}142 = \mathbf{-0{,}644\ \mathrm{rad}}$ ($-36{,}9^\circ$).

Détecteurs sans $\mathrm{atan2}$ (boucle de Costas), moins coûteux en matériel :

| Modulation | Erreur de phase $e$ | Ambiguïté |
| --- | --- | --- |
| BPSK | $e = \mathrm{sign}(I) \cdot Q$ | $\pi$ |
| QPSK | $e = \mathrm{sign}(I) \cdot Q - \mathrm{sign}(Q) \cdot I$ | $\pi/2$ |

L'ambiguïté se lève par codage différentiel ou par une séquence connue.

#### Erreur de fréquence $\Delta f_E$

Un écart $\Delta f$ fait tourner la constellation à vitesse constante. Entre deux instants séparés de $T$ :

$$
\Delta\theta_{pas} = 2\pi\,\Delta f\,T \quad\Rightarrow\quad \Delta f = \frac{\Delta\theta_{pas}}{2\pi\,T}
$$

- Plage sans ambiguïté : $\lvert \Delta f\rvert < 1/(2T)$ ; pour une $M$-PSK, après retrait de la modulation (élévation à la puissance $M$) : $\lvert \Delta f\rvert < R_s / (2M)$. BPSK à 100 kBd : $\pm 25\ \mathrm{kHz}$ ; QPSK à 100 kBd : $\pm 12{,}5\ \mathrm{kHz}$.
- **Dimensionnement** : à 433,92 MHz, un quartz $\pm 30\ \mathrm{ppm}$ donne $\pm 13\ \mathrm{kHz}$, hors plage en QPSK à 100 kBd. Il faut alors une estimation grossière préalable (pic de la FFT du signal élevé à la puissance 4) ou un TCXO 1 ppm ($\pm 434\ \mathrm{Hz}$).

#### Boucle de correction (PLL numérique du 2e ordre)

L'erreur passe dans un filtre proportionnel-intégral (PI) qui pilote le NCO ; le terme intégral absorbe un écart de fréquence constant, le terme proportionnel corrige la phase.

$$
\theta_n = \frac{B_L T}{\zeta + \frac{1}{4\zeta}} \qquad K_p = \frac{4\zeta\theta_n}{(1 + 2\zeta\theta_n + \theta_n^2)\,K_d} \qquad K_i = \frac{4\theta_n^2}{(1 + 2\zeta\theta_n + \theta_n^2)\,K_d}
$$

$B_L$ : bande de bruit de boucle ; $T$ : période de mise à jour ; $\zeta$ : amortissement ($0{,}707$ typique) ; $K_d$ : gain du détecteur. Compromis : $B_L$ grand = acquisition rapide et grande plage, mais plus de gigue. Départ courant : $B_L \cdot T \approx 0{,}005$ à $0{,}02$.

#### Erreur de timing $\Delta T_E$

Il faut échantillonner chaque symbole à son ouverture maximale (centre de l'œil). Un écart d'horloge de $\varepsilon$ ppm fait glisser l'instant optimal d'un symbole entier tous les $10^6/\varepsilon$ symboles : à 30 ppm et 100 kBd, toutes les 0,33 s.

| Détecteur | Éch./symbole | Principe | Erreur $e[k]$ |
| --- | --- | --- | --- |
| Gardner | 2 | L'échantillon pris entre deux symboles vaut zéro au milieu d'une transition quand l'horloge est calée ; son signe, multiplié par le sens de la transition, indique avance ou retard. Insensible à la phase porteuse. | $\mathrm{Re}\{(y[k] - y[k-1]) \cdot y^*[k-\tfrac{1}{2}]\}$ |
| Early-Late | $\ge 2$ | Compare l'énergie un peu avant et un peu après l'instant supposé : égales au sommet de l'impulsion. | $\lvert y(kT + \delta)\rvert^2 - \lvert y(kT - \delta)\rvert^2$ |
| Mueller-Müller | 1 | Utilise les décisions ; suppose la porteuse déjà calée. | $\mathrm{Re}\{\hat{a}^*[k-1] \cdot y[k] - \hat{a}^*[k] \cdot y[k-1]\}$ |

![Détecteurs d'erreur de timing : Gardner, Early-Late et Mueller-Müller](img/fig_detecteurs.png)

Les trois détecteurs dans la même situation : l'échantillonnage arrive en retard de $T/4$. Chacun produit une erreur non nulle dont le signe indique le sens de la correction ; l'erreur s'annule quand les échantillons tombent sur les instants idéaux (pointillés gris).

La correction pilote F3.7, qui ajoute ou retire des fractions d'échantillon pour garder le pas calé sur les symboles. La bande de boucle de timing est en général plus étroite que celle de la porteuse.

#### Spécificités OFDM (DVB-T, dans le RTL2832U)

La synchronisation OFDM se déroule en quatre étapes, avant et après la FFT (F3.9) :

1. **Détection du mode et du début de symbole** (avant FFT) : le préfixe cyclique est une copie de la fin du symbole. On corrèle le signal avec lui-même retardé de $N$ échantillons (taille FFT) ; le maximum de $\lvert \gamma(m)\rvert$ donne le début du symbole, et les valeurs de $N$ et de la longueur du préfixe qui donnent un pic identifient le mode (2k/8k) et l'intervalle de garde.
2. **Écart de porteuse fractionnaire** (avant FFT) : la phase de ce même pic donne l'écart en fraction d'espacement de porteuse, $\varepsilon_{frac} = -\arg(\gamma) / 2\pi$.
3. **Écart de porteuse entier** (après FFT) : on cherche le décalage (en nombre de porteuses) qui aligne au mieux les pilotes continus reçus sur leurs positions connues.
4. **Écart d'échantillonnage et phase commune** (après FFT) : une erreur d'horloge fait croître la phase des pilotes linéairement avec l'indice de porteuse ; la pente donne l'erreur d'horloge, la moyenne donne l'erreur de phase commune.

$$
\gamma(m) = \sum_{k=0}^{L_{GI}-1} r[m+k]\; r^{*}[m+k+N]
$$

| Registre | Lecture | Conversion |
| --- | --- | --- |
| `sfreq_off` (page 3, 0x18–0x19) | Écart d'échantillonnage, `s(14,24f)` | $\mathrm{ppm} = \text{sfreq\_off} / 2^{24} \times 10^6$ |
| `cfreq_off` (page 3, 0x5F–0x61) | Écart de porteuse, `s(18,7f)` | $\Delta f = \text{cfreq\_off} / 2^7 \times \text{espacement de porteuse}$ |
| `cfreq_off_ratio` (page 1, 0x9D–0x9F) | À programmer | $-\lfloor f_{FFT} / f_s \times 2^{20}\rfloor$, complément à 2 sur 20 bits |

Exemples datasheet : `sfreq_off` = 512 $\rightarrow$ 30,5 ppm. `cfreq_off_ratio` pour 8 / 7 / 6 MHz : `0xAEBAF` / `0xB8E39` / `0xC30C4`. Plage de récupération de porteuse annoncée : $\pm 800\ \mathrm{kHz}$ ; tolérance d'horloge : $\pm 100\ \mathrm{ppm}$.

### F3.9 — FFT (avec suppression de l'intervalle de garde)

Les blocs F3.9 à F3.13 ne servent qu'en mode TV (DVB-T, ETSI EN 300 744). Ils restent utiles pour dimensionner un récepteur OFDM, par exemple sur FPGA.

**Paramètres OFDM DVB-T (canal 8 MHz)** : période élémentaire $T = 7/64\ \mu\mathrm{s}$, soit $f_{FFT} = 64/7\ \mathrm{MHz} \approx 9{,}143\ \mathrm{MHz}$ (8 MHz en canal 7 MHz, $48/7\ \mathrm{MHz}$ en canal 6 MHz).

| Grandeur | Mode 2k | Mode 8k |
| --- | --- | --- |
| Taille FFT $N$ | 2 048 | 8 192 |
| Porteuses utilisées | 1 705 | 6 817 |
| Durée utile $T_u = N \cdot T$ | $224\ \mu\mathrm{s}$ | $896\ \mu\mathrm{s}$ |
| Espacement des porteuses $1/T_u$ | $4{,}464\ \mathrm{kHz}$ | $1{,}116\ \mathrm{kHz}$ |
| Intervalle de garde $\Delta$ (GI = 1/4 à 1/32) | 56 à $7\ \mu\mathrm{s}$ | 224 à $28\ \mu\mathrm{s}$ |

#### Suppression de l'intervalle de garde

- **Rôle** : l'émetteur recopie la fin de chaque symbole devant celui-ci (préfixe cyclique, de durée $\Delta$). Le récepteur jette ces échantillons et ne garde que les $N$ échantillons utiles, en plaçant la fenêtre FFT selon le début de symbole trouvé par F3.8.
- **Principe** : tant que les échos du canal sont plus courts que $\Delta$, ils restent dans le préfixe. La fenêtre ne contient alors qu'un seul symbole, sans interférence entre symboles (ISI), et l'écho devient une simple multiplication par porteuse (corrigée par F3.10).
- **Dimensionnement** : retard d'écho maximal $\tau_{max} < \Delta$. Distance équivalente $d = c \cdot \Delta$ : en 8k, GI = 1/4 $\rightarrow \Delta = 224\ \mu\mathrm{s} \rightarrow 67\ \mathrm{km}$ (réseaux monofréquence). Placer la fenêtre un peu en avance dans le préfixe donne une marge contre les pré-échos.

#### FFT

- **Rôle** : passer du domaine temporel au domaine fréquentiel pour séparer les sous-porteuses. Chaque sortie $X[k]$ est le symbole complexe (QPSK, 16QAM ou 64QAM) porté par la sous-porteuse $k$, multiplié par la réponse du canal.
- La sortie contient quatre types de porteuses : pilotes continus (synchronisation), pilotes dispersés (estimation de canal), porteuses TPS (paramètres) et porteuses de données.
- **Détection automatique** du mode et du GI (`dis_auto_scan` = 0) ; forçage possible par `pset_mode_gi` (page 1, 0x5F), lecture par `mode_gi_idx`.

$$
X[k] = \sum_{n=0}^{N-1} x[n]\, e^{-j2\pi kn/N} \qquad k = 0 \dots N-1
$$

**Algorithme (FFT radix-2 de Cooley-Tukey, décimation temporelle)** :

1. Réordonner les entrées en ordre « bit inversé » (l'indice $1 = 0\dots 0001$ devient $1000\dots 0$).
2. Effectuer $\log_2 N$ étages ; chaque étage applique $N/2$ « papillons » sur des paires $(A, B)$ : $A' = A + W\cdot B$ et $B' = A - W\cdot B$, avec $W = e^{-j2\pi k/N}$ le facteur de rotation (twiddle), lu dans une table.
3. La taille des groupes traités double à chaque étage, jusqu'à $N$.

**Dimensionnement** :

- Calcul : $(N/2) \cdot \log_2 N$ multiplications complexes, soit 53 248 par symbole en 8k (au lieu de $N^2 = 67\ \text{millions}$ pour la DFT directe), à réaliser en moins de $T_u + \Delta$.
- Virgule fixe : chaque étage peut faire croître l'amplitude d'un bit. Il faut soit 13 bits de garde en 8k, soit diviser par 2 à chaque étage (au prix d'un peu de bruit de calcul), soit utiliser un facteur d'échelle par bloc.
- Mémoire : au moins un symbole complet ($N$ mots complexes) en double tampon pour l'architecture « en flux ».

### F3.10 — Estimation de canal et égaliseur

- **Rôle** : évaluer en temps réel la déformation (gain et phase) subie par chaque sous-porteuse, à partir des pilotes dont la valeur est connue, puis la compenser. L'estimation est mise à jour à chaque symbole pour suivre un canal mobile.
- **Principe** : grâce au préfixe cyclique (F3.9), le canal agit sur chaque porteuse comme une simple multiplication : $Y_k = H_k \cdot X_k + \text{bruit}$. Il suffit donc de connaître $H_k$ pour retrouver $X_k$.

**Algorithme d'estimation** :

1. **Estimation sur les pilotes (moindres carrés, LS)** : $H_p = Y_p / X_p$. Les pilotes DVB-T sont émis avec une amplitude de $\pm 4/3$ (signe connu, issu d'une séquence pseudo-aléatoire).
2. **Interpolation temporelle** : les pilotes dispersés occupent une porteuse sur 12, décalés de 3 à chaque symbole (position $k = 3 \cdot (l \bmod 4) + 12p$). En combinant 4 symboles successifs, on dispose d'une estimation toutes les 3 porteuses.
3. **Interpolation fréquentielle** : on remplit les 2 porteuses manquantes entre deux estimations, par interpolation linéaire ou par un filtre FIR (filtre de Wiener si l'on connaît la statistique du canal).

$$
\hat{H}_p = \frac{Y_p}{X_p} \qquad \hat{X}_k^{ZF} = \frac{Y_k}{\hat{H}_k} \qquad \hat{X}_k^{MMSE} = \frac{\hat{H}_k^{*}\, Y_k}{|\hat{H}_k|^2 + \sigma^2}
$$

**Algorithme d'égalisation** :

- **Forçage à zéro (ZF)** : division par $H_k$. Simple, mais amplifie le bruit sur les porteuses en creux ($\lvert H_k\rvert$ petit).
- **MMSE** : ajoute la variance du bruit $\sigma^2$ au dénominateur, ce qui limite l'amplification du bruit.
- **Information d'état du canal (CSI)** : $\lvert H_k\rvert^2$ est transmis au de-mapper (F3.11) pour pondérer la fiabilité de chaque porteuse dans le décodage.

**Dimensionnement** :

- **Retard d'écho mesurable** : une estimation toutes les 3 porteuses échantillonne la réponse fréquentielle au pas $3/T_u$, donc les échos sont mesurables jusqu'à $T_u / 3$ ($299\ \mu\mathrm{s}$ en 8k), au-delà du plus grand intervalle de garde.
- **Doppler suivable** : l'interpolation temporelle utilise un pilote tous les 4 symboles, donc $f_{D,max} < 1 / (2 \cdot 4 \cdot T_s)$, avec $T_s = T_u + \Delta$. En 8k, GI = 1/4 : $T_s = 1\,120\ \mu\mathrm{s} \rightarrow f_{D,max} \approx 112\ \mathrm{Hz}$, soit environ $200\ \mathrm{km/h}$ à 600 MHz ($v = f_D \cdot c / f$). Le mode 2k, aux symboles 4 fois plus courts, tolère 4 fois plus de Doppler.

#### Décodage TPS (Transmission Parameter Signalling)

Les porteuses TPS (17 en 2k, 68 en 8k) transportent toutes le même bit dans un symbole, en modulation BPSK différentielle, ce qui les rend très robustes. Une trame de 68 symboles donne les paramètres de transmission : mode, intervalle de garde, constellation, rendement du code. Ils sont protégés par un code BCH, et peuvent être forcés par registre (datasheet §7.9).

### F3.11 — De-Mapper

- **Rôle** : convertir chaque point de constellation égalisé (sortie de F3.10) en bits, de préférence en **décisions souples** (soft bits) qui indiquent aussi la fiabilité de chaque bit.
- **Principe** : DVB-T utilise un codage de Gray (deux points voisins ne diffèrent que d'un bit), donc l'erreur la plus probable ne coûte qu'un bit. En QPSK, 16QAM et 64QAM, chaque axe $I$ et $Q$ porte indépendamment 1, 2 ou 3 bits.

**Algorithme** :

- **Décision dure** : on choisit le point de constellation le plus proche (seuils sur $I$ et sur $Q$), puis on lit ses bits.
- **Décision souple (LLR, approximation max-log)** : pour chaque bit $b$, on compare la distance au meilleur point où $b = 0$ et au meilleur point où $b = 1$. Le signe donne la valeur du bit, l'amplitude sa fiabilité. On multiplie par l'information d'état du canal $\lvert H_k\rvert^2$ (F3.10) : une porteuse en creux produit des bits peu fiables, que le décodeur F3.12 corrigera en priorité.

$$
LLR(b) \approx \frac{|H_k|^2}{\sigma^2}\left( \min_{s \in S_0} |y - s|^2 - \min_{s \in S_1} |y - s|^2 \right)
$$

$S_0$ et $S_1$ sont les points de la constellation dont le bit $b$ vaut 0 et 1.

**Dimensionnement** :

- Quantification des décisions souples sur 3 à 5 bits : au-delà, le gain est négligeable.
- Les décisions souples apportent environ 2 dB de gain au décodeur de Viterbi par rapport aux décisions dures.
- Modulation hiérarchique DVB-T (paramètre $\alpha$) : les seuils de décision dépendent de $\alpha$, lu dans les TPS.

### F3.12 — Décodage canal et désentrelacement

- **Rôle** : détecter et corriger les erreurs de transmission, et remettre les bits dans l'ordre d'émission. Le récepteur défait, dans l'ordre inverse, ce que l'émetteur a fait.
- **Principe des entrelaceurs** : les erreurs du canal arrivent par paquets (porteuse en creux, bruit impulsif). L'entrelacement étale ces paquets en erreurs isolées, que les codes correcteurs traitent beaucoup mieux.

**Enchaînement en réception** :

1. **Désentrelaceur interne** (symboles puis bits) : remet en ordre les bits répartis sur les porteuses (blocs de 126 bits).
2. **Dépoinçonnage** : réinsère des valeurs neutres ($\mathrm{LLR} = 0$) à la place des bits que l'émetteur n'a pas envoyés, pour revenir au code 1/2.
3. **Décodeur de Viterbi** (code interne) : code convolutif de rendement 1/2, longueur de contrainte $K = 7$ (64 états), poinçonné à 2/3, 3/4, 5/6 ou 7/8.
4. **Désentrelaceur externe** : entrelaceur convolutif de Forney, profondeur $I = 12$ branches, appliqué octet par octet.
5. **Décodeur Reed-Solomon RS(204, 188)** (code externe) : corrige jusqu'à $t = 8$ octets erronés par paquet de 204 octets.
6. **Débrouilleur** : retire la séquence pseudo-aléatoire de dispersion d'énergie (polynôme $1 + x^{14} + x^{15}$, réinitialisée tous les 8 paquets) et restitue le Transport Stream (paquets de 188 octets commençant par `0x47`).

**Algorithme de Viterbi** (recherche du chemin le plus probable dans le treillis du code) :

1. Pour chaque couple de bits reçus, calculer une métrique de branche pour chaque transition possible (distance entre ce qui est reçu et ce que la transition aurait produit, à partir des LLR).
2. Pour chacun des 64 états : **additionner** la métrique cumulée des deux états précédents possibles et la métrique de branche, **comparer**, **sélectionner** la meilleure (opération ACS) et mémoriser ce choix.
3. **Remontée (traceback)** : partir du meilleur état et remonter les choix mémorisés sur une profondeur $D$ pour décider des bits les plus anciens.

**Algorithme Reed-Solomon** : calcul des syndromes (nuls si le paquet est correct) $\rightarrow$ algorithme de Berlekamp-Massey (polynôme localisateur d'erreurs) $\rightarrow$ recherche de Chien (positions des erreurs) $\rightarrow$ formule de Forney (valeurs des erreurs).

**Dimensionnement** :

- Viterbi : 64 ACS par bit décodé ; profondeur de remontée $D \approx 5 \times K = 35$ pour le code 1/2, plus ($\approx 10 \times K$) pour les codes poinçonnés.
- Objectif « quasi sans erreur » : un taux d'erreur binaire de $2 \times 10^{-4}$ après Viterbi donne, après Reed-Solomon, de l'ordre d'une erreur par heure.
- Mémoire de l'entrelaceur externe : $I \cdot (I - 1) \cdot M / 2$ octets, avec $M = 17$ (soit 1 122 octets).
- Débit utile DVB-T ($N_{data} = 6\,048$ porteuses de données en 8k, $1\,512$ en 2k ; $T_s = T_u + \Delta$) :

$$
R_u = \frac{N_{data} \cdot \log_2 M \cdot CR \cdot \frac{188}{204}}{T_s}
$$

Exemple : 64QAM, $CR = 2/3$, GI = 1/4, 8 MHz $\rightarrow 6\,048 \times 6 \times 2/3 \times 0{,}9216 / 1\,120\ \mu\mathrm{s} = \mathbf{19{,}91\ \mathrm{Mbit/s}}$.

### F3.13 — Filtre Packet ID (PID)

- **Rôle** : ne laisser passer vers l'USB que les paquets du Transport Stream utiles (une chaîne TV parmi le multiplex), pour réduire le débit.
- **Principe** : chaque paquet TS de 188 octets commence par l'octet de synchronisation `0x47`, suivi d'un en-tête qui contient un identifiant PID sur 13 bits (vidéo, audio, tables de service…).

**Algorithme** :

1. Se caler sur l'octet `0x47` tous les 188 octets.
2. Extraire le PID : $\mathrm{PID} = ((\text{octet}_1\ \&\ \text{0x1F}) \ll 8) \mid \text{octet}_2$.
3. Le comparer aux 32 valeurs programmées (PID0 à PID31), dont chacune est activée par un bit de `en_PID`.
4. Selon `mode_PID` : transmettre les paquets qui correspondent (0) ou les rejeter (1).
5. Selon `err_pass` : transmettre ou rejeter les paquets marqués erronés par le Reed-Solomon (bit `transport_error_indicator`).

| Registre | Page / offset | Rôle |
| --- | --- | --- |
| `enable_PID` | 0 / 0x61 bit 7 | Active la sortie du filtre |
| `mode_PID` | 0 / 0x61 bit 6 | 0 = passer les PID trouvés, 1 = les rejeter |
| `err_pass` | 0 / 0x61 bit 5 | 1 = passer les paquets erronés |
| `en_PID[31:0]` | 0 / 0x62–0x65 | Activation individuelle des 32 filtres |
| PID0 à PID31 | 0 / 0x66–0xA5 | Valeurs de PID sur 13 bits |

- **Dimensionnement** : par défaut tout passe ($\sim 20\ \mathrm{Mbit/s}$ pour un multiplex). Filtrer une seule chaîne ramène le débit USB à quelques Mbit/s.

**Traitements complémentaires non représentés sur le synoptique** :

- **Rejet d'interférence co-canal** (`en_cci`) : détecte et supprime un brouilleur à bande étroite (par exemple une porteuse analogique) dans le canal.
- **Annulation du bruit impulsif** (`en_inc`) : repère les impulsions de forte amplitude dans le domaine temporel et les neutralise avant la FFT ; le compteur `inc_det_cnt` indique leur nombre.

### F3.14 — Interface USB et mode SDR

- **Rôle** : transférer vers le PC soit le Transport Stream (mode TV, depuis F3.13), soit directement les échantillons I/Q du resampler F3.7 (mode SDR, flèche pointillée). En mode SDR, toute la démodulation se fait en logiciel.
- **Format SDR** : échantillons 8 bits non signés, entrelacés $I, Q, I, Q\dots$ ; conversion logicielle $x = (\text{octet} - 127{,}5) / 127{,}5$.

$$
D_{USB} = f_s \times 2\ \text{octets} \qquad f_s = 2{,}4\ \mathrm{MS/s} \Rightarrow 4{,}8\ \mathrm{Mo/s} = 38{,}4\ \mathrm{Mbit/s}
$$

| Élément | Détail | Source |
| --- | --- | --- |
| EP0 (control) | Lecture/écriture des registres par commandes vendeur (`0x40` écriture, `0xC0` lecture ; `wIndex` = bloc et page) | Datasheet §11.2 |
| EPA (data) | Bulk ou isochrone, transfère le flux | Datasheet §11.1 |
| `USB_EPA_MAXPKT` | 64 octets par défaut ; librtlsdr le passe à 512 octets en High Speed | Datasheet §11.4.3, librtlsdr |
| `USB_EPA_FIFO_CFG` | FIFO de 1 à 10 blocs de 188 octets ; compteur de blocs perdus | Datasheet §11.4.4 |
| `USB_EPA_CTL` bit 9 | Reset du FIFO, avant chaque démarrage d'acquisition | Datasheet §11.4.2 |

**Dimensionnement** :

- USB 2.0 High Speed : 480 Mbit/s nominal, 35 à 40 Mo/s utiles en bulk ; 3,2 MS/s ne demande que 6,4 Mo/s. En Full Speed (12 Mbit/s), même 1 MS/s ne passe pas.
- Le FIFO interne ne fait que 1 880 octets, soit moins de 0,4 ms à 2,4 MS/s : l'hôte doit toujours avoir plusieurs transferts en attente (librtlsdr : 15 buffers de 256 Ko, mode asynchrone).
- Latence : un buffer de 256 Ko = environ 55 ms à 2,4 MS/s. Des buffers plus petits réduisent la latence mais augmentent la charge CPU.
- Budget CPU de la chaîne logicielle = opérations par échantillon $\times f_s$.

## 6. Modulations et rappels statistiques

### 6.1 Modulations de phase

| Modulation | Bits / symbole | Phases de référence $\theta_{ref}$ | $E_b/N_0$ pour $\mathrm{BER} = 10^{-6}$ (canal AWGN, sans codage) |
| --- | --- | --- | --- |
| BPSK | 1 | $0$ (bit 0), $\pi$ (bit 1) | $\approx 10{,}5\ \mathrm{dB}$ |
| QPSK | 2 | $+\pi/4, +3\pi/4, -3\pi/4, -\pi/4$ ($45^\circ, 135^\circ, -135^\circ, -45^\circ$) | $\approx 10{,}5\ \mathrm{dB}$ |
| 8PSK | 3 | $k \cdot \pi/4$ | $\approx 14\ \mathrm{dB}$ |

La QPSK transporte deux fois plus de bits que la BPSK dans la même bande, pour le même $E_b/N_0$ : ce sont deux BPSK indépendantes sur $I$ et $Q$.

### 6.2 Passage $E_b/N_0 \rightarrow \mathrm{SNR}$ (pour le bilan de liaison)

$$
SNR\,[\mathrm{dB}] = \frac{E_b}{N_0}\,[\mathrm{dB}] + 10\log_{10}\left(\frac{R_b}{B}\right)
$$

Ce SNR requis est celui à injecter dans la formule de sensibilité (F2.4). Exemple QPSK 200 kbit/s dans $B = 135\ \mathrm{kHz}$ : $\mathrm{SNR} = 10{,}5 + 1{,}7 = 12{,}2\ \mathrm{dB}$.

### 6.3 Rappels statistiques

- **Moyenne** : $\bar{x} = \frac{1}{N} \sum_{i=1}^{N} x_i$.
- **Variance** : moyenne des écarts au carré. Pour un bruit centré, la variance est la puissance du bruit.

$$
\mathrm{Var}(X) = \sigma^2 = \frac{1}{N}\sum_{i=1}^{N}(x_i - \bar{x})^2 \qquad \sigma = \sqrt{\mathrm{Var}(X)}
$$

- **Covariance** : mesure si deux grandeurs varient ensemble.

$$
\mathrm{Cov}(X, Y) = \frac{1}{N}\sum_{i=1}^{N}(x_i - \bar{x})(y_i - \bar{y}) \qquad \rho_{XY} = \frac{\mathrm{Cov}(X,Y)}{\sigma_X\,\sigma_Y}
$$

- $\mathrm{Cov} > 0$ : $X$ et $Y$ varient dans le même sens ; $\mathrm{Cov} < 0$ : en sens opposé.
- $\mathrm{Cov} = 0$ : pas de relation **linéaire** (ce qui ne veut pas dire indépendance).
- $\rho$, coefficient de corrélation, est normalisé entre $-1$ et $+1$. Application : $I$ et $Q$ d'un signal équilibré sont décorrélés ; une corrélation résiduelle révèle un déséquilibre de phase IQ (compensation IQ, chapitre DDC).

- **Probabilité conditionnelle et théorème de Bayes** :

$$
P(A \mid B) = \frac{P(A \cap B)}{P(B)} = \frac{P(B \mid A)\,P(A)}{P(B)}
$$

Application : une décision optimale choisit le symbole $A$ qui maximise $P(A \mid \text{reçu } B)$. Si les symboles sont équiprobables, cela revient à maximiser $P(B \mid A)$, c'est-à-dire choisir le point de constellation le plus proche.

## 7. Exemple de dimensionnement complet

Cahier des charges : recevoir une liaison **QPSK à 200 kbit/s, roll-off $\alpha = 0{,}35$, porteuse 433,92 MHz**, avec une clé RTL2832U + R828D en mode SDR. Résultat : un débit USB de 2,4 MS/s, décimé par 6 en logiciel à 400 kS/s (4 échantillons par symbole), convient. Il faut une référence TCXO 1 ppm, ou sinon une estimation grossière de fréquence.

| Étape | Calcul | Résultat | Fonction |
| --- | --- | --- | --- |
| 1. Bande utile | $R_s = 200\text{k} / 2$ ; $B = 100\text{k} \times 1{,}35$ | $R_s = 100\ \mathrm{kBd}$ ; $B = 135\ \mathrm{kHz}$ | Rappels 1.4 |
| 2. Erreur de fréquence | $433{,}92\ \mathrm{MHz} \times 1\ \mathrm{ppm}$ (TCXO) / $\times 30\ \mathrm{ppm}$ (quartz) | $\pm 434\ \mathrm{Hz}$ / $\pm 13{,}0\ \mathrm{kHz}$ | F0 |
| 3. Accord tuner | $f_{LO} = f_{RF} + f_{IF}$ | 437,49 MHz (high-side, spectre inversé) | F2.1, F2.3 |
| 4. Fréquence image | $f_{RF} + 2 \times 3{,}57\ \mathrm{MHz}$ | 441,06 MHz, à rejeter par le tuner | F2.3 |
| 5. Zone de Nyquist ADC | $3{,}57\ \mathrm{MHz} < 14{,}4\ \mathrm{MHz}$ | 1re zone, $f_{IF\_D} = 3{,}57\ \mathrm{MHz}$ | F3.2 |
| 6. Registre NCO | $-\lfloor 3{,}57 / 28{,}8 \times 2^{22} \rfloor$ | $-519\,918 \rightarrow \text{0x381112}$, `spec_inv` = 1 | F3.5, F3.4 |
| 7. Débit de sortie | $f_s \ge B + 2 \times \Delta f$, valeur sûre USB | 2,4 MS/s | F3.7 |
| 8. Registre resampler | $\lfloor 28{,}8 / 2{,}4 \times 2^{22} \rfloor$ | $50\,331\,648 \rightarrow \text{0x3000000}$ | F3.7 |
| 9. Débit USB | $2{,}4\ \mathrm{MS/s} \times 2\ \text{octets}$ | 4,8 Mo/s (38,4 Mbit/s), USB 2.0 HS | USB |
| 10. Décimation logicielle | $2{,}4\ \mathrm{MS/s} / 6$ | 400 kS/s = 4 éch./symbole | F3.7 (logiciel) |
| 11. Filtre avant décimation | coupure $\approx B/2 + \Delta f$ ; atténué à 200 kHz | $f_c \approx 70\ \mathrm{kHz}$ (TCXO) à $80\ \mathrm{kHz}$ (quartz) | F3.6 (logiciel) |
| 12. Plage d'acquisition porteuse | $R_s / (2M)$, $M = 4$ | $\pm 12{,}5\ \mathrm{kHz}$ : OK avec TCXO, insuffisant avec quartz $\pm 30\ \mathrm{ppm}$ | F3.8 |
| 13. Boucle de phase | $B_L \cdot T = 0{,}01$, $\zeta = 0{,}707$ | $B_L \approx 1\ \mathrm{kHz}$ à $R_s = 100\ \mathrm{kBd}$ | F3.8 |
| 14. Timing | Gardner, 2 éch./symbole après décimation par 2 | 200 kS/s en entrée du détecteur | F3.8 |
| 15. SNR requis | $E_b/N_0 = 10{,}5\ \mathrm{dB} + 10\log(200\text{k}/135\text{k})$ | 12,2 dB pour $\mathrm{BER} = 10^{-6}$ | Rappels 6.2 |
| 16. Sensibilité | $-174 + 10\log(135\,000) + NF + SNR$ | $\approx -104{,}5\ \mathrm{dBm}$ avec $NF = 6\ \mathrm{dB}$ | F2.4 |
| 17. Dynamique ADC | $49{,}9\ \mathrm{dB} + 10\log(28{,}8\text{M} / 270\text{k})$ | $\approx 70\ \mathrm{dB}$ théoriques dans la bande | F3.2 |

Le facteur de bruit de 6 dB (tuner + pertes du front-end) est une **hypothèse** de travail : à remplacer par la valeur mesurée ou celle de la fiche du R828D. Le seuil $\mathrm{BER} = 10^{-6}$ suppose un canal sans codage correcteur ; un FEC réduit l'$E_b/N_0$ requis.

## 8. Limitations du récepteur

La clé RTL2832U + R828D reçoit bien les signaux étroits sous 1,766 GHz. Elle ne peut ni atteindre les bandes plus hautes, ni démoduler entièrement les signaux larges.

### 8.1 Les trois limites matérielles

| Limite | Valeur | Origine | Section |
| --- | --- | --- | --- |
| Plage d'accord | $\approx 24\ \mathrm{MHz} - 1{,}766\ \mathrm{GHz}$ | VCO de 1,77 à 3,54 GHz, diviseurs de 2 à 64 | F2.1 |
| Bande observable instantanée | $\approx 2{,}4\ \mathrm{MHz}$ (2 MHz exploitables), 3,2 MHz au maximum | Débit I/Q de sortie limité par le resampler et l'USB | F3.2, F3.7, F3.14 |
| Dynamique | 8 bits | ADC 8 bits et échantillons I/Q 8 bits en sortie USB : un signal fort voisin masque un signal faible | F3.2 |

Pour observer un signal, deux conditions doivent être réunies :

1. **Sa fréquence doit être dans la plage d'accord du tuner.** Sinon, il faut un convertisseur externe : upconverter sous 24 MHz (F1.6), downconverter au-dessus de 1,766 GHz.
2. **Son canal doit tenir dans la bande observable.** Sinon, on voit une partie du spectre, mais on ne peut pas démoduler le signal entier.

### 8.2 Application aux systèmes courants

| Système | Bandes utilisées en France (liaison descendante) | Largeur d'un canal | Dans la plage du tuner ? | Ce qu'on peut faire |
| --- | --- | --- | --- | --- |
| Wi-Fi | 2,4 GHz ; 5 GHz | 20 à 160 MHz | Non | Rien sans downconverter. Même avec, le canal est 10 à 60 fois trop large : on ne verrait qu'un morceau du spectre. |
| 2G (GSM) | 900 MHz (925–960 MHz) | 200 kHz | Oui | Observation et décodage des canaux de signalisation (outils comme `gr-gsm`). |
| 2G (GSM) | 1800 MHz (1805–1880 MHz) | 200 kHz | Non (au-dessus de 1,766 GHz) | Rien sans downconverter. |
| 3G (UMTS) | 900 MHz ; 2100 MHz | 5 MHz | 900 : oui ; 2100 : non | À 900 MHz, on voit une partie du canal ; démodulation complète impossible ($5\ \mathrm{MHz} > 2{,}4\ \mathrm{MHz}$). |
| 4G (LTE) | 700, 800, 900 MHz | 5 à 20 MHz | Oui | Spectre partiel ; décodage des signaux de synchronisation et des informations de base de la cellule (voir 8.3). |
| 4G (LTE) | 1800, 2100, 2600 MHz | 5 à 20 MHz | Non | Rien sans downconverter. |

### 8.3 Le cas de la 4G

Un canal LTE fait 10 à 20 MHz, bien plus que les 2,4 MHz observables. Mais les signaux de synchronisation (PSS/SSS) et le canal de diffusion de base (PBCH) n'occupent qu'environ 1,08 MHz au centre du canal. Avec une clé RTL-SDR, on peut donc :

- détecter les cellules ;
- mesurer leur décalage de fréquence ;
- lire leur identifiant et leurs paramètres de base.

Des outils comme `LTE-Cell-Scanner` le font. Les données des utilisateurs, réparties sur tout le canal, restent hors de portée.

### 8.4 Synthèse

- **Observable** : 2G à 900 MHz (décodage de la signalisation), 3G et 4G dans les bandes basses (700 à 900 MHz), partiellement.
- **Hors de portée** : Wi-Fi et toutes les bandes au-dessus de 1,766 GHz.
- **Même avec un downconverter**, la largeur des canaux Wi-Fi, 3G et 4G dépasse ce que la clé peut démoduler. Pour ces systèmes, il faut un SDR à large bande instantanée (20 MHz ou plus) montant au-delà de 3 GHz.

### 8.5 Cadre légal

Observer le spectre et analyser les canaux de signalisation est légal. Intercepter ou décoder le contenu des communications d'autrui est interdit en France (secret des correspondances).
