Ce que le site sait faire de plus, dans l'ordre inverse des dates. Le mode
d'emploi au quotidien (où changer quel contenu) est dans [CLAUDE.md](https://github.com/laguildedessonges/guilde-des-songes/blob/main/CLAUDE.md),
à la racine du dépôt.

---

## Septembre 2026

### Une recherche dans tout le site — 17 septembre

**Une loupe dans la barre, à côté des réseaux.** Au clic, elle s'étire vers la
gauche en champ de saisie et les résultats tombent juste dessous : une partie de
l'agenda, un numéro de la gazette, un partenaire, une affiche, un passage de la
lettre des fondateur·ices. Chaque résultat annonce d'où il vient, ce qu'il est,
et montre l'extrait qui l'a fait ressortir.

La recherche se fait **entièrement dans le navigateur** : le site est statique,
il n'y a pas de serveur à interroger. L'index est construit à la publication à
partir de ce que le site sait déjà — pages et sections de l'accueil, numéros,
lettre, affiches, partenaires, ressources — et les parties de l'agenda s'y
ajoutent à l'ouverture, puisqu'elles viennent de la feuille et changent sans
reconstruction.

La comparaison ignore accents, casse et ponctuation : « heresia » trouve
« Heresia », « one shot » trouve « One-Shot ». Tous les mots demandés doivent se
trouver quelque part, et le titre pèse plus lourd que le corps du texte.

Le champ **s'arrête avant le dernier lien du menu** et s'étend vers la droite
jusqu'au bord de la colonne, par-dessus les pastilles voisines : ouvert, c'est
lui qu'on regarde, mais « Ressources » reste lisible. Au téléphone, où le menu
est replié dans le burger, il reprend simplement sa place sous la loupe.

> **Pour ajouter une page à la recherche** : ajouter sa ligne dans `PAGES`, en
> haut de `src/data/recherche.js`. Le reste — gazette, affiches, partenaires,
> ressources — s'y retrouve tout seul, puisque ces listes sont déjà celles qui
> alimentent le site.

### L'affiche des débuts sans coordonnées personnelles — 17 septembre

**L'affiche de 1995 ne porte plus les coordonnées de ses fondateurs.** Elle est
reprise du document d'origine — nette et en couleur, là où la version mise en
ligne d'abord était délavée — et son bloc de contact de droite a été retiré :
deux numéros de téléphone personnels et une adresse courriel, en clair sur une
image téléchargeable. Les prénoms qui les annonçaient sont partis avec eux,
n'ayant plus rien à annoncer.

Le fond étant uni, la zone est **effacée** plutôt que floutée : il ne reste rien
à deviner en agrandissant. Le bloc de gauche, lui, est intact — l'association,
sa rue, sa commune.

> **Règle pour les affiches à venir** : ce qui identifie une personne (numéro,
> courriel privé) ne monte pas en ligne. Les coordonnées de l'association, si.

### Les marges suivent la taille de l'écran — 17 septembre

**Le contenu occupe la même part de la fenêtre partout** : 87 % de la largeur,
soit exactement ce qu'il occupait déjà au téléphone. La colonne était jusque-là
plafonnée à une largeur fixe ; la marge n'absorbait donc pas l'agrandissement de
l'écran, elle le subissait — 24 px de chaque côté au téléphone, 381 px à
1920 px, d'où de vastes bandes vides sur les moniteurs larges.

Mesuré à 375, 1280, 1920 et 2560 px : 86 à 87 % d'occupation, des marges de 24,
82, 124 et 165 px — proportionnelles, donc — et aucun débordement.

Une colonne de texte reste sur **une seule colonne**, quelle que soit la place :
sur un petit écran, deux colonnes se lisent mal ; sur un grand, le site n'a pas
de texte assez long pour les remplir.

### Le site se présente aux moteurs de recherche — 17 septembre

**Le titre affiché par les moteurs** devient « La Guilde des Songes :
Association de jeu de rôle à Dijon », et la **description** reprend mot pour mot
la phrase d'accueil du site — c'est elle qui doit décider quelqu'un à cliquer,
plutôt qu'une énumération de mots-clés.

