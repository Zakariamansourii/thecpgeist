MPSI ACADEMIC OS — RECONSTRUCTION À PARTIR DE LA PREMIÈRE VERSION

Fichiers :
- index.html : application complète, style et logique locale.
- data/programme.json : liste du programme Maths + Physique qui est aussi intégrée dans index.html ; le site n'effectue aucun appel réseau pour charger les cours.
- sw.js : cache local sans API ni dépendance externe.
- manifest.webmanifest et icônes : installation PWA.

Programme intégré depuis la liste fournie dans la conversation : 78 cours de mathématiques (15 chapitres) et 31 cours de physique (6 chapitres), soit 109 cours.
État initial demandé : les 6 cours du chapitre Électronique sont marqués Maîtrisé (électrocinétique terminée) ; Mathématiques, Chapitre 4, Cours 2 « Limites et continuité » est marqué En cours ; les autres cours sont À faire.
Un TD À faire est associé à chaque cours ; les TD déjà existants sont réutilisés autant que possible.

FONCTIONS CONSERVÉES DE LA PREMIÈRE VERSION :
- matières visibles dans la progression du tableau de bord et gérées dans Programme ;
- Cours, Travaux, Séances, Semaine, Périodes, Stats ; le bouton Cours est placé après Stats ;
- sauvegarde locale sous la même clé localStorage mpsi_academic_os_v1 ; export JSON et restauration ;
- temps planifié et temps réalisé ; objectifs quotidiens et report à la semaine suivante.

MODIFICATIONS :
- suppression de l'Agenda/Calendrier et du bouton Plus ;
- recherche de cours par sous-chaîne (une partie du titre suffit) avec sélection obligatoire parmi les cours du programme ;
- chaque séance et chaque objectif planifié sont reliés à un cours ;
- dans Travaux, le filtre de date affiche uniquement les tâches dont l’échéance correspond au jour choisi, ainsi que les objectifs planifiés ce jour-là ;
- un type de travail « Cours » est créé automatiquement pour chaque cours du programme, en plus du TD associé ; les tâches de cours, TD et DM peuvent être datées et suivies séparément ;
- rétrospection hebdomadaire distincte de la planification ;
- statistiques : temps prévu/réalisé, rendement des objectifs (objectifs terminés / objectifs planifiés), couverture du temps prévu (temps réalisé / temps prévu), graphiques et pourcentage de complétude des chapitres.

COMPLÉTUDE DES CHAPITRES : Maîtrisé = 100 %, En cours = 50 %, À réviser = 75 %, À faire = 0 %. Le pourcentage du chapitre est la moyenne de ces valeurs sur les cours du chapitre. Cette règle est affichée dans l'application via les états des cours.

INSTALLATION :
1. Exporter les données de l'ancienne application avec le bouton Sauvegarder.
2. Décompresser l'archive.
3. Dans le dépôt GitHub Pages existant, remplacer index.html et sw.js, puis remplacer les icônes/manifest par ceux de l'archive si souhaité.
4. Commit et recharger le site avec Ctrl+F5.
5. Utiliser le même navigateur et la même URL pour retrouver le localStorage existant.
6. À la première ouverture, les 109 cours, leurs tâches de type « Cours » et leurs TD sont ajoutés sans effacer les données existantes. Les anciennes tâches, séances, plans et statuts sont conservés.

IMPORTANT : le site n'est pas déployé sur GitHub par cette archive. Tests exécutés dans Chromium après génération : recherche de cours, création et sauvegarde de travaux, séance, planification, rétrospection, affichage journalier des travaux, ordre de navigation et absence d’erreurs JavaScript. Le stockage du test est simulé ; vérifier encore sur le navigateur réel après déploiement.
