Permet de créer un nouveau To-do en initialisant le contrôleur, la vue, le model, le template et le store.

Celui-ci permet la vue au chargement sur toutes les tâches et change celui-ci lorsque l’utilisateur choisi un autre onglet : **_all, active ou complete_**.

Extrait de code: 

```javascript
function Todo(name) {
    this.storage = new app.Store(name);
    this.model = new app.Model(this.storage);
    this.template = new app.Template();
    this.view = new app.View(this.template);
    this.controller = new app.Controller(this.model, this.view);
}
```