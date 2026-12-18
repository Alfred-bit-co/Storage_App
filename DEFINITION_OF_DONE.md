# Définition de « terminé » (commune à l'équipe)

Un récit n'est compté comme livré que si les six points sont vrais :

1. Les critères d'acceptation sont vérifiés par au moins un test automatisé qui passe (cas nominal **et** cas de refus).
2. Le code est relu et approuvé par l'autre membre via une demande de fusion ; aucun commit direct sur `main`.
3. Aucun secret (mot de passe, clé) dans le dépôt ; configuration par variables d'environnement ; CSRF activé sur les formulaires.
4. Les règles de gestion (stock non négatif, seuil, stock par boutique, utilisateur tracé) sont dans la couche service avec un test unitaire `pytest` ; les droits sont vérifiés côté serveur.
5. Tout changement de schéma = nouvelle migration (jamais une migration appliquée modifiée) ; README à jour si l'installation change.
6. L'application démarre depuis `main` après la fusion et la fonction est démontrable.
