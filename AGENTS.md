# HazardWatch · Contributions

Une branche par ticket depuis `main`. Vérifier le résultat attendu, les dépendances et les critères avant de commencer. Signaler les ambiguïtés en une fois. Aucun secret dans Git.

Suivre le README pour installer CLIMADA avec conda-forge. Depuis hazard_watch/, exécuter `conda run -n climada_env python test_digest.py` et `conda run -n climada_env python test_video.py`. Documenter les sources, unités et hypothèses. Exclure les données générées. Séparer tests locaux, traitements Earth Engine et publication.

## Suivi et revue

Préfixer le ticket par [À préciser], [Prêt], [En cours], [Bloqué], [En revue] ou [Terminé]. Une seule personne ou agent responsable par ticket.
Ouvrir une petite PR vers `main` avec lien du ticket, résultat, commandes et résultats des tests, vérification manuelle et incertitudes. Joindre des captures pour l’interface. Revue indépendante et fusion par le responsable du projet.
