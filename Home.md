# Authentification :+1: 
## Cinématique de l'utilisation d'un jeton géré par Spring Security. 
Lors de la connexion (méthode logon), un token est créé et est renvoyé dans la réponse HTTP pour être stocké dans le "root scope".
A chaque renvoie de requête HTTP, le token est transmis de nouveau dans le HEADER `X-Auth-Token` grâce à un interceptor angular dans app.js.

***
Cote Back End, un filtre de servlet vérifie la présence du jeton et le valide. La validation passe par un accès à la base avec le username, la date d'expiration et une comparaison de la signature MD5 du jeton.

> La signature MD5 du jeton est calculé en fonction du username, du password, de la date d'expiration et d'une clé.

Le service d'authentification gère les accès à l'appli pour l'utilisateur. Il propose 2 méthodes.
Une méthode de login et une méthode de logout.



