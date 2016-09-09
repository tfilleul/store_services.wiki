# Authentification :+1: 
## Cinématique de l'utilisation d'un jeton géré par Spring Security. 
Lors de la connexion (méthode logon), un token est créé et est renvoyé dans la réponse HTTP pour être stocké dans le "root scope".
A chaque renvoie de requête HTTP, le token est transmis de nouveau dans le HEADER `X-Auth-Token` grâce à un interceptor angular dans app.js.

***
Sur le Back End, un filtre de servlet vérifie la présence du jeton et le valide. La validation passe par un accès à la base avec le username, la date d'expiration et une comparaison de la signature MD5 du jeton.

> La signature MD5 du jeton est calculé en fonction du username, du password, de la date d'expiration et d'une clé.

Lors du renvoie d'un code Status 401, le user est automatiquement déconnecté (on vide les éléments du root context) et le context spring security est supprimé.
Angular intercepte une réponse en erreur (interceptor) et broadcast l'appel à une méthode dans main.js