# Performances tests

Old interface have been tested [here](https://gallant-dijkstra-4b1762.netlify.app/) and new [here](https://distracted-shockley-ed818d.netlify.app/) with Ligthouse on Chrome, in same conditions (on same server, just 1 employee in react list, 0 on jquery list)

## Index page
old jquery version : 👎 

![old_index]( https://distracted-shockley-ed818d.netlify.app/medias/tests/old_index.png)

new react version : 👍 

![new_index](https://distracted-shockley-ed818d.netlify.app/medias/tests/new_index.png)

As we see, performances are equivalent, whereas react version have more css style and is responsive

## List of employee page

old jquery version : 👎 

![old_index]( https://distracted-shockley-ed818d.netlify.app/medias/tests/old_list.png)

new react version : 👍 

![new_index](https://distracted-shockley-ed818d.netlify.app/medias/tests/new_list.png)

As we see, performances are equivalent, whereas react version have more css style and offers better possibilities to search on items

Total Blocking Time [https://web.dev/lighthouse-total-blocking-time/?utm_source=lighthouse&utm_medium=devtools]((tbt)) is the only  to have regressed:
Somme en millisecondes de toutes les périodes entre le First Contentful Paint et le Time to Interactive, lorsque la durée de la tâche a dépassé 50ms.

TBT mesure le temps total pendant lequel une page est bloquée pour répondre aux entrées de l'utilisateur, telles que les clics de souris, les pressions sur l'écran ou les pressions sur le clavier. La somme est calculée en ajoutant la partie bloquante de toutes les tâches longues entre First Contentful Paint et Time to Interactive . Toute tâche qui s'exécute pendant plus de 50 ms est une tâche longue. La durée après 50 ms est la partie de blocage. Par exemple, si Lighthouse détecte une tâche longue de 70 ms, la partie bloquante sera de 20 ms.

## dareboost


[old jquery version](https://www.dareboost.com/fr/report/a_161fbd9e4826248590158b163?reportIds=a_161fbd9e4826248590158b163)

[new react version](https://www.dareboost.com/fr/report/a_361fbad3673b86c1008abe959?reportIds=a_361fbad3673b86c1008abe959)

display time are almost equal, complet display take 0.17s more, especially because of firestore queries, manifest.json file loading, so we can say all right