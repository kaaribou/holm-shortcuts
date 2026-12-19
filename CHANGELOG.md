# Changelog

## 1.1.0
- **Règles** ([#1](https://github.com/kaaribou/holm-shortcuts/issues/1)) : par bouton, une liste ordonnée de règles ; la première qui correspond change l'icône, l'image, les couleurs, le libellé, l'état actif et les actions au toucher / à l'appui long (« Aucune action » pour neutraliser). Une condition par règle sur l'entité du bouton ou une autre : états, « sauf ces états », au-dessus / en dessous, attribut ; l'ordre des règles permet de combiner plusieurs entités. Rubrique **Règles** dans l'éditeur (ajouter, ordonner, dupliquer, supprimer, résumé de chaque règle).
- **Couleurs séparées** ([#1](https://github.com/kaaribou/holm-shortcuts/issues/1)) : `icon_color`, `circle_color`, `circle_opacity`, `ring_color`, facultatives (par défaut, `color` colore tout comme avant), aussi réglables dans les règles.
- Traductions dans les 8 langues.

## 1.0.0
- Première version de **HOLM Shortcuts** : une barre de raccourcis animée pour les tableaux de bord.
- Boutons avec votre image (téléversée depuis l'éditeur ou `/local/…`), une icône ou une ambiance **HOLM FX** (ou une ambiance derrière une icône / image), image différente quand l'entité est active.
- Valeur en direct de l'entité, état actif (anneau lumineux, seuils au-dessus / en dessous, états choisis), pastilles (entités actives ou valeur).
- Actions au toucher et à l'appui long (vue, plus d'infos, basculer, action, adresse), raccourci `url`, vue en cours mise en évidence, boutons par utilisateur (`users`).
- Dispositions en rangée, grille ou défilante ; boutons simples, tuiles ou pastilles ; 4 tailles ; barre en verre dépoli, fond du thème ou transparente ; couleur, fond et arrondi réglables ; ambiance HOLM FX derrière toute la barre.
- Effets : apparition en cascade, survol, rebond et onde au toucher, vibration ; respect de la réduction des mouvements. Police des libellés ajustée si un mot ne tient pas.
- Éditeur visuel complet (ajouter, déplacer, dupliquer, supprimer des boutons), 8 langues.
