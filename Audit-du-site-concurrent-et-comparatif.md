## Données techniques :
| Critères | Sous-critères | Notre Site | Site concurrent|
| -------- | ------------- | :--------: | :------------: |
|Temps de chargement | Page d’accueil | 400ms | 4000ms |
|                    | Scripting | 30ms | 700ms |
| Audit Console Google Chrome | Performance | 93% | 46% |
|                             | Accessibilité | 58% | 47% |
|                             | Bonnes Pratiques | 88% | 69% |
| Responsive |                                   | Oui | Non |
| Poids de la Page |                             | 29ko | 1090ko |


<br>

## Points Forts du concurrent :

* Un visuel accrocheur dès la page d’accueil
* Une partie de l’application permet de planifier des taches pour demain ou plus tard
* Une to-do list bien catégorisée

<br>

## Points sensibles : 

Les temps de chargement sont ralentis, pour les raisons suivantes :

* La phase d’analyse et compilation des fichiers, qui peut mettre jusqu’à **400ms**. En comparaison notre site effectue cette tache en **20ms**.
* Une image en arrière-plan d’une taille de 130 kb, qui met selon les tests entre **500 et 700ms** à charger.
* Un grand nombre d’éléments du DOM à charger : **1000ms** pour les récupérer et **3000ms** pour les charger.
* Les différents fichiers JavaScript, qui mettent chacun **400ms** à charger.
* Les différentes requêtes vers des sites (Facebook, Twitter) ralentissent le chargement. 
  * Les fichiers JavaScript vers ceux-ci, qui mettent eux entre **300ms à 500ms**.
  * Le temps de réponse de **500ms**, qui est nécessaire pour charger le jQuery UI.
* Du code JavaScript intégré dans les balises HTML ou des balises script entre les éléments qui forcent la page de charger ces éléments avant de passer au suivant.
* La publicité qui va charger et qui peut ralentir la page au chargement. Si elle change pendant que la page est ouverte, cela peut ralentir l’action d’ajouter ou supprimer des taches.
* L’ajout ou la suppression de tâches qui met **155 ms**. En comparaison notre site met moins de **20ms** pour effectuer ces taches.

<br>

## Pistes d’améliorations du site concurrent :

* Meilleures utilisations des balises html pour l’accessibilité et le SEO
* Modification du format des 12 images en format SVG, pour diminuer le temps de chargement. Ou compression des images.
* Minifier la taille des fichiers JavaScript
* Utilisation du JavaScript exclusivement dans des fichiers externes et les placer en fin de page et non les appeler avec onclick dans la balises html.

<br>

## En vue d’un éventuel scaling de notre site :

* Mettre en place une balise meta viewport pour contrôler la mise en page.
* Ajouter des labels pour une meilleur accessibilité.
* Retravailler le contraste des couleurs pour améliorer l’accessibilité.
* Utiliser un outil de compression pour minifier nos fichiers lors d’une mise en ligne.
* Garder un minimum de publicités pour ne pas impacter le temps de chargement.
* Ne pas surcharger les éléments du DOM.
* Limiter les requêtes vers d’autres sites.
