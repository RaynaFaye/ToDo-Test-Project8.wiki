Correction d’une faute de frappe à la ligne #95 dans le fichier `controller.js` (adddItem au lieu de addItem)

Ajout d’une boucle de contrôle pour vérifier que le nouvel ID généré n’est pas déjà utilisé à la ligne #88 du fichier `store.js`

A la ligne #132 du fichier `store.js`, double boucle combinée en une seule boucle.

Ligne #160 du fichier `controller.js`, partie du code utilisée uniquement pour la console, cette partie est enlevée.

Mise à jour du fichier `index.css` dans le dossier todomvc-app-css, qui permet d’afficher correctement les cases à cocher dans le navigateur Firefox.

Ajout de id="toggle-all" name="toggle-all" dans l'input avec le même nom
```html
<input class="toggle-all" type="checkbox" id="toggle-all" name="toggle-all">
``` 
dans la section main pour permettre de cocher toutes les cases après mise à jour des fichiers css.

Rajout de Tests dans le fichier `ControllerSpec.js` aux lignes #62, #92, #103, #157, #166, #173, #184, #196, #210, #258, #311
