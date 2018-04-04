Permet d’extraire complètement le **_DOM_** du navigateur. Il existe deux points d’entrées :

1 . Bind : prend un évènement d’application to-do et enregistre le handler

2 . Render :  rend la commande donnée avec les options.

* **`._removeItem `**: retire l’élément sur la page
* **`._clearCompletedButton`** : affiche ou non le bouton pour supprimer toutes les tâches complétées
* **`._setFilter`** :  Affiche l’onglet selon le choix de l’utilisateur
* **`._elementComplete `**: vérifie si un élément est coché et lui applique ou non le fait d’être complété
* **`._editItem`** :  crée un input sur l’élément pour le mettre à jour
* **`._editItemDone`** : retire le input de l’élément mis à jour
* **`.render`** : Liste de commandes d’actions à effectuer comme montrer les tâches, mettre à jour, supprimer, etc
* **`._itemId`** : retrouve l’Identifiant d’un élément
* **`._bindItemEditDone`** : après mise à jour d’un élément, lui appliquer la nouvelle valeur du titre
* **`._bindItemEditCancel`** : permet d’utiliser la touche échap pour quitter la mise à jour d’un élément
* **`.bind`** : effectue une action selon l’évènement choisit
