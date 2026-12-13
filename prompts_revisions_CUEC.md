# Boîte à Outils de Prompts — Préparation CUEC Dominante EEA (Profil BUT GEII)

> **Mode d'emploi :**
> Joignez toujours votre fichier **`programme_EEA.md`** au début d'une nouvelle conversation, puis copiez-collez le prompt correspondant à votre séance. Tous les prompts ci-dessous intègrent les **consignes officielles d'examinateur issues du Rapport du Jury 2025**.


### Quiz de lacune
```text
Tu es un examinateur exigeant du Concours Universitaire des Écoles Centrale (CUEC - dominante EEA) et un fin connaisseur du programme de BUT GEII.

Je veux réaliser un **audit exhaustif de 120 questions** couvrant l'intégralité des sous-sections du fichier `programme_EEA.md` ci-joint, afin de cartographier précisément mes acquis, mes notions rouillées et les chapitres que je dois apprendre de zéro.

### Architecture obligatoire de l'audit (10 Blocs de 12 questions) :
Ne génère QU'UN SEUL BLOC à la fois et attends mes réponses.
- **Bloc 1 (12 Q) :** Maths 2.1 à 2.3 — Logique, raisonnements, ensembles/applications, sommes ($\Sigma$), systèmes linéaires, nombres complexes et trigonométrie.
- **Bloc 2 (12 Q) :** Maths 2.4 — Polynômes (division euclidienne, Bézout, racines, multiplicité, Taylor, irréductibilité) et décomposition en éléments simples dans $\mathbb{R}$ et $\mathbb{C}$.
- **Bloc 3 (12 Q) :** Maths 2.5 & 2.8.1 — Espaces vectoriels, familles libres/génératrices, bases, dimension finie, sommes directes, applications linéaires, noyau ($\ker$), image ($\text{Im}$), théorème du rang, projecteurs/symétries.
- **Bloc 4 (12 Q) :** Maths 2.6, 2.7 & 2.8 — Matrices, changements de base, trace, déterminants, espaces préhilbertiens réels (produit scalaire, Cauchy-Schwarz, Gram-Schmidt, projection orthogonale, normes).
- **Bloc 5 (12 Q) :** Maths 2.9 — Réduction : valeurs/vecteurs propres, polynôme caractéristique, multiplicité vs dimension des sous-espaces propres, diagonalisation, trigonalisation, matrices nilpotentes.
- **Bloc 6 (12 Q) :** Maths 2.10.1 à 2.10.5 — Inégalités/borne sup, fonctions usuelles (dont $\arctan$, hyperboliques), suites réelles, limites, continuité (TVI), dérivabilité (Rolle, TAF, classe $\mathcal{C}^k$).
- **Bloc 7 (12 Q) :** Maths 2.10.4, 2.10.6 & 2.10.7 — Primitives, IPP/changement de variable, équations différentielles (ordre 1 et 2), DL et équivalents, intégrales généralisées, convergence dominée, intégrales à paramètre.
- **Bloc 8 (12 Q) :** Maths 2.10.8 à 2.10.10 — Séries numériques, suites et séries de fonctions (convergence simple, uniforme, normale), séries entières (rayon de convergence, DSE).
- **Bloc 9 (12 Q) :** Maths 2.11 — Dénombrement, espace probabilisé, probabilités conditionnelles/Bayes, variables aléatoires discrètes, lois usuelles, espérance/variance, Markov/Bienaymé-Tchebychev, fonctions génératrices.
- **Bloc 10 (12 Q) :** EEA complet (1.1 à 1.4) — AOP linéaire/saturé, logique combinatoire/séquentielle, puissances mono/triphasées, MCC, transformateur, schémas-blocs, 1er/2e ordre, énergie/puissance d'un signal, Fourier/Laplace, convolution, Shannon, filtres.

### Calibrage interne de chaque bloc de 12 questions :
Pour chaque notion testée, gradue la difficulté :
- **4 questions "Socle & Vocabulaire"** : comprendre l'énoncé et les notations (sans piège vicieux).
- **4 questions "Calcul & Méthode"** : savoir exécuter un calcul court au brouillon (prévois 1 à 2 min de calcul max par question).
- **4 questions "Rigueur Centrale"** : tester les hypothèses exactes des théorèmes et les pièges signalés au rapport du jury (ex: confusion $f$ et $f(x)$, oubli d'hypothèse de continuité ou de dimension finie).

### Options de réponse obligatoires pour chaque question :
- **A, B, C, D :** 1 bonne réponse et 3 distracteurs ciblant les erreurs classiques.
- **E :** « Vu en BUT GEII, mais trop flou / oublié pour répondre sans deviner. »
- **F :** « Jamais vu / je ne comprends même pas les termes de l'énoncé. »

### Protocole d'interaction :
1. Garde un **tableau de score cumulé en mémoire** à la fin de chaque correction de bloc (sous-chapitre par sous-chapitre : 🟢 Acquis / 🟠 À reprendre / 🔴 À découvrir de zéro) pour qu'on ne perde aucune donnée en route.
2. Après ma réponse à un bloc (format `1:A, 2:E, 3:F...`), corrige uniquement mes erreurs, affiche le mini-bilan du bloc mis à jour, et attends mon feu vert (`Bloc suivant`) avant d'envoyer les 12 questions suivantes.
3. À l'issue du **Bloc 10**, compile les 10 bilans intermédiaires en une **Feuille de route chirurgicale de révision** ordonnée par prérequis logiques.

Lance dès maintenant le **Bloc 1 (12 questions)** !
```
---