S'y ajoutent les **balises de partage** (titre, description, image, adresse)
pour les réseaux et les messageries, et une **adresse canonique**, sans quoi un
moteur peut tenir www, la racine et une URL suivie de paramètres pour autant de
pages distinctes.

Enfin un **plan du site**, écrit à la publication : une application à routeur
n'offre aucun lien à suivre depuis un fichier statique, un moteur ne peut donc
pas deviner `/agenda` ou `/notre-histoire`. Les numéros de la gazette y entrent
d'eux-mêmes, puisque déposer un fichier suffit à les publier ; le `robots.txt`
l'annonce.

> **À faire une fois, côté Google** : déclarer le site dans la Search Console et
> y soumettre `https://laguildedessonges.net/sitemap.xml`. Sans cela, le plan
> existe mais personne ne vient le lire.

### L'histoire de la Guilde, et les affiches des conventions — 17 septembre

**La Guilde raconte son histoire.** Depuis la section « Qui sommes-nous » de
l'accueil, un bouton ouvre *Une lettre des fondateurs de la Guilde* : trente ans
de parties, de déménagements et de conventions, de la première assemblée dans un
parc de Saint-Apollinaire jusqu'aux soirées One Shot d'aujourd'hui.

La lettre a sa propre page plutôt que de se déplier sur l'accueil : près de deux
mille mots y auraient repoussé tout le reste hors de vue. Elle se lit comme un
numéro de la gazette — lien de retour, titre, puis le texte sur toute la largeur
de la colonne.

**Les affiches des conventions y sont rassemblées**, derrière un second bouton,
dans l'ordre chronologique : l'affiche des débuts à Saint-Apollinaire, puis les
Conv'en Songes de 2014, 2018 et 2020 — cette dernière n'ayant jamais eu lieu.
Chacune se télécharge d'un clic.

> **Pour en ajouter une** : déposer l'image dans `src/documents/conventions/` et
> ajouter sa ligne dans `src/data/conventions.js` (titre et légende). Les cartes
> se mettent d'elles-mêmes au même format.

Le texte de la lettre a été relu au passage — accords, accents, ponctuation — et
passé à l'écriture inclusive employée sur le reste du site.

### Les soirées mensuelles retrouvent leur bouton Discord — 16 septembre

**Le bouton « S'inscrire sur le Discord » manquait aux soirées mensuelles**,
alors que la feuille portait bien le lien de l'événement — c'est lui qui fait
remonter les intéressés. Il y avait deux obstacles l'un derrière l'autre.

Le premier tenait au script de la feuille : il **effaçait ce lien** avant de
l'envoyer au site, et pour les soirées mensuelles seulement. La règle datait du
temps où le formulaire était leur unique guichet ; depuis, le site en propose
deux. Le lien est maintenant transmis comme celui des autres lignes.

Le second tenait au déploiement. Le symptôme le désignait, avec le recul : tous
les liens des événements arrivaient, aucun des neuf soirées mensuelles — or
seule l'ancienne version du script traitait ces deux onglets différemment.

> **Bon à savoir, et c'est ce qui nous a coûté le plus de temps** : enregistrer
> le script ne suffit pas. L'adresse que le site interroge sert une **version
> figée** ; tant qu'on ne publie pas une nouvelle version, le site continue de
> recevoir l'ancien code, quoi qu'on modifie. Dans l'éditeur :
> *Déployer → Gérer les déploiements →* crayon → *Version : « Nouvelle version »*.

La soirée du 10 octobre affiche donc désormais **« 9 intéressé·es sur Discord »**,
son bouton d'inscription vers l'événement, et le formulaire juste en dessous
pour qui n'est pas encore sur le serveur.

### Lecture au téléphone et alignements — 16 septembre

**Les textes restent justifiés au téléphone**, dans les témoignages comme dans la
gazette : ils repassaient au fer à gauche sur petit écran, ce qui rompait avec le
reste du site.

**La zone d'inscription d'une partie est alignée sur un seul axe** — le décompte
des personnes annoncées, le bouton Discord, la phrase qui présente le second
guichet et le formulaire. Auparavant le décompte restait à gauche pendant que le
formulaire s'en allait vers le centre, et le formulaire s'étirait sur toute la
largeur du cadre dans les fenêtres ouvertes depuis la gazette.

