Sert de contrôleur entre le Modèle et la Vue et à faire le lien entre les deux. Effectue une tâche selon un évènement.

* **`.setView`** : Charge et initialise la Vue selon l’onglet choisit
* **`.showAll `**: Montre tous les éléments au chargement.
* **`.showActive`** : Montre seulement les éléments en cours
* **`.showCompleted `**:  Montre seulement les éléments complétés
* **`.addItem `**: Enregistre un nouvel élément et l’affiche sur la page
* **`.editItem`** : Déclenche le mode mise à jour d’un élément
* **`.editItemSave`** : Sauvegarde la mise à jour d’un élément
* **`.editItemCancel`** : Quitte le mode mise à jour d’un élément
* **`.removeItem`** : Retire un élément selon son Identifiant du DOM et du stockage
* **`.removeCompletedItems`** : Retire tous les éléments complétés du DOM et du stockage
* **`.toggleComplete `**: Bascule un élément en mode complété ou non selon l’Identifiant d’un élément
* **`.toggleAll`** : Bascule tous les éléments en mode complétés ou non
* **`._updateCount`** : Met à jour le nombre d’éléments visibles sur la page selon le nombre de to-do
* **`._filter`** : Met à jour les to-do selon l’onglet choisit par l’utilisateur
* **`.updateFilterState`** :  Met à jour les différents onglets selon le nombre de to-do complétés.
