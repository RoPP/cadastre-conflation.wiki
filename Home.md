* tu sélectionnes le calque "machin prediction"
* tu selectionnes tout (ctrl+a)
* tu fais un rechercher (ctrl+f), tu tapes type:way et tu sélectionnes l'option "dans la sélection"
* tu cliques sur le menu fenetres -> todo list. Ça va afficher l'onglet todo sur la droite
* tu cliques sur le bouton "ajouter" de la todolist
* normalement t'en es là : 
* tu peux double cliquer sur le 1er item, ça va te faire zoomer dessus
* tu sélectionnes le calque "house simplifié" (la coche verte à côté du calque)
* tu fusionnes les batiments segmentés (c pas tjs le cas, donc c à traiter un par un)
* s'il faut fusionner tu prends les 2 morceaux du batiment puis Outils -> Joindre les zones superposés
* ensuite dans la fenetre todo, tu fais "Marquer" et ça te passe au suivant et tu continues jusqu'a ce que t'aies fini la liste 

* Tu télécharges les données openstreetmap dans un nouveau calque avec la 3ème icone en haut (la fleche verte qui descend) : Rechercher un lieu -> nom du lieu tu tapes la ville, puis tu télécharges l'objet de type "boundary"
* Menu Fenetres -> Relations s'il est pas activé
* Sur la droite dans le pan "Relations", tu double clic sur la frontière[8] (le 8 c'est important) associé à ta commune, donc frontière[8] ("Upie") si tu fais upie
* tu sélectionnes tout l'intérieur avec Menu Sélection -> All inside [ experimental ]
* Tu filtres pour avoir que les batiments avec Ctrl+F type:way building=* et l'option "trouver dans la selection" 
* Menu fenetre -> Conflation
* Dans le pan Conflation, tu cliques "Configure"
* Tu cliques sur "Figer" de la ligne "Subject"
* normalement ça doit t'afficher le nb de batiments à côté
* tu reprends le calque "house simplifié"
* tu sélectionnes tout "ctrl+A"	
* tu filtres comme pour 5.
* tu refais 7.
* idem que 8., sauf que cette fois c'est la ligne "Reference"
* là ta fenêtre doit ressembler à ça :
* tu cliques sur Générer les correspondances


* tu réselectionnes le calque "osm layer"
* enfin celui des données OSM, parce que sinon tu vas travailler dans le mauvais calque
* ensuite tu prends la liste Reference only, tu sélectionnes tout ("ctrl+a"), et tu ajoutes
* tu prends la liste matching, tu tries par score et/ou distance et tu fusionnes les correspondances (en gros tout ce qui est distance < 5m tu peux fusionner sans regarder)
* sur une commune moyenne en général il te reste ~30 items à gérer à la main ensuite, donc tu doubles cliques le 1er, tu regardes s'il faut fusionner ou pas et tu gères le cas