# City Poster Studio — affiche de carte

Cette application Windows transforme une ville en affiche de rue que l'on peut accrocher au mur. Elle dessine avec de vraies données de rues, d'eau, de parcs et de voies ferrées : les rues sont graduées en lignes, l'eau et les parcs prennent leurs couleurs, et le nom de la ville, le pays et les coordonnées figurent sur le papier. Seize modèles soigneusement réglés donnent aux mêmes rues seize tempéraments — du minimalisme nordique à la porcelaine bleu-blanc, de l'encre à la nuit néon. Explorer, prévisualiser et ajuster sont gratuits ; l'export nécessite un abonnement mensuel, résiliable à tout moment. Les affiches sont rendues sur votre propre ordinateur.

## Démarrage rapide

1. **Rechercher une ville** : saisissez un nom (ex. Shanghai, Paris) et choisissez un résultat. La base de données hors ligne contient environ 34 000 villes et accepte les noms chinois et les alias.
2. **Choisir un style** : porcelaine, vintage, aquarelle, cerisier en fleur, neige d'hiver, Nouvel An et bien d'autres — un clic suffit, le mode affiche montre le résultat à tout moment.
3. **Cadrer la carte** : en mode carte, faites glisser et zoomez pour englober les quelques rues voulues ; le curseur « Ajuster la zone » affine l'étendue au sol.
4. **Exporter** : PNG / PDF / SVG, tous de qualité impression. Sans abonnement, le PNG porte un filigrane ; avec abonnement, vous obtenez des images haute résolution et des fichiers vectoriels sans filigrane.

## Mode carte et mode affiche

Le mode carte sert à trouver le lieu et à cadrer la zone : déplacez et zoomez comme sur une carte ordinaire. Le mode affiche montre le résultat final — proportions du papier, couleurs et texte se mettent à jour en direct. Toute modification dans l'un des modes apparaît immédiatement sur l'affiche, et les allers-retours conservent l'état.

Les flèches à gauche de la barre de titre fonctionnent comme les boutons précédent/suivant d'un navigateur : **Alt+←** et **Alt+→**, ou les boutons latéraux de la souris. Une page rouverte retrouve l'état dans lequel vous l'avez quittée.

## Modèles de style

Seize modèles, chacun avec sa palette, ses calques et son cadre : minimalisme nordique, noir et or, bleu minuit (gratuits) ; blueprint, vintage, aquarelle, souvenir rosé, encre, rouge du Nouvel An, porcelaine bleu-blanc, nuit néon, Morandi, neige d'hiver, cerisier en fleur, cinabre et or, Bauhaus (débloqués par abonnement).

Le modèle fixe l'épaisseur et les couleurs des traits, les teintes de l'eau et des parcs, ainsi que le cadre. Les recolorations individuelles dans le panneau des calques remplacent les valeurs par défaut du modèle. Changer de modèle ne fait pas perdre le lieu ni la zone choisis.

## Formats de papier

| Papier | mm | Papier | mm |
| --- | --- | --- | --- |
| A4 | 210×297 | A1 | 594×841 |
| A3 | 297×420 | A0 | 841×1189 |
| A2 | 420×594 | 50×70 | 500×700 |

Des formats libres de 50 à 2000 mm sont également possibles. Le papier détermine les proportions de l'affiche et les dimensions physiques du PDF ; les exports PNG font 1500 ou 3000 pixels de large. Un petit papier avec une grande zone au sol donne des traits très denses — vérifiez l'aperçu avant de choisir.

## Échelle et zone au sol

Échelle = largeur du papier ÷ largeur au sol. Un A2 couvrant 21 km s'imprime à environ 1:50 000 ; à 1:500, le même A2 ne couvre que 210 m et les rues paraissent beaucoup plus épaisses. La plus petite zone dans l'application est de 1 km.

L'échelle n'est donc pas un chiffre à saisir : elle découle de la zone cadrée et du papier choisi. Élargissez la zone pour une ville entière, réduisez-la pour la texture de quelques rues. Les tuiles proviennent de données des niveaux z12 à z14 ; zoomer davantage n'invente pas de détails absents de la carte.

## Calques et couleurs

Fond, eau, parcs, bâtiments, voies ferrées et chaque classe de routes peuvent être recolorés et affichés ou masqués séparément ; la mise à l'échelle des épaisseurs ajuste toutes les routes ensemble. Usages courants : masquer les bâtiments pour une feuille plus calme, ne garder que les axes principaux pour rythmer les lignes, ou éloigner la couleur de l'eau du ton du papier.

## Titre et texte

Titre, sous-titre, coordonnées et date sont modifiables. Le nom de la ville et du pays viennent par défaut de la recherche, les coordonnées du centre de la zone cadrée. Un texte personnalisé ne change pas la carte, seulement la typographie.

## Abonnement et filigrane

Jusqu'à l'abonnement, l'aperçu porte un filigrane en damier et l'export de fichiers (PNG 1500/3000 px et PDF vectoriel) reste verrouillé ; l'abonnement retire le filigrane et débloque l'export. La recherche de villes, la consultation de la carte, le cadrage, le changement de modèle et le réglage des calques restent gratuits — l'abonnement ne concerne que le filigrane de l'aperçu et l'export. Il est géré via le Microsoft Store ; l'application ne stocke aucun compte ni mot de passe.

## Questions fréquentes

**Ville introuvable ?** Le référentiel vient de GeoNames — essayez le nom anglais ou romanisé. Les très petites communes figurent peut-être pas parmi les 34 000 entrées.

**Le PDF ne correspond pas au papier ?** Le PDF est édité aux dimensions physiques du papier choisi. Imprimez en « Taille réelle / 100 % », pas en « Ajuster à la page ».

**Une couleur ne s'applique pas ?** Changez une fois de style pour resynchroniser : le changement de modèle redessine toute l'affiche avec les réglages de calques actuels.

## Sources des données et remerciements

Rues, eau et parcs proviennent des contributeurs d'**OpenStreetMap**, via le service de tuiles **OpenFreeMap** ; noms de villes et coordonnées d'un référentiel **GeoNames** hors ligne (CC BY 4.0). L'utilisation télécharge quelques tuiles publiques à la demande et les met en cache localement, avec une limite de taille et sans envoi vers un serveur. L'application elle-même ne collecte aucune donnée, n'a pas de compte et pas de télémétrie.

Besoin d'aide ? Écrivez à **gaqo@outlook.com**.
