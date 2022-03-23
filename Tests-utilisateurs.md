AudioConf - tests utilisateurs
=====

**Test du 22 mars sur la fonctionnalité "Dashboard / Muter un participant" (D.B, B.S, B.M)**
- l'information textuelle "oui"/"non" pour "est en train de parler" et "est en sourdine" n'est pas immédiatement interprétable
- au clic sur "mettre en sourdine", on n'a pas de retour visuel indiquant que l'appel API est parti, on est tenté de recliquer
- on n'a pas d'autre information que le numéro de téléphone (qui est croppé) et qui est en train de parler pour savoir qui on doit muter
- une fois la personne mutée, le seul moyen pour elle de pouvoir parler de nouveau est de quitter la réunion et revenir