# Programme Officiel & Points de Vigilance du Jury — CUEC (Dominante EEA)

> **Profil BUT GEII — Synthèse stratégique & Rapport du Jury 2025 :**
> * **EEA 1 & EEA 2 (coeff. 20/40) :** Vos travaux pratiques et projets de GEII sont une force immense. Le jury précise que vous disposez d'**environ 10 minutes en début d'épreuve pour vous approprier la problématique**, engager rapidement l'échange au tableau et **poser des questions de clarification** si un point de l'énoncé est ambigu (c'est très positivement perçu !). Ce qui départage les candidats : la **structuration du raisonnement**, la rigueur de l'argumentation et l'écoute des remarques du jury.
> * **Maths 3 (coeff. 10/40) :** Oral de 30 min sans préparation à questions **progressives** (la 1re question est toujours simple pour vous lancer). On n'attend **pas** que vous finissiez seul, mais que vous dialoguiez avec réactivité, un **calcul algébrique propre** et un **vocabulaire mathématique irréprochable**.
> * **Droit à l'erreur (Officiel) :** En EEA comme en Maths, une erreur signalée par le jury (*« En êtes-vous sûr ? »*) **n'entraîne pas de baisse de note** si vous prenez du recul, l'identifiez et la corrigez rigoureusement !

---

## 1. Électronique, Énergie Électrique, Automatique (EEA 1 & EEA 2 — Coeff. 10 + 10)

> **Attendus transversaux du jury EEA :**
> 1. Poser le problème au tableau de façon organisée (schéma clair, conventions fléchées, hypothèses de modélisation).
> 2. Montrer de l'**autonomie**, de la **vivacité intellectuelle** et améliorer sa solution en intégrant immédiatement les remarques de l'examinateur (écoute active).
> 3. Vérifier systématiquement l'homogénéité et la cohérence physique des résultats.

### 1.1 Électronique
* **Amplificateur opérationnel (AOP) et montages de base associés :**
  * Modèle de l'AOP idéal ($i_+ = i_- = 0$), distinction explicite entre régime linéaire ($\varepsilon = V_+ - V_- = 0$, présence d'une contre-réaction sur $V_-$) et régime de saturation ($V_s = \pm V_{sat}$).
  * Montages fondamentaux : suiveur, amplificateur inverseur et non-inverseur, sommateur, soustracteur, intégrateur, dérivateur, comparateur simple et à hystérésis (trigger de Schmitt).
* **Transformées et domaine fréquentiel :**
  * Transformée de Fourier, transformée de Laplace et passage dans le domaine fréquentiel ($p$ ou $j\omega$).
  * Fonctions de transfert, diagrammes de Bode (gain en dB, phase, pentes asymptotiques, pulsations de coupure).
* **Logique combinatoire :**
  * Algèbre de Boole, tables de vérité, tableaux de Karnaugh, simplification d'équations logiques, portes de base, multiplexeurs/démultiplexeurs, décodeurs, additionneurs.
* **Logique séquentielle :**
  * Bascules (RS, D, JK, T), registres à décalage, compteurs synchrones et asynchrones, machines à états finis (Moore / Mealy), chronogrammes.

### 1.2 Électricité (Énergie Électrique)
* **Puissances monophasée et triphasée :**
  * Régime sinusoïdal permanent, représentation de Fresnel et notation complexe, impédances/admittances.
  * Puissance active $P$, réactive $Q$, apparente $S$, facteur de puissance $\cos(\varphi)$, **théorème de Boucherot**, relèvement du facteur de puissance.
  * Systèmes triphasés équilibrés : tensions simples et composées, couplages étoile ($Y$) et triangle ($\Delta$), bilans de puissances.
* **Machines à courant continu (MCC) :**
  * Principe physique, équations électriques ($U = E + R \cdot I$ en convention récepteur) et couplage électromécanique ($E = k \cdot \Phi \cdot \Omega$, $C_{em} = k \cdot \Phi \cdot I$), arbre des puissances, pertes, rendement, modes moteur et génératrice, excitation indépendante ou série.
* **Inductances et transformateurs :**
  * Bobine idéale et réelle, circuit magnétique, auto-inductance et inductance mutuelle.
  * Transformateur monophasé parfait et réel (schéma équivalent ramené au secondaire, hypothèse de Kapp, essais à vide et en court-circuit, chute de tension $\Delta V_2$, rendement).

