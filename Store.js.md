Permet de créer un nouvel objet de stockage côté client et de créer une collection vide si aucune collection n’existe déjà.

* **`.find`** : trouve un objet qui correspond au query
* **`.findAll`** : récupère toutes les données de la collection
* **`.save`** : sauvegarde les données dans la Base de Données. Celui-ci va générer un Identifiant aléatoire pour l’objet en question. Si cette Identifiant est déjà existant, une vérification est mise en place pour générer un nouvel Identifiant unique.
* **`.remove`** : retire un élément selon l’Identifiant de l’élément
* **`.drop`** : vide le stockage et recommence avec un stockage vide
