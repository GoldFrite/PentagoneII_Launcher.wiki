L'**[AdminTool](http://minecraft-launcher.medianewsonline.com/)** est un site français développé exclusivement pour les Launchers étant développés par GoldFrite. Il est actuellement en phase Bêta. Il permet de gérer différents éléments du Launcher, tels que les News ou le ModPack que devra télécharger le Launcher.

## Présentation de l'AdminTool

Comme dit plus haut, l'AdminTool est destiné aux Launcher développés par GoldFrite.

Chaque administrateur de serveur Minecraft a donc accès gratuitement à ce site. Des premiers identifiants sont créés par GoldFrite. Ce compte est un compte _serveur_, c'est-à-dire qu'il est administrateur.

En effet, d'autres comptes (des comptes _standard_ pourront être créés par d'autres gérants du serveur Minecraft (développeurs, modérateurs, ...), qui se rallieront au compte serveur. Bien évidemment, quelques sécurités sont mises en place pour que n'importe qui ne puisse pas avoir accès à la gestion du Launcher :
* Premièrement, un mot de passe de 3 chiffres, communiqué à l'administrateur du serveur Minecraft, doit être entré pour que la requête se fasse ensuite vers le compte serveur ;
* Ensuite, le compte serveur doit accepter le compte standard ;
* Enfin, le compte serveur attribut les permissions necessaires au compte standard.

Le compte serveur est géré par l'administrateur du serveur Minecraft. Or, le compte serveur prend généralement le pseudo du serveur Minecraft (dans le cas présent, _Pentagone II_). L'administrateur du serveur Minecraft peut donc se créer un compte standard à son pseudo, et s'attribuer les permissions necessaires.

## L'AdminTool et les Launchers clonés

L'AdminTool est, au départ, réservé aux Clients commandant un Launcher sur [ce Discord](https://discord.gg/FePaQ7v).

Cependant, vous pouvez, en rejoignant ce même Discord, demander à obtenir un compte AdminTool. Pour cela, rendez-vous dans le 
<span style="background-color: #3E4372; color: red">[#🤕・support-launchers](https://discord.gg/YVB4k6HzAY)</span>. Il faudra des preuves que le Launcher clôné vous appartient bien, puis vous pourrez procéder comme plus haut.

## Fonctionnalités

Les fonctionnalités actuelles de l'AdminTool sont :
* **News JSON :** Gestion des News du Launcher (pour le moment : uniquement ajouter des News) ;
* **Updater :** Gestion du lien du ModPack que doit télécharger le Launcher ;
* **Bootstrap :** Pour les Clients gérant eux-mêmes leur Launcher, ils peuvent ici mettre à jour le lien de téléchargement de l'installateur du Launcher et la version du Launcher.

Les fonctionnalités à venir sont :
* **News JSON :** Pouvoir en plus modifier et supprimer des News ;
* **Design :** Pouvoir gérer une partie du style du Launcher (<u>ex :</u> fond d'écran)

Le compte serveur peut :
* Accepter ou refuser des comptes standards lors de la création de ces derniers ;
* Supprimer des comptes standards (après que ceux-ci aient déjà été acceptés) ;
* Gérer les permissions des comptes standards

## Tutoriels

L'AdminTool comprend aussi une page Tutoriels, qui aident à comprendre comment fonctionne l'AdminTool, et comment un Client peut gérer son Launcher lui-même (mises à jour, par ex).

## Etat du site

Les sources du site sont privées.
Le site est développé en HTML, CSS, JavaScript et PHP.
Le site ne comprend pas de certificat SSL.