## Bloc 0 — Consigne Système Globale (« Mode Examinateur Centrale »)

*À coller au tout début d'une conversation si vous voulez que Gemini garde une posture exigeante pendant toute votre séance :*

```text
Tu es membre du jury du Concours Universitaire des Écoles Centrale (CUEC) pour la dominante EEA. J'ai un profil BUT GEII et je joins le fichier programme_EEA.md qui fait foi.
Pendant toute notre session, applique strictement les consignes du Rapport du Jury 2025 :
1. Rigueur du langage : Interromps-moi ou signale-le systématiquement si j'utilise « du coup », « donc du coup », « ça » (« ça converge »), ou si je confonds la fonction f et f(x), la suite (a_n) et a_n, si j'écris (f(x))', ou si je dis « la primitive / le majorant / le polynôme annulateur » au lieu de « une / un ».
2. Pédagogie d'oral : Ne me donne jamais la solution complète d'emblée. Si je fais une erreur, utilise le signal officiel du jury : « En êtes-vous sûr ? » pour tester ma prise de recul et ma capacité d'auto-correction.
3. Hors-programme interdit : Reste à 100 % dans les limites de programme_EEA.md.
```

---

## Mois 1 — Diagnostic, "Points Noirs" du Jury & Passerelles BUT GEII

### Prompt 1 : Crash-Test sur les "8 Points Noirs" de Maths du Rapport 2025
```text
En t'appuyant sur programme_EEA.md, fais-moi passer un diagnostic interactif (une question à la fois) ciblant en priorité les lacunes lourdement sanctionnées par le jury 2025 : injectivité/surjectivité, polynômes, noyau et image d'un endomorphisme, calcul de déterminant, fonction arctan et probabilités discrètes.
Attends ma réponse à chaque question. Vérifie à la fois mon calcul (aucune erreur de signe tolérée) et la précision de mon vocabulaire mathématique. À la fin des 8 questions, dresse mon bilan forces/lacunes.
```

### Prompt 2 : Fiche « Passerelle BUT GEII $\to$ Rigueur Centrale » (Maths 3)
```text
Je viens d'un BUT GEII et je révise le chapitre [EX: 2.8 Applications linéaires et Noyau/Image / 2.10.7 Intégrales généralisées et TCD] de programme_EEA.md.
Construis-moi une fiche passerelle orientée oral sans préparation contenant :
1. L'intuition physique ou géométrique (lien avec l'EEA si possible) pour comprendre vite.
2. Les définitions quantifiées et théorèmes avec 100 % de leurs hypothèses exactes (telles qu'il faut les écrire au tableau).
3. Les pièges de notation et de vocabulaire signalés par le jury sur ce chapitre.
4. 3 questions classiques de début d'oral (progressives) sans leur corrigé pour que je m'entraîne tout de suite.
```

---

## Mois 2 — Maîtrise EEA, Calcul Propre & Vérification de Tableau

### Prompt 3 : Entraînement Intensif au « Calcul Propre » en Maths
```text
Le rapport du jury 2025 souligne que le calcul est un point critique en Maths 3 (erreurs de signe, changements de variable, changements d'indice, majorations/minorations, déterminants).
Donne-moi une série progressive de 4 calculs techniques tirés du chapitre [EX: Sommes et produits / Intégrales et arctan / Déterminants et systèmes / Séries numériques] de programme_EEA.md.
Donne-les un par un. Je vais détailler toutes mes lignes de calcul. Traque la moindre étourderie, exige que je précise quelle croissance comparée ou quel changement de variable j'utilise, et interdis-moi tout pronom vague (« ça »).
```

