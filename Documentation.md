La documentation petit à petit

![](http://4.bp.blogspot.com/-N8JFMGPRw0c/TV_A85c91-I/AAAAAAAAAYc/aKctUbqudxo/s200/200px-Point-d%2527interrogation-Quiz.png)

Les robots proposés ont été testé sur GBPUSD, les paramètres sont optimisés à la main car il n'existe pas encore d'optimisation logicielle sur [cAlgo](http://www.spotware.com/).

Pour tester une seule stratégie d'indicateur parmi
* William Percent Range,
* Zigzag Kwan MBFX Timing,
* Zigzag,
* Double Candle,
* Trend Magic.

Il faut qu'un seul de ces derniers soit positionner sur "Oui" les autres étant positionnés sur "Non"

Pour tester une combinaison de ces indicateurs, mixez entre "Oui" pour rendre la stratégie de cet indicateur actif, sur "Non" pour le désactiver. Vous pouvez définir le seuil de déclanchement d'un ordre d'achat ou de vente en modifiant le paramètre Multi *Strategie Signal Ceil*; si par exemple vous avez sélectionner trois stratégie à utiliser et placé *Strategie Signal Ceil* à *2*, l'ordre d'achat sera déclanché que si il y a au moins deux signaux d'achat, idem pour un signal de vente.

La période de test va du 1er janvier 2014 à la date la plus récente au moment du test.

TrailCut II est assez bon sur GBPUSD où il obient +36000 euros avec les paramètres par défaut fixés dans le code source et avec 
* Stratégie Williams Percent Range
* Période = D1 (Quotidien),
* WPR Source = Open.

![](http://www.dpaninfor.fr/Captures/Williams%20Percent%20Range%20Result.JPG)


Zigzag Kwan MBFX Timing obtient lui +10700 euros sur la même période toujours avec 
* Période = D1 (Quotidien),
* WPR Source = Open.

![](image:http://www.dpaninfor.fr/Captures/Zigzag%20Kwan%20MBFX%20Timing%20Result.JPG)

Trend Magic lui ne donne pas de bons résultats, mais il faut peut être modifier la stratégie utilisée dans TrailCut II.

![](http://www.dpaninfor.fr/Captures/trendMagic.JPG)

Breakout donne de bons résultats mais necessite de nombreuses positions ouvertes en même temps d'où un problème de marge potentielle :

![](http://www.dpaninfor.fr/Captures/breakout%20result.JPG)

[Ma page Facebook](https://www.facebook.com/ab.hacid)