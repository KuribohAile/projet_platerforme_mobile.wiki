# Évolution du concept d'application

***
## Ajout de Commentaire et de Validation

Nous avions rencontrés des difficultés au cours de notre processus de reconnaissance d'image. En effet, nous avions du mal à appréhender son utilisation au sein d'une application mobile ce qui nous a conduit à utiliser une méthode annexe pour fournir les informations nécessaires à la description des photos des espèces prises. Nous utilisons un système de commentaires et de validation de descriptions pour renseigner les utilisateurs sur les espèces qu'ils ont rencontré. Nous sommes conscients que cela implique donc à certains de connaître d'avance les espèces et que l'on peut perdre l'aspect éducatif "rapide" comme il faut attendre des commentaires et des validations pour être sûr.

[Alexis](https://github.com/KuribohAile/projet_platerforme_mobile/wiki/Concept-de-l'application#alexis-le-parent-%C3%A9ducateur), notre parent éducateur, est un peu déçu de ne pas avoir accès à une reconnaissance plus instantanée mais il sait faire preuve d'adaptativité. Il pourra par exemple de faire une sortie où il prend en photo avec ses élèves les espèces qu'ils croisent puis une séance où ils recherchent, commentent et valident tous ensemble les photos qui ont été prises.

[Clémentine](https://github.com/KuribohAile/projet_platerforme_mobile/wiki/Concept-de-l'application#cl%C3%A9mentine-lobservatrice-urbaine), notre observatrice urbaine, est un peu perturbée par ce choix. Elle préférerait être un peu seule dans cette démarche de reconnaissance afin de garder ce côté aventurier mais elle comprend que l'entraide peut aussi être une forme d'aventure humaine. 

## Ajout et compréhension de la reconnaissance d'image

Au fil de nos recherches et de nos essais, nous avons pu implémenter de la reconnaissance d'image grâce à l'API de Google. Nous avions cependant rencontrer un soucis lors de son utilisation. En effet, nous ne pouvions détecter qu'un animal est un animal et une plante, une plante. C'est d'ailleurs ce qui nous a poussé à implémenter les commentaires et la validation (présentés au-dessus).
Mais, lors de notre dernière semaine, nous nous sommes rendus compte de quelque chose. La reconnaissance d'image fonctionne très bien... mais pour les utilisateurs situés aux USA ! Pour ceux en dehors, il faut utiliser un VPN pour changer sa localisation.

[Alexis](https://github.com/KuribohAile/projet_platerforme_mobile/wiki/Concept-de-l'application#alexis-le-parent-%C3%A9ducateur) est mitigé de cette découverte. Il aurait préféré ne pas avoir recours à un VPN pour utiliser à son plein potentiel l'application car s'il veut l'utiliser avec ses élèves, ils vont devoir tous en avoir un pour la sortie ou bien cela peut faire l'objet d'une autre séance avec cette fois un seul appareil possédant un VPN pour faire de la reconnaissance.

[Clémentine](https://github.com/KuribohAile/projet_platerforme_mobile/wiki/Concept-de-l'application#cl%C3%A9mentine-lobservatrice-urbaine) est plutôt satisfaite de cette nouvelle, elle avait peur de devoir attendre à chaque fois des commentaires et des validations pour combler sa soif de connaissance. Avec un simple VPN, elle pourra conserver son indépendance et son esprit aventurière pour la découverte de la nature autour d'elle.

## Retour des fiches descriptives

Précédemment abandonner faute de liant entre les photos et leur descriptions, l'utilisation de l'API Google nous a permis de faire revenir les fiches descriptives. Celle-ci sont accessible avec l'API.


[Alexis](https://github.com/KuribohAile/projet_platerforme_mobile/wiki/Concept-de-l'application#alexis-le-parent-%C3%A9ducateur) est très content de leur retour. Il va pouvoir les mettre à profit avec ses élèves ou ses enfants pour leur permettre de découvrir la nature autour d'eux.

[Clémentine](https://github.com/KuribohAile/projet_platerforme_mobile/wiki/Concept-de-l'application#cl%C3%A9mentine-lobservatrice-urbaine) est ravie de ce retour. Elle va pouvoir continuer d'en apprendre d'avantage sur son environnement et les espèces que le compose. 

# Fonctionnalité


***

## Prendre Photo

Cette fonctionnalité nous sert à prendre les photos qui seront ensuite ajoutés à la galerie, à la map et utilisés pour la reconnaissance d'image. Pour ce faire nous utilisons les bibliothèques : 
* firebase storage
* firebase firestore

Nous utilisons les fonctions :
* CameraScreen()
* uploadImage()
* insertUserPicture()

## Reconnaissance d'image

Cette fonctionnalité, implémentée grâce à l'API de Google, nous permet de reconnaître les espèces prises en photos et de renseigner l'utilisateur à leur sujet. Nous utilisons la bibliothèque : 
* mlkit

Nous utilisons les fonctions : 
* mlkit

## Lister les images de tous les utilisateurs

Cette fonctionnalité nous sert à recenser les photos prises par les utilisateurs pour en faire une sorte de catalogue consultable.
Nous utilisons les bibliothèques : 
* firebase storage
* firebase firestore
* Coil

Nous utilisons les fonctions : 
* HomeScreen()
* fetchImages()
* fetchUsers()

## Galerie Utilisateur

Cette fonctionnalité nous sert comme album où l'utilisateur pourra retrouver toutes les photos qu'il a pris au cours de ses escapades.
Nous utilisons les bibliothèques : 
* firebase storage
* firebase firestore
* Coil

Nous utilisons les fonctions : 
* GalleryScreen()
* fetchImages()

## Commenter une image

Cette fonctionnalité nous sert à commenter une image afin d'apporter des précisions ou un éclaircissement à propos d'une photo si jamais il y a un doute ou une erreur.
Nous utilisons la bibliothèque : 
* firebase firestore

Nous utilisons les fonctions : 
* DetailScreen()
* addComment()
* fetchComments()
* fetchUsers()
* PictureRecognitionBasedOnComments()

## Valider une image

Cette fonctionnalité permet à l'utilisateur d'avoir de la rétroaction de la part d'autres utilisateurs sur ce qu'il a pris en photo et ce qui a été reconnu.
Nous utilisons la bibliothèques : 
* firebase firestore

Nous utilisons les fonctions : 
* HomeScreen()
* incrementValidationField()

## S'inscrire

Cette fonctionnalité nous permet de créer un nouveau compte pour notre application.
Nous utilisons les bibliothèques : 
* firebase firestore
* firebase authentification

Nous utilisons les fonctions : 
* SignUpScreen()
* register()
* registerUserInfos()

## Se connecter

Cette fonctionnalité nous sert à se connecter sur l'application si l'on s'est précédemment inscrit.
Nous utilisons la bibliothèque : 
* firebase authentification

Nous utilisons les fonctions : 
* SignInScreen()
* login()

## Lister les images sur la Map

Cette fonctionnalité nous permet d'avoir des pins sur notre map à l'endroit où l'on prend une photo afin d'avoir la localisation des espèces rencontrées, si elles ont bougé ou si elles sont toujours là.
Nous utilisons les bibliothèques : 
* firebase firestore
* google maps
* navigation compose

Nous utilisons les fonctions : 
* MapViewScreen()
* fetchImages()


# Test d'utilisabilité

***

Dans le cadre d'un cours sur les tests d'utilisabilité, nous avons pu présenté et faire tester notre application (alors encore en état de prototype) pour connaître et prendre en compte leurs avis et ressentis.

Pour ce faire, nous avons utiliser le SUS (System Usability Scale) afin d'avoir le spectre de leur opinion en notant leur ressenti de 1 (pas du tout d'accord) à 5 (tout à fait d'accord).
Nous avons posé les question suivantes : 

> 1. Je voudrais utiliser ce système fréquemment
> 2. Ce système est inutilement complexe
> 3. Ce système est facile à utiliser
> 4. J’aurais besoin du soutien d’un technicien pour être capable d’utiliser ce système
> 5. Les différentes fonctionnalités de ce système sont bien intégrées
> 6. Il y a trop d’incohérences dans ce système
> 7. La plupart des gens apprendront à utiliser ce système très rapidement
> 8. Ce système est très lourd à utiliser
> 9. Je me suis senti très en confiance en utilisant ce système
> 10. J’ai eu besoin d’apprendre beaucoup de choses avant de pouvoir utiliser ce système

Nous avons aussi récolter leur mécontentement et leur idée d'amélioration afin de les comparer entre elles et ainsi savoir ce qu'il revient souvent.

Voici les résultats anonymisés : 

**Participant 1 :** 

SUS : 4 / 2 / 3 / 1 / 3 / 3 / 5 / 1 / 3 / 1

Remarques : Les descriptions des images ne sont pas claires, il faudrait peut-être bouger l'ordre des icones de l'application sur la barre en bas, il faudrait faire en sorte de rendre la page de profil modifiable et personnalisable.

**Participant 2 :**

SUS : 2 / 1 / 2 / 1 / 3 / 1 / 1 / 1 / 2 / 3

Remarques : Le mot de passe n'est pas caché lorsqu'on le rentre, la page d'accueil n'est pas très propre, avoir l'icône photo au milieu de la barre en bas est cool et rapide, il faudrait mettre un message plus explicite si jamais l'utilisateur rentre un mot de passe trop court lors de son inscription.

**Participant 3 : **

SUS : 1 / 1 / 3 / 1 / 5 / 1 / 2 / 2 / 2 / 2

Remarques : Il y a quelques soucis de connexion.

**Participant 4 : **

SUS : 4 / 2 / 4 / 1 / 2 / 2 / 4 / 3 / 3 / 1

Remarques :  Le mot de passe est visible lors de la connexion, il faudrait peut-être cachée la barre d’outil lors de la connexion/inscription.




