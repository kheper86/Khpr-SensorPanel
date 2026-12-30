KHPR SENSORPANEL 1.6
Auteur du projet : Kheper86

Installation
1. Extraire entièrement le ZIP dans un dossier de ton choix.
2. Ouvrir Khpr-SensorPanel.exe et accepter la demande administrateur Windows.
3. Si PawnIO n’est pas détecté ou si une version plus ancienne est identifiée,
   le panneau propose d’ouvrir son installateur.
   Accepter son installation si tu souhaites accéder aux capteurs matériels.
   Tu peux aussi faire un clic droit sur le panneau puis choisir
   « Installer / réparer PawnIO… ».
4. Après installation, fermer et rouvrir le panneau. Redémarrer Windows
   uniquement si l’installateur le demande.

Le dossier Capteurs contient LibreHardwareMonitor et son environnement .NET.
Il n’est pas nécessaire d’installer LibreHardwareMonitor ou .NET 10 séparément.
Garder les dossiers Capteurs et PawnIO à côté de l’exécutable.
Version Windows 64 bits.

Affichage
Le panneau montre le CPU, sa charge et sa fréquence, le GPU et sa charge,
la mémoire vidéo, la RAM, les températures CPU et GPU et les ventilateurs
CPU et GPU. Les cadrans de température passent du bleu à l’orange puis au rouge
selon les seuils réglés pour chaque processeur.
Faire glisser le panneau pour le déplacer. Le clic droit donne accès aux
seuils, à l’état des capteurs et aux autres commandes.

Thèmes et fond
Clic droit → Thème permet de choisir Bleu, Rouge ou Vert. Les couleurs des
températures restent liées aux seuils, quel que soit le thème.
Clic droit → Fond et transparence permet de choisir le fond du thème, un fond
transparent ou une image PNG, JPG ou GIF animé.
« Opacité et transparence… » règle l’opacité de toute la fenêtre et la visibilité
de l’image sur le fond du thème. Les choix sont enregistrés.
Avec un fond transparent, les mesures et le cadre restent visibles.
Pour déplacer le panneau, saisir le cadre ou une partie visible.

Disposition
Les mesures indisponibles sont masquées automatiquement. Une mesure valide
à zéro reste visible. En disposition d’origine, les éléments se resserrent.
Pour personnaliser, faire un clic droit puis « Modifier la disposition ».
Cliquer sur une mesure et la déplacer. Tirer sur un de ses quatre coins
pour changer sa taille. Le panneau s’agrandit au besoin.
Choisir « Terminer et enregistrer » par clic droit ou appuyer sur Échap
pour quitter ce mode et conserver la disposition.
« Réglages d’usine… » restaure la disposition, le thème bleu, le fond du thème,
l’opacité, les seuils et le premier plan, puis recentre le panneau.
La disposition d’usine place le ventilateur CPU avant la section GPU.
Les cadrans de température sont entièrement visibles et restent ronds
quand on les redimensionne.

Si une valeur indique N/D
Vérifier que PawnIO est installé et relancer le panneau en administrateur.
Le matériel et ses pilotes doivent exposer les capteurs. Certains ventilateurs
ne fournissent aucune vitesse au logiciel. Pour le GPU, une valeur en %
correspond à la commande du ventilateur, une valeur en RPM à sa vitesse.
Si le problème persiste, ouvrir « État des capteurs » par clic droit et
communiquer les informations affichées avec les modèles de carte mère et GPU.

Composants tiers
LibreHardwareMonitor 0.9.6, licence MPL 2.0 et licences tierces
Source et licences :
https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/tree/v0.9.6
https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/blob/v0.9.6/LICENSE
https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/blob/v0.9.6/THIRD-PARTY-NOTICES.txt

PawnIO 2.2, installateur fourni séparément et signé par namazso.eu
Site officiel https://pawnio.eu/
Sources et licence https://github.com/namazso/PawnIO
Publications https://github.com/namazso/PawnIO.Setup
Voir PawnIO/NOTICE.txt pour l’empreinte de l’installateur inclus.

Microsoft .NET
Les licences et notices sont dans Capteurs/dotnet.
