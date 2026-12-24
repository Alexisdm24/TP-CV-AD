# TP-CV-AD – CV web d'Alexis Dominguez

CV en ligne statique (HTML / CSS / JS), réalisé dans le cadre du BTS SIO,
d'après le sujet [fabrice1618/cv_html_statique](https://github.com/fabrice1618/cv_html_statique).

- **Dépôt GitHub** : https://github.com/alexisdm24/TP-CV-AD
- **Site en ligne (GitHub Pages)** : https://alexisdm24.github.io/TP-CV-AD/

## Concept

Style des **Dragon Quest classiques** (épisodes I à V et remakes 2D-HD),
hommage non officiel (© Square Enix). Tout est dessiné en code, sans fichier
du jeu (ni sprite, ni logo, ni musique). Le Bogue est **très inspiré** de la
mascotte de la série ; les autres monstres sont des créations.

- **Écran de combat** vu à la première personne : un décor en pixel art
  (ciel en bandes tramées, montagnes enneigées, château royal, prairie et
  chemin de terre) et le **Bogue** (clin d'œil aux bugs informatiques), un
  slime bleu translucide à la pointe recourbée, avec de grands yeux ronds et
  un large sourire, dessiné pixel par pixel et animé sur 2 images (il
  s'écrase légèrement, comme quand il sautille).
  Tout est dessiné en JavaScript sur un `<canvas>` en basse résolution
  (256 × 144), agrandi sans lissage (`image-rendering: pixelated`).
- **Bandeau d'accueil** : nom, poste et trois boutons (Lire mon CV, Imprimer /
  PDF, Voir mon GitHub), pour accéder au CV sans jouer.
- **Mode classique** (bouton en haut à droite) : version sobre, fond clair,
  sans jeu ni animations, CV affiché directement. Choix mémorisé dans le
  navigateur.
- **Fenêtre d'état** sur la scène : NIV, PV, PM et EXP.
- **Menu de commandes** : CV complet, Présentation, Expériences, Projets,
  Formations, Compétences, Langues, Loisirs, Combattre, Journal. Curseur ▶ qui
  clignote, navigation à la souris ou au clavier (flèches + Entrée).
  Chaque commande ouvre la section dans une fenêtre Dragon Quest : fond noir
  uni, bordure blanche épaisse, coins arrondis, texte blanc en police à chasse fixe, ▼
  clignotant.
- **Fenêtre de message** : le texte s'affiche lettre par lettre (un clic
  affiche tout d'un coup). Les lecteurs d'écran reçoivent le texte complet.
- **Combat bonus** : « Combattre » ouvre une fenêtre **Sorts**, avec des sorts
  originaux au thème informatique et leur coût en PM :
  - *Attaque* (gratuit) ;
  - *Ping* (2 PM) : un éclair en pixels frappe le Bogue ;
  - *Pare-feu* (4 PM) : un mur de flammes s'élève ;
  - *Redémarrage* (6 PM) : l'écran flashe en blanc ;
  - *Pause café* (gratuit) : rend 10 PV et 6 PM.

  **Barres de vie** : le monstre affiche son nom, une barre et ses PV restants
  (ex. « Bogue 16/24 ») ; la barre d'Alexis est sous ses statistiques
  (« PV 39/42 »). Elles passent du vert au jaune (sous 50 %) puis au rouge
  (sous 25 %). Chaque monstre riposte à chaque tour. Coups critiques avec tremblement
  d'écran, passage de niveau tous les 10 points d'expérience (PV et PM
  restaurés). Navigation au clavier (flèches, Entrée, Échap pour revenir).
- **Bestiaire** : après chaque victoire, le monstre suivant apparaît, de plus
  en plus coriace (puis on recommence au début). Tous sont dessinés
  pixel par pixel et animés sur 2 images, sur le thème des menaces
  informatiques :

  | Monstre | PV | EXP | Animation |
  |---|---|---|---|
  | Le Bogue (slime bleu) | 24 | 2 | s'écrase en sautillant |
  | La Chauve-Spam | 28 | 3 | bat des ailes |
  | Le Fantôme 404 | 30 | 4 | flotte, traîne ondulée |
  | Le Ver du Réseau | 34 | 5 | ondule |
  | Le Golem Serveur | 44 | 8 | voyants qui clignotent, bras qui bougent |
- **Journal d'aventure** (commande « Journal », facultatif) : sauvegarde de la
  partie du mini-jeu (niveau, PV, PM, EXP, monstre en cours) pour ceux qui le
  veulent. Sauvegarder, Charger, Effacer le journal, et une option
  « Sauvegarde auto » qui enregistre après chaque tour et reprend la partie à
  la visite suivante. Les données restent **uniquement dans le navigateur du
  visiteur** (`localStorage`) : rien n'est envoyé sur Internet et aucune
  donnée personnelle n'est enregistrée. Une sauvegarde abîmée ou modifiée à
  la main est ignorée ; si le stockage est bloqué (navigation privée), le jeu
  fonctionne normalement sans sauvegarde.
- **Options** : boutons « Son » et « Animations » dans la fenêtre d'état.
- **Son rétro** facultatif (désactivé par défaut) : « bip » du texte, bruit
  d'impact et petite fanfare de victoire, générés avec la Web Audio API.
- Sans JavaScript, le CV complet reste affiché et les commandes deviennent
  des liens vers chaque section.
- **Impression** (« Imprimer / PDF » dans le bandeau, « Imprimer le CV » dans le CV complet, ou Ctrl+P) : une feuille de style
  dédiée produit un **CV standard sur une page A4**, sans le style Dragon
  Quest : police classique, noir sur blanc, en-tête avec nom, poste visé et
  contact, puis deux colonnes (expériences et projets à gauche ; formations,
  compétences, langues et centres d'intérêt à droite). Trois **QR codes**,
  visibles seulement sur papier, mènent au CV en ligne et aux deux projets.

## Arborescence

```
.
├─ index.html      structure et contenu du CV (HTML sémantique)
├─ css/style.css   mise en page mobile-first + feuille d'impression
├─ js/app.js       pixel art, menu, messages, combat, son (facultatif, chargé avec defer)
├─ img/            QR codes SVG de la version imprimée (moins de 2 Ko chacun)
├─ cv.md           contenu source rédigé en Markdown
└─ .gitignore      fichiers locaux exclus du dépôt
```

## Choix techniques

- **HTML sémantique** : un seul `<h1>`, un `<h2>` par section, un `<h3>` par
  expérience, projet ou formation. Balises `header`, `nav`, `main`, `section`,
  `article`, `footer`.
- **Confidentialité** : aucun téléphone, adresse ou e-mail. Seul contact :
  le lien GitHub.
- **Accessibilité** : lien d'évitement, focus visibles, navigation au clavier
  (Tab, flèches, Entrée, Échap), texte ≥ 16 px, contraste blanc sur noir.
  Un bouton **« Animations : oui / non »** permet d'arrêter le clignotement et
  les animations (WCAG 2.2.2) ; elles sont aussi coupées si le système demande
  de réduire les animations. Les messages animés sont lus en entier par les
  lecteurs d'écran.
- **Sans JavaScript** : le CV complet s'affiche, les commandes deviennent des
  liens vers chaque section, et la scène (dessinée en JS) est masquée.
- **Performance** : aucune bibliothèque, aucune police web (polices système à
  chasse fixe : Consolas, Lucida Console, Courier New), aucune image bitmap,
  aucune requête vers un site externe, script chargé avec `defer`.
- **Cache** : les liens vers `css/style.css` et `js/app.js` portent un numéro
  de version (`?v=…`), à augmenter à chaque modification pour que les
  navigateurs ne gardent pas l'ancienne version.

## Auto-évaluation

### Résultats des outils

- **W3C (validator.w3.org)** : V1 publiée → **1 erreur** (ligne 11 : l'icône
  d'onglet en `data:` contenait des espaces non encodés). Corrigée (espaces
  encodés en `%20`). Un avertissement
  (`aria-hidden` inutile sur un élément `hidden`) corrigé ensuite. Version
  finale (25/11/2026) : **0 erreur, 0 avertissement**. Nouveau test impossible
  le 24/12/2026 : validateur mis hors ligne par le W3C après un incident de
  sécurité. Depuis le dernier test, seuls des textes et un numéro de version
  ont changé dans `index.html`, aucune balise.
- **Structure des titres (Outiref)** : 1 seul `<h1>` (le nom), puis 7 `<h2>`
  (une par section) et des `<h3>` pour chaque expérience, projet et formation, sans
  saut de niveau. Vérifié automatiquement : aucun identifiant en double,
  aucune référence ARIA cassée.
- **Outiref (25/11/2026)** : structure Hn validée (1 `<h1>`, 7 `<h2>`, 7
  `<h3>`). Titre : **3 puis 5 étoiles sur 5** après allongement (66 caractères,
  11 mots). Meta description : 3 étoiles (108 caractères), allongée ensuite à
  228 caractères (conseil : 200 à 300). Nouveau test le 24/12/2026 : **bonne
  taille** (228 caractères, 35 mots).
- **PageSpeed (bureau)** : premier test le 23/11/2026, Performance **100** ·
  Accessibilité **98** · Bonnes pratiques **100** · SEO **100**. Après
  correction du repère principal (25/11/2026) : **100 / 100 / 100 / 100**.
- **PageSpeed (mobile, 25/11/2026)** : Performance **99** · Accessibilité
  **100** · Bonnes pratiques **100** · SEO **100** (FCP 0,8 s · LCP 0,8 s ·
  TBT 0 ms · CLS 0 · Speed Index 3,6 s).
- **PageSpeed, version finale (24/12/2026)** : **100 / 100 / 100 / 100** sur
  mobile et sur ordinateur.
- **Vérifications complémentaires** (outils de développement du navigateur) :
  aucun texte sous 16 px, aucun contraste insuffisant, aucune zone cliquable
  sous 24 px, aucun défilement horizontal à 320, 375, 480, 600, 760, 900 et
  1024 px, aucune erreur dans la console, impression sur **une page A4**.

### Analyse et corrections

| Problème constaté | Cause | Correction |
|---|---|---|
| PageSpeed : « pas de repère principal » | le `<main>` (CV complet) était masqué tant qu'on ne l'ouvrait pas | un seul `<main>` toujours visible, qui englobe l'écran de jeu et le CV |
| Erreur W3C sur l'icône d'onglet | espaces non encodés dans l'URL `data:` | espaces encodés en `%20` |
| CSS dans `index.html` | regroupement initial dans un seul fichier | CSS déplacé dans `css/style.css`, conforme à l'arborescence |
| Police web (Google Fonts) | police pixel pour l'ambiance du jeu | remplacée par des polices système (conseil du sujet) |
| Menu qui débordait sur petits écrans | police à chasse fixe plus large | une colonne sur téléphone, deux colonnes à partir de 480 px |
| Animations sans moyen de les arrêter | curseur et monstres animés en continu | bouton « Animations : oui / non » (WCAG 2.2.2) |
| Scène vide sans JavaScript | décor dessiné uniquement en JS | scène masquée quand le JS est absent |
| Ancien script gardé en cache après publication | cache du navigateur (GitHub Pages) | numéro de version dans les liens CSS et JS |
| Fichiers inutiles dans le dépôt | `gitkeep` parasite, configuration locale | supprimés, `.gitignore` ajouté |

### Améliorations entre la V1 et la version finale

- Suppression du téléphone, de l'adresse et de l'e-mail : seul contact, le
  lien GitHub.
- Contenu du CV écrit directement dans le HTML (et non généré en JavaScript),
  pour le référencement et l'affichage sans JavaScript.
- Toutes les tailles de texte passées à 16 px minimum ; `<title>` ajusté à
  66 caractères et 11 mots (conseil Outiref : 10 à 12 mots) ; `aria-labelledby` qui pointait vers un id absent
  remplacé par un `aria-label`.
- Plusieurs thèmes essayés (paradis, version « réaliste » en filtres SVG,
  Dragon Quest IX), puis refonte finale dans le style des **Dragon Quest
  classiques** : écran de combat en pixel art, fenêtres noires à bordure
  blanche, menu de commandes au clavier, messages lettre par lettre, combat
  bonus avec sorts et bestiaire de 5 monstres.
- Feuille de style d'impression : CV standard sur une page A4, avec QR codes.
- Contenu plus concret : compétences classées par thème, section Projets,
  trois postes regroupés en une seule progression, BTS en cours ajouté.
- Bandeau d'accueil et mode classique, focus clavier plus visible, réglage
  système « moins d'animations » toujours prioritaire.
- Mise en conformité finale avec les consignes (voir le tableau ci-dessus).