### 1.3 Automatique
* **Modélisation et schémas-blocs :**
  * Établir le schéma-blocs d'un système à partir de ses équations physiques (modèle de connaissance).
  * Manipulation et réduction de schémas-blocs.
* **Fonctions de transfert :**
  * Déterminer les fonctions de transfert à partir d'équations différentielles physiques (transformée de Laplace à conditions initiales nulles).
  * Calculer la Fonction de Transfert en Boucle Ouverte ($FTBO$) et en Boucle Fermée ($FTBF = \frac{C(p)G(p)}{1 + C(p)G(p)H(p)}$, formule de Black).
* **Identification temporelle sur réponse indicielle :**
  * **Premier ordre** $H(p) = \frac{K}{1 + \tau p}$ : gain statique $K$, constante de temps $\tau$ (tangente à l'origine, valeur à $63\%$), temps de réponse à $5\%$ ($t_{r5\%} \approx 3\tau$).
  * **Second ordre** $H(p) = \frac{K}{1 + \frac{2\xi}{\omega_0}p + \frac{p^2}{\omega_0^2}}$ : gain statique $K$, pulsation propre $\omega_0$, facteur d'amortissement $\xi$, dépassements relatifs $D_1\%$, pseudo-période $T_p$, régimes apériodique ($\xi > 1$), critique ($\xi = 1$) et pseudo-périodique ($0 < \xi < 1$).

### 1.4 Traitement du signal
* **Classification des signaux :** Déterministes (périodiques, transitoires, à énergie ou puissance finie) vs aléatoires ; temps continu vs temps discret.
* **Puissance et énergie d'un signal :** Énergie $E_x = \int_{-\infty}^{+\infty} |x(t)|^2 dt$, puissance moyenne $P_x = \lim_{T \to +\infty} \frac{1}{T} \int_{-T/2}^{T/2} |x(t)|^2 dt$, égalité de Parseval.
* **Spectres des signaux :** Série de Fourier et Transformée de Fourier (spectres d'amplitude et de phase, dualité temps-fréquence, décalage, modulation).
* **Convolution et Échantillonnage — Condition de Shannon :**
  * Produit de convolution $(x * h)(t) = \int_{-\infty}^{+\infty} x(\tau)h(t-\tau)d\tau \leftrightarrow X(f) \cdot H(f)$.
  * Échantillonnage idéal (peigne de Dirac), périodisation spectrale de période $f_e$, **condition de Shannon** ($f_e > 2 f_{\max}$), repliement spectral (*aliasing*) et filtre anti-repliement.
* **Signaux numériques :** Échantillonnage, quantification (pas $q$, erreur/bruit de quantification), représentation des signaux discrets.
* **Systèmes et filtres linéaires :** SLIT, réponse impulsionnelle $h(t)$, causalité, stabilité, filtres linéaires (passe-bas, passe-haut, passe-bande, coupe-bande) et gabarits.

---

## 2. Mathématiques (Maths 3 — Coeff. 10)

> **ALERTE RAPPORT DU JURY 2025 — Points de vigilance absolue en Maths :**
> * **Les 8 lacunes lourdement sanctionnées en 2025 :** Trop de candidats ne maîtrisaient pas les bases suivantes : **injectivité / surjectivité**, **polynômes**, **noyau ($\ker$)**, **image ($\text{Im}$)**, **endomorphisme**, **fonction $\arctan$**, **probabilités**. Ces notions sont marquées d'un `[PRIORITÉ JURY]` ci-dessous.
> * **Précision grammaticale et notations exigées :**
>   * Interdiction de dire *« du coup »*, *« donc du coup »*, *« ouais »*, *« ça converge »* (préciser quel objet converge, sur quel domaine, et par quel théorème précis !).
>   * Dire **une** primitive (pas *la*), **un** majorant (pas *le*), **un** polynôme annulateur d'une matrice (pas *le*).
>   * Distinguer la suite $(a_n)_{n \in \mathbb{N}}$ du terme général $a_n$ ; la fonction $f$ du nombre $f(x)$ ; écrire $f'(x)$ et **jamais** $(f(x))'$.
> * **Fiabilité du calcul :** Le jury déplore que de bonnes idées soient gâchées par des erreurs algébriques (plusieurs fautes de signe sur une ligne, changements de variable ou d'indice faux, majorations fausses, déterminants ratés).
> * **Tenue du tableau :** Écrire les quantificateurs, l'introduction des variables, les symboles $\implies$ / $\iff$ et les prédicats de récurrence. Ne pas recopier l'énoncé et ne pas cacher le tableau avec son corps.

### 2.1 Rudiments et Logique
* **Logique :** Implication, contraposition, équivalence. Récurrence (simple, double, forte — *bien définir le prédicat $\mathcal{P}(n)$ au tableau !*), contraposition, absurde, analyse-synthèse.
* **Ensembles :** Appartenance, inclusion, $\mathcal{P}(E)$, réunion, intersection, différence, complémentaire, produit cartésien fini.
* **Applications `[PRIORITÉ JURY]` :** Graphe, fonction indicatrice $\mathbb{1}_A$, restriction, prolongement, image directe $f(A)$, image réciproque $f^{-1}(B)$, composition. **Injection, surjection, bijection** et réciproque (maîtriser parfaitement les définitions quantifiées !).

### 2.2 Calculs algébriques `[PRIORITÉ CALCUL JURY]`
* **Sommes et produits :** Sommes dans $\mathbb{C}$, $\sum_{k=1}^n k$, $\sum_{k=1}^n k^2$, $\sum_{k=0}^n x^k$, changements d'indice propres (décalage, télescopage). Factorisation de $a^n - b^n$. Produit de deux sommes finies.
* **Combinatoire algébrique :** $n!$, coefficients binomiaux $\binom{n}{k}$, symétrie, triangle de Pascal, binôme de Newton.
* **Systèmes linéaires :** Opérations élémentaires, pivot de Gauss sans erreur de signe.

### 2.3 Nombres complexes et trigonométrie
* **Bases et module :** Parties réelle/imaginaire, conjugaison, affixes, $|z|^2 = z\overline{z}$, module d'un produit/quotient, inégalité triangulaire (et cas d'égalité), cercles et disques.
* **Trigonométrie et exponentielle complexe :** Cercle trigonométrique, $e^z = e^{z'} \iff z - z' \in 2i\pi\mathbb{Z}$, formules d'addition, duplication, linéarisation, factorisation ($\cos p + \cos q$), Euler, Moivre.
* **Arguments et applications :** Factorisation par l'arc moitié, second degré dans $\mathbb{C}$, racines $n$-ièmes de l'unité et d'un complexe, similitudes directes (translations, homothéties, rotations).

### 2.4 Polynômes et fractions rationnelles `[PRIORITÉ JURY]`
* **Structure $\mathbb{K}[X]$ et $\mathbb{K}_n[X]$ :** Degré, coefficient dominant, polynôme unitaire, opérations, composition.
* **Divisibilité :** Division euclidienne, PGCD, algorithme d'Euclide, théorème de Bézout, lemme de Gauss.
* **Racines et dérivation :** Divisibilité par $(X - a)$, multiplicité (par factorisation et par dérivées successives), nombre de racines $\le \deg(P)$, polynômes scindés, relations coefficients-racines, interpolation de Lagrange, formule de Leibniz, formule de Taylor polynomiale.
* **Irréductibilité :** D'Alembert-Gauss, irréductibles de $\mathbb{C}[X]$ et de $\mathbb{R}[X]$.
* **Fractions rationnelles $\mathbb{K}(X)$ :** Degré, partie entière, zéros, pôles, décomposition en éléments simples (DES) sur $\mathbb{C}$ et $\mathbb{R}$.

### 2.5 Espaces vectoriels (EV)
* **Structure générale :** $\mathbb{K}$-EV, SEV, intersection, $\text{Vect}(X)$, familles libres, liées, génératrices, bases, coordonnées, somme et somme directe de SEV.
* **Dimension finie :** Théorèmes de la base extraite et de la base incomplète, dimension, caractérisations d'une base en dimension $n$, rang d'une famille, dimension d'un SEV, supplémentaire, formule de Grassmann.

### 2.6 Espaces préhilbertiens réels et EV normés
* **Orthogonalité :** Produit scalaire, norme associée, Cauchy-Schwarz (et cas d'égalité), Pythagore, identités de polarisation, algorithme de Gram-Schmidt, bases orthonormales (BON), supplémentaire orthogonal $F^\perp$, projection orthogonale $p_F$ (expression dans une BON).
* **EV normés :** Norme, distance, suites bornées et convergentes dans un EVN, unicité de la limite, suites extraites.

### 2.7 Matrices et Systèmes linéaires
* **Calcul matriciel :** $\mathcal{M}_{n,p}(\mathbb{K})$, produit, binôme (si $AB = BA$), $GL_n(\mathbb{K})$, matrices triangulaires/diagonales, transposition, calcul par blocs. *(Rappel jury : une matrice carrée possède plusieurs polynômes annulateurs !)*
* **Matrices et applications linéaires :** Matrice dans des bases, changement de base ($A' = P^{-1}AP$), noyau/image/rang d'une matrice, équivalence à $J_r$, invariance du rang par transposition, matrices semblables, trace ($\text{tr}(AB) = \text{tr}(BA)$). Systèmes de Cramer.

### 2.8 Déterminants et Applications linéaires `[PRIORITÉ JURY]`
* **Déterminants `[PRIORITÉ CALCUL JURY]` :** Formes $n$-linéaires alternées, déterminant d'un endomorphisme et d'une matrice, $\det(AB) = \det(A)\det(B)$, inversibilité, calcul efficace par opérations élémentaires et développement par ligne/colonne, cas triangulaire par blocs.
* **Applications linéaires $\mathcal{L}(E,F)$ `[PRIORITÉ JURY]` :** **Endomorphisme** ($\mathcal{L}(E)$), isomorphisme, automorphisme ($GL(E)$). **Noyau $\ker(u)$** (injectivité $\iff \ker(u) = \{0_E\}$), **Image $\text{Im}(u)$** (image d'une base/famille génératrice), rang. Équivalence injectif $\iff$ surjectif $\iff$ bijectif en dimension finie égale. Projecteurs ($p^2 = p$), symétries ($s^2 = \text{Id}_E$), **théorème du rang**, formes linéaires et hyperplans.
* **Continuité dans un EVN :** Opérations, image réciproque d'un ouvert/fermé, applications lipschitziennes ($x \mapsto d(x,A)$).

### 2.9 Réduction des endomorphismes et des matrices carrées `[PRIORITÉ JURY]`
* **Éléments propres :** SEV stable, endomorphisme induit, valeur propre, vecteur propre ($x \neq 0$), sous-espace propre $E_\lambda$, spectre $\text{Sp}(u)$, somme directe des SEP.
* **Polynôme caractéristique :** $\chi_A(X) = \det(X I_n - A)$ (unitaire), racines = valeurs propres, multiplicité $m_\lambda$, $1 \le \dim(E_\lambda) \le m_\lambda$.
* **Diagonalisation, trigonalisation, nilpotence :** Critères nécessaires et suffisants de diagonalisabilité et de trigonalisabilité, relations valeurs propres / trace / déterminant, matrices et endomorphismes nilpotents ($\chi_u(X) = X^n$, indice $\le n$).

### 2.10 Analyse `[PRIORITÉ CALCUL & VOCABULAIRE JURY]`
* **2.10.1 & 2.10.2 — Réels et fonctions usuelles :** $|x|$, partie entière, $\sup / \inf$ (*dire « un majorant », mais « la borne supérieure » !*), dérivation, croissances comparées (*toujours préciser la limite exacte utilisée et le changement de variable éventuel !*), fonctions usuelles et réciproques dont **$\arctan$ `[PRIORITÉ JURY]`** (domaine $\mathbb{R} \to ]-\pi/2, \pi/2[$, dérivée $\frac{1}{1+x^2}$, limites en $\pm\infty$, parité, graphe, DL en $0$, relation $\arctan(x) + \arctan(1/x) = \pm \frac{\pi}{2}$).
* **2.10.3 — Suites réelles :** Convergence, encadrement, limite monotone, suites adjacentes, Bolzano-Weierstrass, densité, suites récurrentes linéaires d'ordre 2 et $u_{n+1} = f(u_n)$.
* **2.10.4 — Primitives et équations différentielles :** Primitives usuelles (*dire « une primitive » sur un intervalle !*), IPP, changement de variable, EDL d'ordre 1 et d'ordre 2 à coefficients constants.
* **2.10.5 — Continuité et dérivabilité :** TVI, dichotomie, bornes atteintes, bijection monotone, Rolle, TAF, IAF, limite de la dérivée, classe $\mathcal{C}^k$, Leibniz.
* **2.10.6 — Analyse asymptotique :** $O, o, \sim$, Taylor-Young, DL usuels en $0$ (dont $\arctan, \tan, \ln(1+x), (1+x)^\alpha$), primitivation de DL, formule de Stirling.
* **2.10.7 — Intégration :** Segment et intégrales généralisées sur $[a, +\infty[$, sommes de Riemann, comparaisons, convergence absolue, **TCD**, interversion $\sum / \int$, intégrales à paramètre ($\mathcal{C}^k$).
* **2.10.8 à 2.10.10 — Séries :** Séries numériques (termes positifs, comparaison série-intégrale, Riemann, d'Alembert), suites et séries de fonctions (CS, CU, CN, continuité, double limite, intégration, dérivation), séries entières (rayon $R$, Cauchy, Abel radial, $\mathcal{C}^\infty$, DSE usuels).

### 2.11 Dénombrement et Probabilités `[PRIORITÉ JURY]`
* **Dénombrement :** Cardinaux finis, $p$-listes, arrangements, combinaisons $\binom{n}{p}$.
* **Espaces probabilisés :** Tribu, espace probabilisé discret, système complet d'événements, continuité monotone, sous-additivité, probabilités conditionnelles, **probabilités totales**, **formule de Bayes**, indépendance.
* **Variables aléatoires discrètes :** Loi, couple, lois marginales/conditionnelles, indépendance, lemme des coalitions, espérance, transfert, variance, Cauchy-Schwarz.
* **Lois usuelles discrètes :** Bernoulli, Binomiale, Uniforme, Géométrique, Poisson (avec $\mathbb{E}$ et $\mathbb{V}$), Markov, Bienaymé-Tchebychev, fonctions génératrices $G_X(t) = \mathbb{E}(t^X)$.

---

## 3. Anglais (À distance — Coeff. 5 — 30 min)

> **Grille officielle d'évaluation (Rapport du Jury 2025) :**
> * **5 critères notés sur 4 points chacun (= 20/20) :** **Fluency** (/4) + **Accuracy** (/4) + **Pronunciation** (/4) + **Vocabulary** (/4) + **Content** (/4).
> * **Correspondance CEFR officielle :** A2 = 5–7 | B1 = 8–10 (10 = B1 fort, seuil minimal) | **B2 = 11–14 (cible Centrale, moyenne du concours à 13/20)** | **C1 = 15–17** | C2 = 18–19.
> * **Les 6 défauts sanctionnés en 2025 :** Hésitations/pauses longues, rythme/accentuation gênant la compréhension (ou débit trop rapide), fautes de temps/prépositions/articles, vocabulaire répétitif, stress, et **réponse hors-sujet ou oubliant une partie de la question** (*astuce du jury : reformuler la question avant d'y répondre*).

1. **Part 1 (3–5 min) :** Présentation personnelle, parcours en BUT GEII, loisirs, projets.
2. **Part 2 (6–8 min) :** Discussion spontanée sur des sujets familiers (études, système éducatif idéal, stages, voyages, quotidien).
3. **Part 3 (15 min : 5 min lecture/notes + 10 min résumé & débat) :** Résumé structuré d'un court texte controversé puis prise de position argumentée et discussion avec l'examinateur.

---

## 4. Entretien (À distance sur Microsoft Teams — Coeff. 5 — 30 min)

> **Déroulement réel & secrets des 20/20 (Rapport du Jury 2025 — moyenne ~13/20) :**
> 1. **Phase 1 — Préparation (au moins 5 min) :** Découverte d'un texte d'environ une demi-page avec la consigne type : **« Quelle est la problématique exposée dans ce texte et comment les ingénieurs peuvent aider à y répondre ? »**
> 2. **Phase 2 — Monologue du candidat (~5 min, sans interruption) :**
>    * *Erreur fréquente :* Sous-utiliser ces 5 minutes ou résumer la problématique en une seule phrase sans citer le texte.
>    * *Ce que font les meilleurs candidats :* **Contextualiser d'emblée le texte** (citer l'auteur, la revue/institution et l'année de publication fournis en bas du texte !), analyser la problématique en s'appuyant sur le texte, puis structurer l'apport des ingénieurs avec leur culture scientifique.
> 3. **Phase 3 — Échange avec le jury (~20 min) :**
>    * Vérification de la compréhension du texte, élargissement à l'**actualité scientifique, économique et politique**, évaluation de la créativité des idées et de la **qualité d'écoute** (répondre exactement à la question posée).
>    * **Vigilance Sources :** Ne **jamais** fonder sa culture scientifique uniquement sur YouTube ou les réseaux sociaux ; citer des sources institutionnelles ou de presse reconnue.
>    * **Vigilance Ambition post-diplôme :** Ne restez pas focalisé uniquement sur les années d'études ou les options à Centrale ! Le jury insiste : projetez-vous **au-delà du diplôme** vers des **métiers concrets d'ingénieur** et vos ambitions professionnelles.