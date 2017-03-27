## Installer Mindbook
* [Comment récupérer le code de Mindbook?](#recupererCode)

## Utiliser Mindbook

* [J'ai un message "unable to get access to your webcam."](#erreurWebcamHttp)
* [J'obtiens le message "La session est suspendue ou terminée" en tant qu'invité.](#erreurRecupDoc)
* [J'obtiens le message "La session est suspendue ou terminée" en tant qu'animateur.](#erreurRecupDocAnim)

## Extension Chrome Mindbook

* [La qualité de la vidéo est médiocre.](#qualiteVideoNulle)

---

### Installer Mindbook

<h4><a name="recupererCode">Comment récupérer le code de Mindbook?</a></h4>
Il y a deux possibilités pour récupérer les fichiers de Mindbook: 
 * Cloner le projet : 

Vous aurez besoin de [Git](https://git-scm.com) pour cloner le projet. Après l'installation de Git suivez les instructions suivantes : 

 1. Ouvrez Git Bash.
 2. Changez le dossier courant vers le dossier où vous voulez cloner le projet.
 3. Entrez `Git Clone https://github.com/Pockito/Mindbook.git` dans Git Bash et appuyez sur Entrer.

 * Télécharger le projet : 

 Sur la page d'accueil du projet Mindbook, cliquez sur "Clone or Download", puis sur "Download ZIP"

<img src="https://github.com/Pockito/Uniview/raw/master/wiki/FAQ/clone_download_popup.jpg" width="265px" height=148px" />

---

### Utiliser Mindbook

<h4><a name="erreurWebcamHttp">J'ai un message "unable to get access to your webcam"</a></h4>

Il semble que vous avez installé Mindbook sur un serveur HTTP.
Pour fonctionner correctement, vous devez installer Mindbook sur un serveur qui supporte le protocole HTTPS.

<h4><a name="erreurRecupDoc">J'obtiens un message "La session est suspendue ou terminée." en tant qu'invité.</a></h4>

Ce message d'erreur apparaît lorsque que Mindbook ne parvient pas à récupérer le partage d'écran du professeur.
Trois cas sont possibles : 

* Le professeur n'a pas démarré le partage d'écran.
* Le professeur a terminé la session.
* Le professeur rencontre un problème de partage d’écran.

<h4><a name="erreurRecupDocAnim">J'obtiens un message "La session est suspendue ou terminée." en tant que professeur.</a></h4>

Ce message d'erreur apparaît lorsque que Mindbook ne parvient pas à récupérer votre partage d'écran.
Deux cas sont possibles : 

* Vous n'avez pas installé l'extension Chrome Mindbook.
* Vous n'avez pas démarré le partage d'écran.
* Vous rencontrez un problème sur votre réseau.

---

### Extension Chrome Mindbook

<h4><a name="qualiteVideoNulle">La qualité de la vidéo est médiocre.</a></h4>

Si la qualité vidéo est médiocre, vous pouvez demander au professeur de l'améliorer. 

En tant que professeur, rendez-vous dans les paramètres de l'extension pour augmenter la résolution ainsi que la bande passante du flux vidéo.