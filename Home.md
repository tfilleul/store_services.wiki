# Authentification :+1: 
Utilisation d'un jeton géré par Spring Security. 
Lors de la connexion, un token est créé et est renvoyé dans la réponse HTTP pour être stocké dans le "root scope".
A chaque renvoie de requête HTTP, le token est transmis de nouveau dans le HEADER Http grâce à un interceptor angular.

Le service d'authentification gère les accès à l'appli pour l'utilisateur.

