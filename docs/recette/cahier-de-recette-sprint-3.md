# Cahier de recette

> Un **test de recette** se fait à la main, dans le navigateur, comme le ferait un client.
> On écrit à l'avance ce qu'on fait et ce qu'on doit voir, puis on note le résultat.
> À compléter à chaque sprint : on ajoute des lignes, on ne supprime jamais les anciennes.
> Avant chaque fin de sprint, on **rejoue tous les tests** : si un test qui passait ne passe
> plus, c'est une **régression** à corriger en priorité.

| N° | Sprint | Ce que je fais | Ce que je dois voir | Résultat (date, OK / KO) |
|---|---|---|---|---|
| 1 | 1 | J'ouvre la page d'accueil | « ✔ Base de données connectée : 9 produits trouvés » | |
| 2 | 1 | Je clique sur « La carte » | 9 produits, avec leur prix au format 9,00 € | |
| 3 | 2 | … | … | |
| 4 | 3 | Depuis « Nos restaurants », je choisis République | La carte s'affiche ; le restaurant République est conservé pour le panier et la commande | |
| 5 | 3 | J'ajoute deux Crousty classiques avec deux sauces différentes, puis un soda | Le panier contient trois lignes distinctes : les deux Crousty avec leurs sauces et le soda | |
| 6 | 3 | Je consulte le panier | Le total affiché est de 20,50 € | |
| 7 | 3 | Je clique sur « Retirer » pour la ligne du soda | Le soda disparaît et le total passe à 18,00 € | |
| 8 | 3 | Je remplis le panier jusqu'à 10 articles, puis j'essaie d'en ajouter un 11e | Le 11e article est refusé avec un message ; le panier reste limité à 10 articles | |

Les résultats sont à renseigner après exécution manuelle des scénarios dans le navigateur. Les tests automatisés du panier (S3-08) se vérifient avec `dotnet test`.