**Dans la gazette**, la soirée d'octobre porte son lien d'inscription Discord
directement dans le texte, et tout renvoi hors du site s'ouvre à côté : suivi
dans le même onglet, il faisait perdre au lecteur le numéro qu'il lisait.

### Le QR code du flyer revient au Linktree — 16 septembre

L'affiche promet « notre site internet **et nos réseaux sociaux** » : le Linktree
tient cette promesse, l'adresse du site seule ne la tenait qu'à moitié. Il reste
en outre re-pointable, là où un QR figé sur une adresse ne l'est plus une fois
les flyers imprimés. Le contenu de l'affiche est inchangé — mêmes dates, même
permanence, même mise en page.

### Les dates du numéro prennent la forme de mini calendriers — 16 septembre

**Une seule forme pour toutes les dates.** Elles se présentaient de trois façons
dans le numéro — un gras dans le texte pour le programme, un lien pour la soirée
d'octobre, une liste à puces pour la saison. Elles sont désormais des **mini
cartes de calendrier** : le jour en grand, le mois et l'année dessous.

Chaque entrée du programme pose sa carte à gauche, le texte se lisant à côté et
centré en face d'elle ; la carte mène au jour correspondant de l'agenda, et la
soirée s'ouvre dans une fenêtre sans quitter le numéro. La série des prochaines
soirées One Shot, elle, se range en une ligne centrée de ces mêmes cartes.

Deux jours d'affilée tiennent sur une carte — le festival *Ludimania* des 5 et 6
septembre affiche « 5–6 » —, et une date qui ne figure pas dans l'agenda reste un
simple repère, sans renvoi trompeur.

**Le formulaire d'inscription a retrouvé sa taille.** Dans les fenêtres ouvertes
depuis la gazette, il s'étirait sur toute la largeur du cadre : le champ
devenait démesuré et le bouton partait loin de lui. Il garde maintenant la même
largeur partout, son message de confirmation aussi, et une partie seule dans une
fenêtre s'y centre au lieu de laisser un grand vide sous elle.

Au passage, la première session de la campagne *Knight* de Julian rejoint
l'entrée du 19 septembre.

