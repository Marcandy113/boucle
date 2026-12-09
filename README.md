# Boucle

Application web de marche : elle crée une boucle selon un nombre de pas ou de kilomètres, puis suit la marche au GPS.

## Ce que fait l'app

- Objectif en pas ou en kilomètres, converti avec la longueur de pas (réglable, ou calculée depuis la taille).
- Départ par défaut sur la position du téléphone, ou choisi par adresse ou sur la carte.
- Arrivée identique au départ par défaut. On peut la changer : l'app calcule alors un trajet de la longueur voulue entre les deux points.
- Plusieurs propositions par objectif, direction au choix.
- Mes lieux : maison, travail, salle de sport et lieux libres, affichés sur la carte et proposés en premier pour le départ et l'arrivée. Un lieu peut servir de départ par défaut.
- Tracé à la main : chaque point touché sur la carte est relié par un vrai chemin à pied, avec le nombre de pas ajouté affiché aussitôt. Retour au départ par défaut, ou arrivée sur le dernier point.
- Distance, pas estimés, durée, dénivelé et profil d'altitude pour chaque parcours.
- Suivi GPS pendant la marche : distance, pas, durée, allure, distance restante, alerte hors parcours.
- Historique (semaine, mois, 7 derniers jours), parcours gardés, export GPX, sauvegarde et restauration des données.

## Mettre l'app en ligne avec GitHub Pages

1. Crée un compte gratuit sur github.com.
2. Crée un dépôt public nommé `boucle`.
3. Dans le dépôt, choisis « Add file », puis « Upload files », et envoie tous les fichiers de ce dossier.
4. Dans « Settings », puis « Pages », choisis « Deploy from a branch », la branche `main` et le dossier `/ (root)`, puis enregistre.
5. Une à deux minutes plus tard, l'app est disponible à l'adresse `https://ton-pseudo.github.io/boucle/`.

Sur iPhone, ouvre cette adresse dans Safari, autorise la localisation, puis touche Partager et « Sur l'écran d'accueil ».

## Services gratuits utilisés

- Fonds de carte : CARTO (plan), OpenStreetMap, OpenTopoMap (relief).
- Itinéraires à pied : serveurs FOSSGIS (OSRM, avec Valhalla en secours). Leur règle impose au plus une requête par seconde ; l'app la respecte.
- Recherche d'adresses : Photon (Komoot), avec Nominatim en secours.
- Altitudes : Open-Meteo.

Aucun compte, aucune clé d'API. Les données restent dans le navigateur du téléphone.

## Fond de carte Google (facultatif)

L'app peut afficher Google Maps (plan ou satellite) avec ta propre clé. Dans Réglages, colle-la dans « Clé Google Maps ». Elle reste dans le navigateur du téléphone : elle n'est jamais écrite dans ce dépôt ni dans les sauvegardes exportées.

Deux façons d'obtenir une clé :

- Clé de démonstration Google, sans carte bancaire, prévue pour les essais et limitée chaque jour : https://mapsplatform.google.com/maps-demo-key/
- Clé standard, avec un compte de facturation (carte bancaire) : dans la console Google Cloud, active « Maps JavaScript API », crée une clé, puis limite-la au site `https://marcandy113.github.io/*` et à l'API Maps JavaScript.

L'affichage passe par l'API Maps JavaScript officielle et le module Leaflet GoogleMutant. Les itinéraires restent calculés par les serveurs gratuits FOSSGIS.

## Limites connues

- Sur iPhone, un site web ne reçoit plus le GPS quand l'écran est verrouillé : l'app garde l'écran allumé pendant la marche.
- Le nombre de pas est estimé à partir de la distance et de la longueur de pas : un site web n'a pas accès au podomètre de l'iPhone.