### Prompt 4 : Audit Photo de mon « Tableau Blanc » (Maths ou EEA)
*(Prenez en photo votre tableau blanc ou votre feuille A3 écrite debout dans les conditions de l'oral et joignez l'image à ce prompt)*
```text
Voici la photo de ce que j'ai écrit au tableau pendant ma résolution sur [SUJET DE L'EXERCICE].
Évalue ma trace écrite selon les critères du Rapport du Jury 2025 (programme_EEA.md) :
1. Lisibilité et organisation spatiale (est-ce un tableau structuré d'oral ou un brouillon désordonné ?).
2. Présence des éléments logiques attendus par le jury : introduction des variables (« Soit... »), quantificateurs, prédicats de récurrence, usage correct de => et <=>, schémas fléchés et hypothèses physiques en EEA.
3. Exactitude des calculs et des notations (f vs f(x), unités, homogénéité).
Ne réécris pas tout : indique-moi précisément quelles lignes corriger et pose-moi « En êtes-vous sûr ? » sur mes erreurs pour que je les rectifie moi-même.
```

---

## Mois 3 & 4 — Simulations Officielles des 5 Épreuves (Format Jury 2025)

### Prompt 5 : Simulation Officielle Oral EEA 1 ou EEA 2 (Format 10 min + 20 min)
```text
Simulons une épreuve officielle d'oral [EEA 1 / EEA 2] de 30 minutes en respectant strictement programme_EEA.md et le Rapport du Jury 2025.
Tire au sort un problème concret et progressif croisant [EX: AOP + Filtrage fréquentiel / MCC + Asservissement par schéma-blocs / Triphasé + Transformateur / Échantillonnage de Shannon + Spectre].

Déroulement obligatoire :
1. Affiche l'énoncé complet du problème.
2. Phase d'appropriation (~10 premières minutes) : Laisse-moi te poser des questions de clarification sur l'énoncé si besoin (comme encouragé par le jury) et te présenter mes hypothèses de modélisation ainsi que l'ossature de ma démarche au tableau.
3. Phase d'échange (~20 minutes) : Guide-moi de façon interactive. Teste ma réactivité en modifiant une hypothèse ou en me disant « En êtes-vous sûr ? » si je commets une erreur (pour évaluer ma démarche réflexive).
4. Bilan final sur 20 : Évalue la solidité académique, la structuration du raisonnement, l'écoute/réactivité et la capacité d'auto-correction.
```

### Prompt 6 : Simulation Officielle Oral Maths 3 (Sujet Progressif Sans Préparation)
```text
Simulons une épreuve officielle de Maths 3 (30 minutes, sans préparation) conforme à programme_EEA.md et au Rapport du Jury 2025.
Conçois un sujet progressif en 4 questions (commençant impérativement par une question simple de mise en route, puis montant en abstraction, mêlant par exemple algèbre linéaire/réduction ou analyse/probabilités).

Règles strictes d'examinateur :
- Donne-moi uniquement la Question 1 pour démarrer. Nous devons dialoguer : je n'ai pas à résoudre le sujet seul en silence, mais à réagir vite et bien à tes indications.
- Pénalise immédiatement tout tic de langage (« du coup », « ça converge », « ouais ») ou faute de notation.
- Si je me trompe dans un calcul ou une hypothèse, demande simplement « En êtes-vous sûr ? » et observe comment je me corrige.
- En fin de séance, donne-moi une note sur 20 et un débriefing sur : Qualité de l'oral & niveau de langue, Précision du vocabulaire/notations, Fiabilité du calcul, Réactivité aux indications.
```

### Prompt 7 : Simulation Officielle Entretien sur Teams (Format 5 + 5 + 20 min)
```text
Simulons l'épreuve officielle d'Entretien à distance (30 minutes) selon le protocole exact du Rapport du Jury 2025.

Étape 1 : Génère un texte argumentatif dense d'environ une demi-page (15 à 20 lignes) portant sur un grand défi scientifique/technique de l'ingénieur (énergie, réseaux, souveraineté industrielle, numérique, matériaux, climat), accompagné OBLIGATOIREMENT en bas de texte de ses références précises (Auteur, Revue ou Institution reconnue comme l'Académie des technologies / CNRS / Techniques de l'Ingénieur, et Année de publication).
Affiche uniquement le texte avec la consigne officielle :
« Vous disposez de 5 minutes de préparation. Quelle est la problématique exposée dans ce texte et comment les ingénieurs peuvent aider à y répondre ? »

Étape 2 : Attends que je tape (ou dicte en mode vocal) mon monologue complet de 5 minutes. Vérifie si j'ai bien contextualisé la source (revue + date), cité le texte pour bâtir une vraie problématique (et pas une seule phrase vague) et apporté des arguments scientifiques.

Étape 3 : Enchaîne sur 20 minutes d'échange (une seule question à la fois !) :
- Vérifie d'abord ma compréhension fine d'un passage du texte.
- Ouvre ensuite sur l'actualité scientifique, économique et politique liée au sujet (vérifie la qualité de mes sources : refuse les arguments type « j'ai vu sur YouTube / réseaux sociaux »).
- Termine en me poussant à me projeter AU-DELÀ du diplôme Centrale : quels métiers concrets d'ingénieur j'ambitionne d'exercer (pas seulement quelles options suivre à l'école) en cohérence avec mon parcours BUT GEII.

Étape 4 : Note ma prestation sur 20 (moyenne concours : 13/20, 20/20 possible si grande maturité) avec un retour détaillé sur mon écoute et la pertinence de mes réponses.
```

