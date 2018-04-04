### Correction dans le fichier controller.js

Correction d’une faute de frappe à la ligne #95 dans le fichier `controller.js` (adddItem au lieu de addItem)

Ligne #160 du fichier `controller.js`, partie du code utilisée uniquement pour la console, cette partie est enlevée.

<br>

### Correction dans le fichier store.js

Ajout d’une boucle de contrôle pour vérifier que le nouvel ID généré n’est pas déjà utilisé à la ligne #88 du fichier `store.js`

```javascript
//Added verification if newId already exists, generate a new one
for (var j = 0; j < todos.length; j++) {
    if(newId === todos[j].id) {
        newId = "";
        for (var i = 0; i < 6; i++) {
            newId += charset.charAt(Math.floor(Math.random() * charset.length));
        }
     }
}
```

A la ligne #132 du fichier `store.js`, double boucle combinée en une seule boucle.

```javascript
//Took out the loop related to the todoId, doesn't seem to bring anything extra, and thus second loop unnecessary
for (var i = 0; i < todos.length; i++) { 
    if (todos[i].id === id) { //added === instead of ==
        todos.splice(i, 1); //Brought this up from loop under, now just one loop
    }
}
```

<br>

### Le CSS

Mise à jour du fichier `index.css` dans le dossier todomvc-app-css, qui permet d’afficher correctement les cases à cocher dans le navigateur Firefox.

<br>

### Mise à jour du fichier index.html

Ajout de id="toggle-all" name="toggle-all" dans l'input avec le même nom de class dans la section main pour permettre de cocher toutes les cases après mise à jour des fichiers css.
```html
<input class="toggle-all" type="checkbox" id="toggle-all" name="toggle-all">
``` 

<br>

### Tests

Rajout de Tests dans le fichier `ControllerSpec.js` aux lignes #62, #92, #103, #157, #166, #173, #184, #196, #210, #258, #311
