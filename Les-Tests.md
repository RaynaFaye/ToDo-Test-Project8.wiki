Un fichier existant avec des tests est fourni avec cette application. Ceux-ci se trouvent dans le dossier test, dans le fichier `ControllerSpec.js`. 

Dans ce fichier, tous les tests déjà écrits avec cette application y figure.

Pour voir le fonctionnement des tests, il suffit d’ouvrir le fichier `SpecRunner.html`. Assurer vous d’avoir Jasmine installé auparavant.

Ces différents tests permettent de vérifier la bonne utilisation du programme, et de contrôler le bon fonctionnement de l’application par la suite en cas de modification.

<br><br>
Exemple de tests qui vérifie que toutes les tâches sont basculées comme complétées ou non :

<br>

```javascript
describe('toggle all', function () {
    it('should toggle all todos to completed', function () {
        var todo = {id: 42, title: 'my todo', completed: false};
	setUpModel([todo]);

        subject.setView('');

	view.trigger('toggleAll', {id: 42, completed: true});

        expect(model.update).toHaveBeenCalledWith(42, {completed: true}, jasmine.any(Function));
    });

    it('should update the view', function () {
        var todo = {id: 42, title: 'my todo', completed: false};
	setUpModel([todo]);
            
	subject.setView('');

	view.trigger('toggleAll', {id: 42, completed: true});
            
        expect(view.render).toHaveBeenCalledWith('elementComplete', {id: 42, completed: true});
    });
});
```

<br>

En ouvrant le fichier `SpecRunner.html`, on aura un aperçu comme ceci lorsque les tests réussissent : 

<br>

![screenshot of when tests succeed](https://github.com/RaynaFaye/ToDo-Test-Project8/blob/master/screenshot2.png)