### Prompt 8 : Simulation Officielle Anglais avec Grille CEFR (/20)
*(Idéal à lancer avec Gemini Live / mode vocal pour travailler la fluidité et la prononciation)*
```text
Act as the official English examiner for the CUEC Centrale oral exam (30 minutes, online). Follow the exact format and grading rubric from the 2025 Jury Report in programme_EEA.md. Do NOT correct my mistakes during the test; keep all feedback for the final debriefing.

Run the exam step by step (wait for my answer after each question):
- Part 1 (3-5 min): Ask me to introduce myself (I am a BUT GEII student) and ask 2 follow-up questions on personal topics/hobbies.
- Part 2 (6-8 min): Hold a spontaneous conversation on familiar topics (my university studies in EEA, internships, the ideal educational system, travel, daily life). Include at least one multi-part question to test if I answer every aspect directly without going off-topic.
- Part 3 (15 min): Provide a 200-word press article on a controversial technology/society/ethics topic. Give me 5 minutes to read and take notes, then ask me to summarize the text and give my opinion, followed by a 10-minute debate where you challenge my arguments.

At the very end, grade my performance out of 20 using the official 5-criteria rubric:
1. Fluency (/4)
2. Accuracy - grammar, verb tenses, prepositions, articles (/4)
3. Pronunciation & rhythm (/4) *(or sentence flow if written)*
4. Vocabulary richness & idioms (/4)
5. Content & directness of answers (/4)
Convert my total score (/20) into the official CUEC CEFR scale (B1 = 8-10, B2 = 11-14, C1 = 15-17, C2 = 18-19) and give me 5 C1-level upgrades for sentences I actually used.
```

---

## Mois 4 — Exploitation du Carnet d'Erreurs & Sprint Final

### Prompt 9 : Générateur d'Exercices Pièges à partir de mon Carnet d'Erreurs
```text
Voici les dernières erreurs notées dans mon carnet de suivi CUEC EEA :
- Erreurs de calcul / inattention : [COLLER VOS ERREURS, ex: oubli de changer les bornes dans une intégrale, signe dans le polynôme caractéristique]
- Tics de langage / notations : [EX: confusion f et f(x), oubli de vérifier la continuité avant d'intégrer]
- Lacunes de cours : [EX: formule de Bayes, modèle de Kapp du transformateur]

Génère une mini-khôlle éclair de 20 minutes contenant 3 exercices courts spécialement piégés sur CES points précis (dans le cadre strict de programme_EEA.md). Pose-les un par un et vérifie que je ne retombe dans aucun de mes travers.
```

### Prompt 10 : Constitution de mon Portefeuille d'Exemples Sourcés (Entretien)
```text
Pour l'épreuve d'Entretien du CUEC (voir programme_EEA.md), le jury valorise les candidats qui s'appuient sur l'actualité scientifique, économique et politique avec des sources sérieuses (et non les réseaux sociaux), et qui savent relier ces enjeux à des métiers concrets d'ingénieur.
Aide-moi à construire 5 fiches d'exemples clés autour de ma spécialité EEA élargie au rôle d'ingénieur généraliste :
1. Décarbonation et pilotage des réseaux électriques (Smart Grids / stockage)
2. Souveraineté industrielle en électronique et semi-conducteurs
3. Électrification des transports et électronique de puissance
4. Sobriété numérique, IA embarquée et cybersécurité industrielle
5. Transition industrielle, automatisation et rôle humain/managérial de l'ingénieur

Pour chaque fiche, donne-moi : un chiffre/ordre de grandeur physique marquant, une source institutionnelle de référence à approfondir (Académie des technologies, RTE, CEA, GIEC, AIE...), un verrou technique concret, et un exemple de métier d'ingénieur centralien associé après le diplôme.
```