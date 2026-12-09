Le système de réservation de salles de réunion (MRBS) est une application web permettant de réserver des salles ou d’autres ressources.

### Fonctionnalités

- Options web simples à utiliser et interface intuitive
- Réservations récurrentes flexibles
- Système empêchant la saisie d’entrées conflictuelles
- Option de création de rapports
- Affichage au choix : JOUR / SEMAINE / MOIS
- Plusieurs niveaux d’autorisation (lecture seule, utilisateur, administrateur)
- Prise en charge des réservations par heure ou par période – idéal pour une utilisation dans les établissements scolaires
- Les administrateurs de salles peuvent être informés des réservations par e-mail
- Prise en charge de plusieurs langues (traduit en catalan, tchèque, chinois, danois, néerlandais, finnois, français, allemand, grec, italien, japonais, coréen, norvégien, portugais, slovène, espagnol, suédois et turc)
- Stable et utilisé par de nombreuses organisations

Ce pack intègre MRBS à l'authentification unique (SSO) de YunoHost (vous êtes automatiquement connecté via YunoHost) et au protocole LDAP (la liste des utilisateurs est récupérée depuis YunoHost). Les droits d'administrateur sont également configurés en tant qu'autorisation dans YunoHost.
Si vous souhaitez modifier les paramètres, vous pouvez copier-coller et modifier des lignes des fichiers [systemdefaults.inc.php](https://github.com/meeting-room-booking-system/mrbs-code/blob/main/web/systemdefaults.inc.php) et [areadefaults.inc.php] (https://github.com/meeting-room-booking-system/mrbs-code/blob/main/web/areadefaults.inc.php) dans `/var/www/mrbs/web/config.inc.php`. Ces fichiers contiennent de nombreux commentaires expliquant les paramètres.