> **Pour les prochains numéros** : une entrée datée s'écrit
> `:::date 2026-09-11`, la carte se plaçant toute seule ; une série de dates
> s'écrit `:::soirees` avec une date par ligne. Le détail est dans le
> [CLAUDE.md](https://github.com/laguildedessonges/guilde-des-songes/blob/main/CLAUDE.md)
> du dépôt.

### Le numéro 1 s'étoffe : résumé de session repliable et saison des One Shot — 16 septembre

**La Gazette a grandi.** Le numéro s'enrichit de la campagne de Marcus, *Les Six
Anneaux du Dragon*, avec son cadre de jeu, le monde de Yūgen et le résumé de sa
dernière session — le chapitre 11, « La Passerelle ».

**Un résumé de session est long.** Celui-ci fait près de cinquante paragraphes :
affiché d'un bloc, il écraserait tout le reste du numéro. Il arrive donc
**replié** : on lit son titre et son premier paragraphe, et le reste s'ouvre d'un
clic, sans quitter la page ni rien recharger. C'est la mise en page adoptée
partout où un numéro annonce « Un résumé de la dernière session est disponible ! ».

**La saison des soirées One Shot est annoncée.** Une nouvelle section, entre le
programme du mois et le récapitulatif, donne les **neuf dates** de la saison — du
10 octobre 2026 au 19 juin 2027, tous des samedis de 18h30 à 23h45 à l'Espace
Baudelaire. Chaque date **ouvre la soirée dans une fenêtre, sans quitter le
numéro**, formulaire d'inscription compris. Les jeux et les MJ du 10 octobre sont
déjà connus ; pour les suivants, ils seront annoncés d'ici là.

Le récapitulatif des activités est désormais découpé par MJ, chaque sous-partie
titrée par les jeux dont il est question : *DD5* et *TLOU* par Thierry, *Les Six
Anneaux du Dragon* par Marcus.

> **Pour les prochains numéros** : le résumé de session s'écrit dans un bloc
> `:::resume Titre … :::` — le premier paragraphe sert d'aperçu, le reste se
> déplie. Le détail des conventions (gras des lieux, italique des jeux, dates
> cliquables) est dans le
> [CLAUDE.md](https://github.com/laguildedessonges/guilde-des-songes/blob/main/CLAUDE.md)
> du dépôt.

### La Gazette paraît, et ses dates ouvrent les parties — 16 septembre

**Le premier numéro est en ligne.** *La Guilde se présente* rassemble une
présentation du projet, les informations générales sur l'association, le
programme détaillé de septembre et le récapitulatif de l'été rôlistique.

Le numéro se lit **en ligne, et seulement en ligne** : il n'y a rien à
télécharger. Le bouton **Partager le numéro** passe par le partage du téléphone
quand il existe, et copie le lien sinon — c'est ce lien que l'on fait circuler.

**Chaque date du programme est cliquable**, et ouvre la ou les parties de ce
jour-là dans une fenêtre, **sans quitter le numéro** : inutile d'aller à
l'agenda puis de revenir pour la date suivante. L'inscription s'y fait comme sur
l'agenda. Le lien mène tout de même à l'agenda si on l'ouvre dans un autre
onglet, ou si on le copie pour l'envoyer à quelqu'un.

La mise en forme suit le document d'origine : le **gras** des lieux et
l'*italique* des titres de jeux sont conservés. Le programme porte son
avertissement — il n'est pas exhaustif, il peut changer, et c'est le Discord ou
l'agenda qui font foi.

> **Pour les prochains numéros** : déposer un fichier Markdown dans
> `src/gazette/`, avec son titre, son numéro, sa date et une phrase de résumé.
> Il est listé et publié tout seul. Les consignes de mise en forme sont dans le
> [CLAUDE.md](https://github.com/laguildedessonges/guilde-des-songes/blob/main/CLAUDE.md)
> du dépôt.

### Le compteur de places annonce le total — 16 septembre

Le compteur affiche maintenant **« 2/4 places restantes »** plutôt que
« 2 places restantes » : le nombre annoncé par le MJ reste sous les yeux, et
l'écart entre les deux chiffres montre ce que les intéressés relevés sur Discord
ont déjà pris. Une table déclarée pleine affiche toujours « Complet ».

Le **décompte des personnes annoncées** (« 9 inscrit·es ») ne se montre plus que
sur les **soirées mensuelles**. Ailleurs, une table parle par son compteur de
places, et seulement si le MJ en a annoncé un : un nombre d'inscrits sans total
en regard ne renseignait sur rien.

Les **soirées mensuelles accueillent par les deux guichets** : le bouton Discord
quand la ligne de la feuille donne un lien, et le formulaire du site juste en
dessous, pour qui n'a pas de compte Discord ou n'a pas encore rejoint le serveur.
Tant que la colonne « Lien Discord » d'une soirée est vide, seul le formulaire
s'affiche.

> **À faire dans la feuille** : écrire un nombre dans la colonne **« Places »**
> d'une ligne pour allumer son compteur — sans nombre, pas de compteur. Et
> coller le lien de l'événement Discord dans **« Lien Discord »** pour que la
> soirée propose aussi l'inscription par le serveur.

### Les intéressés Discord se voient sur l'agenda — 16 septembre

Le relevé remontait bien les intéressés de chaque événement Discord, mais un
visiteur n'en voyait rien : le compteur du site ne dépend que de la colonne
« Places », et aucune ligne n'en déclare de nombre. La mécanique tournait donc
pour elle-même.

Le décompte s'affiche maintenant à défaut de places annoncées, dans la même
pastille en creux que le compteur mais en teinte plus douce — c'est une
information, pas une jauge. Le libellé suit l'origine du décompte :

- **« 15 intéressé·es sur Discord »** sur une ligne reliée à un événement du
  serveur ;
- **« 9 inscrit·es »** là où c'est le formulaire du site qui accueille, sans
  mention de Discord puisqu'il n'y est pour rien ;
- rien du tout quand personne ne s'est encore annoncé.

> **Revu le 16 septembre au soir** : ce décompte ne s'affiche désormais que sur
> les **soirées mensuelles**, et le compteur de places montre le total (voir
> l'entrée ci-dessus).

### La brume n'a plus sa couture — 16 septembre

Une arête bien droite traversait lentement l'écran, comme un rectangle posé
sur le fond, visible sur toutes les pages : la brume du site.

Le bruit qui dessine cette brume est tiré case par case sur un quadrillage, et
les cases sont repliées tous les 289 pas pour garder des nombres petits — sans
quoi la brume finirait par se déformer à mesure qu'elle dérive. Le repli
portait sur la case et non sur ses coins : la case 288 se retrouvait bordée par
la valeur de la case 289 au lieu de celle de la case 0, et la brume sautait
d'un coup au lieu de se dégrader. Comme les cinq niveaux de détail franchissent
ce repli au même endroit, leurs sauts s'additionnaient en une seule arête
franche, qui dérivait avec la brume — d'où l'impression d'un carré flottant,
apparu quelques secondes après l'ouverture de la page.

Le repli porte désormais sur les coins du quadrillage : deux cases voisines
lisent forcément la même valeur là où elles se touchent. Mesuré sur 163
instants jusqu'à dix minutes d'animation et sur trois formats d'écran, l'écart
maximum entre deux pixels voisins tombe de 121/255 à 2/255 — la valeur du
dégradé normal, autrement dit plus aucune arête. La brume garde exactement la
même densité et le même aspect.

### Le dépôt a déménagé chez le compte de la guilde — 16 septembre

Le dépôt du site est passé du compte personnel au compte `laguildedessonges`.
L'adresse du site publié ne change pas, et la publication automatique à chaque
modification continue comme avant.

Une seule chose devait suivre pour de bon : l'URL du relevé Discord que lit la
feuille. Le transfert d'un dépôt fait suivre les adresses de pages, mais pas
celles des fichiers bruts — la feuille aurait fini par ne plus trouver
`interesses.json`, et les intéressés Discord auraient cessé de remonter dans le
décompte des places.

> **À faire dans le classeur** : recopier la version de
> [`docs/agenda-google-sheet.gs`](https://github.com/laguildedessonges/guilde-des-songes/blob/main/docs/agenda-google-sheet.gs)
> dans l'éditeur Apps Script, pour que la feuille lise le relevé à sa nouvelle
> adresse.

### Les intéressés Discord passent par GitHub — 13 septembre

La relève des « Intéressé·e » sur les événements Discord ne marchait pas, et ne
pouvait pas marcher : Discord bloque à l'entrée (code 40333) tout appel de bot
venu des serveurs de Google, d'où s'exécute le script de la feuille. Seule la
vérification du jeton passait, d'où un diagnostic trompeur.

**Comment ça marche maintenant**

- **Chez GitHub**, la tâche « Relever les intéressés Discord »
  ([`.github/workflows/releve-discord.yml`](https://github.com/laguildedessonges/guilde-des-songes/blob/main/.github/workflows/releve-discord.yml))
  interroge Discord toutes les quinze minutes et publie la liste des
  intéressés de chaque événement à venir dans `interesses.json`, sur la
  branche [`donnees`](https://github.com/laguildedessonges/guilde-des-songes/tree/donnees)
  — une branche à part, réécrite à chaque passage, qui ne déclenche aucun
  déploiement du site.
- **La feuille** ne parle plus à Discord : elle lit ce fichier et reporte les
  intéressés dans le registre d'inscriptions, comme avant. Le jeton du bot a
  quitté Apps Script pour le secret `DISCORD_TOKEN` du dépôt.
- **Le décompte des places** en découle : dès qu'un nombre est écrit dans la
  colonne « Places » d'une ligne reliée à un événement Discord, le site
  affiche les places restantes et « Complet » au bout, intéressés Discord et
  inscriptions à la main confondus.

**Dans le menu « Guilde »**

- *Relever les inscrits Discord* rend compte ligne par ligne : intéressés
  trouvés, ajoutés, retirés, ou la raison pour laquelle la ligne est passée
  (pas de lien, lien de salon plutôt que d'événement, événement disparu).
- *Vérifier le lien avec Discord* contrôle que le relevé est là et frais,
  programme la relève automatique si elle manque, et liste les événements
  Discord qu'aucune ligne ne relie encore, avec le lien tout prêt à coller
  dans la colonne « Lien Discord ».

La relève tient désormais en quelques secondes : le registre est lu une fois
et écrit une fois, au lieu d'un appel à Google par intéressé.

> **À faire dans le classeur** : recopier la version de
> [`docs/agenda-google-sheet.gs`](https://github.com/laguildedessonges/guilde-des-songes/blob/main/docs/agenda-google-sheet.gs)
> dans l'éditeur Apps Script. La propriété `DISCORD_TOKEN` des Paramètres du
> projet ne sert plus et peut être supprimée.

### Grands écrans, et brume sans quadrillage sous Windows — 13 septembre

Deux retours d'affichage depuis un grand moniteur sous Chrome pour Windows.

- **Le site grandit avec l'écran.** La colonne de contenu était plafonnée à
  1060 px : sur un écran de 2560 px, elle n'occupait que 41 % de la largeur,
  le reste n'était que brume. Le gabarit est désormais en unités relatives et,
  au-delà d'environ 1780 px de large, la taille de base suit la fenêtre : tout
  s'agrandit en proportion (colonne, bandes, cartes, pastilles, texte), comme
  un zoom automatique. La colonne occupe maintenant 60 % d'un écran de
  2560 px comme de 1920 px. En dessous de 1780 px, et en mobile, rien ne
  change. Le facteur se règle en une ligne dans
  [`src/style.css`](https://github.com/laguildedessonges/guilde-des-songes/blob/main/src/style.css)
  (règle `html { font-size: clamp(16px, 0.9vw, 28px) }`).
- **Plus de rectangles dans la brume.** Sous Chrome pour Windows, de grands
  rectangles aux bords nets apparaissaient dans la brume. Le calcul du bruit
  reposait sur un sinus de très grands nombres, que le pilote graphique de
  Windows (ANGLE sur Direct3D) approxime mal : chaque case du quadrillage du
  bruit ressortait. Le hachage n'utilise plus de sinus et ses coordonnées sont
  bornées ; la brume est identique sur Mac, où elle était déjà lisse.

### Le site occupe tout l'écran, quel que soit le navigateur — 13 septembre

Vérification de l'affichage sur toutes les pages, du grand écran (1920 px) au
mobile (375 px), en clair comme en sombre : rien ne déborde, l'entête et le pied
de page vont bord à bord, et le pied de page reste collé en bas des pages
courtes (gazette, ressources). Deux corrections en ressortent :

- **Hauteur de la fenêtre sur mobile.** Sur Safari iOS et Chrome Android, la
  hauteur « 100vh » compte la barre d'adresse rétractée : sur une page courte,
  le pied de page se retrouvait sous cette barre et la page défilait pour
  rien. Le site suit désormais la hauteur réellement visible (`100dvh`), avec
  l'ancienne valeur en repli pour les navigateurs plus anciens.
- **Brume sans WebGL.** Quand le navigateur ne fournit pas WebGL (accélération
  désactivée, navigateur ancien, certains modes privés), la brume renonçait
  avec une erreur. Elle renonce maintenant en silence : le site s'affiche
  complet, sur son fond uni.

Les propriétés CSS utilisées par le site (`color-mix`, `text-wrap: balance`,
`backdrop-filter`, `dvh`) sont prises en charge par Safari 16.4+, Firefox 121+
et Chrome 108+ ; en deçà, elles se dégradent sans casser la mise en page.

### Le site n'inscrit plus, il écrit à la Guilde — 12 septembre

La Guilde veut d'abord échanger avec la personne — répondre à ses questions,
l'accueillir si c'est sa première partie. Le formulaire des soirées mensuelles
**prépare donc un message vers la boîte de l'association**, et c'est la Guilde
qui inscrit ensuite, à la main ou en guidant vers le Discord.

- **Une soirée mensuelle ouvre son formulaire même sans quota** dans la colonne
  « Places ». Elle accueille, c'est tout : ni compteur ni limite annoncée.
- **Le site n'écrit plus rien dans la feuille.** `doPost` a disparu du script :
  un point d'écriture public que plus personne n'appelle n'aurait laissé qu'une
  porte ouverte sur le classeur.
- **Les inscriptions arrivent par deux chemins**, dans le même registre :
  saisies à la main, ou relevées sur l'événement Discord. La colonne
  « Origine » cesse d'être imposée — « Discord » appartient au script, le reste
  est à vous.

> **À faire dans le classeur** : un push sur GitHub ne met pas à jour le script
> de la feuille. Tant que la version de
> [`docs/agenda-google-sheet.gs`](https://github.com/laguildedessonges/guilde-des-songes/blob/main/docs/agenda-google-sheet.gs) n'est pas
> recopiée dans l'éditeur Apps Script et redéployée, le `doPost` de l'ancien
> déploiement reste en place. Le site, lui, ne fait plus que lire l'agenda : il
> fonctionne normalement en attendant.

### Une page « Ressources » — 5 septembre

Nouvelle entrée dans la barre de navigation et nouvelle page `/ressources`,
pour les documents de la vie associative. Deux vignettes côte à côte, au même
gabarit que les cartes de la page Partenaires.

- **La charte pour de bonnes parties** — en préparation : ce que la Guilde
  attend autour de la table, joueur·ses comme meneur·ses.
- **Le flyer de l'association** — l'affiche de la saison 26-27, téléchargeable.

**Pour publier un document** : déposer le fichier dans `src/documents/` sous le
nom attendu, et c'est tout — le bouton « Télécharger » apparaît de lui-même au
build, comme un numéro de gazette. L'extension n'a pas d'importance (`.pdf`,
`.png`, `.docx`…), seul le nom compte : il est indiqué par le champ `fichier`
dans [`src/data/ressources.js`](https://github.com/laguildedessonges/guilde-des-songes/blob/main/src/data/ressources.js). Tant que le fichier
n'est pas là, la vignette annonce « Bientôt disponible » plutôt que d'offrir un
lien mort.

### La page Partenaires — 5 septembre

Deux partenaires de plus :

- **Ludimania**, le festival de jeu de Saint-Apollinaire, à l'Espace Tabourot
  des Accords : deux jours gratuits chaque année, éditeurs et animations.
- **Tales of C.**, duo d'auteurs dijonnais de scénarios lovecraftiens ancrés
  dans l'Histoire, dont les PDF sont en accès libre.

La vignette accepte désormais de se passer d'adresse — Tales of C. n'est ni un
lieu ni une boutique. Le chapô de la page a été réécrit au passage.

**La Clepsydre** affiche ses avantages adhérents : boisson offerte au MJ, et
consommation à 4 €/h/personne. Deux pastilles plutôt qu'une seule ligne, qui
réunies débordaient de la vignette en mobile — le champ des avantages accepte
donc maintenant une liste autant qu'un avantage isolé.

### Adhésion et soirées mensuelles — 5 septembre

- La carte **« Mineur·es »** de la page d'accueil précise que l'autorisation
  parentale est requise, et que les parents peuvent être accompagnateurs.
- Le chapô de l'agenda dit que **les soirées mensuelles sont ouvertes à toutes
  et tous**, sans compte Discord : le site propose son formulaire, un pseudo
  personnel suffit.

### L'agenda s'affiche sans attente — 5 septembre

La feuille Google met environ **trois secondes** à répondre. Jusqu'ici la
requête ne partait qu'à l'ouverture de la page Agenda, et ces trois secondes se
passaient devant « Chargement de l'agenda… ». Elle part désormais **dès
l'ouverture du site**, quelle que soit la page d'arrivée : en cliquant sur
« Agenda » depuis une autre page, la liste est complète en une douzaine de
millisecondes, sans écran d'attente. La réponse est gardée en mémoire et
redemandée en arrière-plan seulement au-delà de cinq minutes, pour que les
places restantes ne se figent pas.

Une arrivée **directe** sur `/agenda` (lien partagé, favori) affiche toujours
l'attente : les trois secondes de la feuille sont incompressibles côté
navigateur.

### Témoignages d'adhérents — 5 septembre

Nouvelle section sur la page d'accueil, entre « Infos pratiques » et « Nous
rejoindre », avec les témoignages de Flex, Jonathan et Elisa. Chaque témoignage
est une carte : bulle de conversation, nom et rôle à gauche, citation à droite.
Une entrée « Témoignages » a été ajoutée au déroulant « Accueil » de la barre de
navigation.

Les témoignages sont présentés en une seule colonne : ils sont de longueurs très
inégales, et côte à côte les plus courts auraient laissé de grands vides. Sous
700 px, l'identité passe au-dessus de la citation.

**Pour en ajouter un** : ouvrir
[`src/components/TestimonialsSection.vue`](https://github.com/laguildedessonges/guilde-des-songes/blob/main/src/components/TestimonialsSection.vue)
et compléter la liste `testimonials` (`name`, `role`, `quote`).

### Inscriptions et feuille Google — 4 septembre

Grosse série de changements sur le classeur qui pilote l'agenda.

- **Colonne « Statut »** (colonne A de l'onglet « Événements ») : remplie toute
  seule à partir de la date — « à venir » ou « terminé ». Elle se met à jour à
  l'ouverture du classeur, dès qu'une date change, et chaque nuit. C'est une
  colonne de travail, jamais publiée sur le site : inutile d'y écrire.
- **Colonne « Places » libre** : vide = ni formulaire ni compteur sur le site ;
  un nombre ouvre les inscriptions et le site décompte ce qu'il reste ;
  « Complet » les ferme. La liste déroulante propose les valeurs courantes sans
  interdire les autres.
- **Le compteur de places ne dépend plus du formulaire** : le nombre de places
  restantes s'affiche même quand l'inscription se fait sur Discord.
- **Les « Intéressé·e » de Discord valent inscription** : c'est la convention à
  la Guilde. Le script relève les pseudos des personnes intéressées par
  l'événement Discord et les ajoute au registre, marqués « Origine : Discord ».
  Ces lignes sont gérées par le script — ne pas les modifier à la main.
- **Le formulaire du site accepte un prénom autant qu'un pseudo Discord** : pas
  besoin de créer un compte Discord pour s'inscrire. Un pseudo identique à celui
  de Discord évite simplement de compter la personne deux fois.
- **Mention de conservation des données** sous le formulaire d'inscription.
- **Archives** : rangement par type, remplies dès l'installation ; les deux
  agendas se classent seuls par date ; les inscriptions sont groupées par soirée.
- **Menu « Guilde »** dans le classeur : *Ranger : archives et inscriptions*,
  *Relever les inscrits Discord*, *Vérifier le lien avec Discord*.

Le script complet et son mode d'emploi sont dans
[`docs/agenda-google-sheet.gs`](https://github.com/laguildedessonges/guilde-des-songes/blob/main/docs/agenda-google-sheet.gs).

---

## Août 2026

### Agenda

- L'agenda est **piloté par la feuille Google** : c'est elle la source, plus de
  parties fantômes écrites en dur dans le site.
- **Fenêtre de détails** au clic sur une partie, vignettes étiquetées par type
  (campagne, one-shot, soirée mensuelle, événement), typographie française
  (espaces insécables devant `: ; ! ?`).
- Les inscriptions passent **aussi par l'agenda**, en plus du Discord.

### Contenu

- **Essai gratuit de trois séances** annoncé dans « Nous rejoindre ».
- Les **jeux de plateau** remplacent les parties solo dans « Nos parties ».
- **La Maison Phare** rejoint les partenaires ; lien direct vers le site de
  l'Espace Baudelaire.
- Partenaires présentés en **vignettes 2×2**, larges et basses.
- Gazette : le numéro de démonstration est retiré, remplacé par
  « Été 2026 — à paraître ».

### Affichage

- **Thème clair / sombre**, avec un sélecteur dans la barre.
- **Mobile** : brume allégée pour rester lisible, sélecteur de thème dans la
  barre plutôt que dans le menu, pied de page allégé.
- **Pied de page** : logos de la Côte-d'Or et de la Ville de Dijon à côté de
  celui de la Guilde, sur une ligne discrète.

### Publication

- **Mise en ligne automatique** : le workflow GitHub Actions reconstruit et
  publie le site à chaque push sur `main`, y compris les modifications faites
  depuis l'interface web de GitHub. Compter une à deux minutes ; l'avancement est
  visible dans l'onglet **Actions**.
- Côté GitHub, **Settings → Pages → Source doit rester « GitHub Actions »**.
  Réglé sur « Deploy from a branch », la page reste blanche.
- **URL propres** (`/agenda`, et non `#/agenda`). Le chemin de publication est
  fixé par `BASE_PATH` dans le workflow : `/guilde-des-songes/` sur GitHub Pages,
  `/` sur un domaine servi à la racine.
