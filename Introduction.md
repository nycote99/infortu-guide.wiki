# Introduction

## Définitions et objectifs

Info-RTU est une application géomatique permettant de consulter sur une interface cartographique les projets planifiés dans l'emprise publique par différents partenaires (MTQ, Bell, Énergir, CSEM, Hydro-Québec, arrondissements, villes, etc.), de partager l'information sur les projets ainsi que de trouver les personnes ressource de chaque projet.

Le but d'Info-RTU est d'assurer une meilleure coordination des projets planifiés entre les différents partenaires afin de minimiser les situations conflictuelles.

## Les projets à inscrire

Il est de la responsabilité de la personne ressource d'inscrire tout projet nécessitant une excavation dans la voie publique (rues et trottoirs) ou occasionnant une entrave de plus d'une semaine ou tout autre projet jugé susceptible de causer une entrave majeure sur le réseau routier.

Exemples de projet à inscrire :

- Travaux de réfection routière (PRR);
- Construction et réhabilitation de conduite d'égout, d'aqueduc et de gaz;
- Reconstruction et réfection de puits d'accès;
- Modifications et additions au réseau souterrain municipal.

Exemples de projet à ne pas inscrire :

- Travaux de réfection ponctuelle, d'un à deux jours de travail;
- Dalles de trottoirs, sciage rotatif d'utilités;
- Réparations de nids de poule;
- Pose de poteau de Bell ou d'Hydro-Québec.

## Interface graphique

L'interface graphique d'Info-RTU vous permet d'accéder à toutes les fonctionnalités de l'application. Vous pouvez inscrire vos projets et les consulter ainsi que faire diverses recherches sur les projets inscrits.

> **Info :** Lorsque vous vous connectez, une fenêtre s'affiche indiquant les projets qui méritent votre attention car leur date de fin est atteinte ou approche. Vous pouvez les afficher. Les détails sont présentés dans la section [Accéder aux informations des projets](https://github.com/nycote99/infortu-guide/wiki/Acceder-aux-informations-des-projets).

L'interface graphique contient une barre latérale où des icônes vous permettent d'accéder aux outils et la carte dans laquelle s'affichent les projets.

![Interface graphique](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FOkssejiEK4wJX0nPmxIl%2Fclip002.png?alt=media&token=373c159d-be8e-4590-83d9-51ea8ad73a81)

### Couches

Le panneau ![couches](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2Fa2bgVQIkmgMA25XLiA08%2Fcouches.png?alt=media&token=ff99cf26-27bb-4b14-adb6-b2a004fb063b) **Couches** affiche une liste de toutes les couches de données de l'application organisées en groupes thématiques. Chaque groupe thématique s'affiche dans une fiche ou carton. Des cartes de base sont aussi disponibles comme fond de carte.

Le groupe **INFO-RTU** contient les couches **Demandes d'intervention** et **Projets**.

![Panneau couches](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2F9ACixfJ6Smg8Rf0BqGdK%2Fclip088.png?alt=media&token=75b0fc36-8cf9-40df-805d-5c4994cbde0b)

Pour afficher ou masquer un groupe de couches dans la carte, glissez le bouton de l'interrupteur ![interrupteur](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FhBHGeu7f5PGufJk6p8Oj%2Finterrupteur.png?alt=media&token=f5d2d5cf-9f93-4ae2-92f1-dcad12742e16) vers la droite ou vers la gauche.

Pour afficher ou masquer une couche sur la carte, cliquez sur l'icône ![afficher](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FywRKHFYo6glZJztRRynD%2Fafficher.png?alt=media&token=573b8918-71d3-4fb0-8c03-c9a7de4b6fbe) qui s'affiche lorsque vous passez le pointeur sur la couche.

Certaines couches s'affichent à l'intérieur d'un intervalle d'échelles donné. En effet, afficher des éléments cartographiques très abondants et petits à une petite échelle (lorsque la carte affiche un grand territoire avec peu de détail) peut rendre difficile la lecture de la carte.

Les couches qui ne s'affichent pas à cause de l'échelle présentent leur nom et symbole colorés en gris très pâle. Lorsque vous changez d'échelle, ces couleurs deviennent plus foncées indiquant que la couche s'affiche dans la carte si son affichage est activé.

Pour ouvrir ou fermer le carton d'un groupe de couches cliquez sur les icônes ![arrow-down](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2Fh6BMjiwQipZhjb4Pe18w%2Farrow-down.png?alt=media&token=02652a2c-1328-4b31-89c3-d95a0a1f6781) ou ![arrow-up](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2Fo5VPEtICBzW4XvntwHGh%2Farrow-up.png?alt=media&token=7100a5d8-38e5-472b-9824-b826d449398e).

#### La couche Projets

Cette couche contient les projets actuellement en exécution. Chaque projet est représenté par un objet composé par un ensemble de symboles associés à l'empreinte du projet sur le territoire ainsi que par le logotype du partenaire. Ce dernier est localisé dans le point d'implantation du projet. La section [Positionner le projet](https://github.com/nycote99/infortu-guide/wiki/Creer-un-nouveau-projet#positionner-le-projet) offre de détails sur ce sujet.

Cette couche affiche une thématique en fonction du type de projet. C'est-à-dire que différents types de projets ont une apparence spécifique. Pour afficher la légende de la thématique :

1. Cliquez sur le symbole de la couche Projets, situé à gauche du nom de la couche. Le panneau **Thématique(s)** s'affiche. Chaque type de projet est indiqué avec son symbole.

   ![Thématiques](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FRQvDlZdkuIpGXsw5goZk%2Fclip103.png?alt=media&token=bbb9baee-881f-4e1e-bc79-ce745de6a682)

2. Cliquez sur **Retour** pour retourner au panneau **Couches**.

La couche **Demandes d'intervention** contient des objets dont la symbologie représente les demandes d'intervention sur le territoire.

Vous trouverez les détails des fonctions associées aux couches dans le [Guide d’utilisation de JMap NG](https://docs-jmapserver-lima.k2geospatial.com/f/applications/guide-dutilisation-de-jmap-ng).

#### Cartes de base

Le carton **CARTE DE BASE** vous propose des couches dénommées cartes de base car elles offrent un contexte pour présenter les données des couches. Les cartes de base proviennent de serveurs cartographiques web tels que [Mapbox](https://www.mapbox.com/maps/) et [OpenStreetMap](https://www.openstreetmap.org/). Vous pouvez afficher une carte de base à la fois :

1. Cliquez sur la miniature de la carte de base qui vous intéresse pour la sélectionner. La carte s'affiche automatiquement. Le nom de la carte s'affiche dans l'entête du carton.

   ![Cartes de base](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FVXr7xvjq0BSWIDRkAoWd%2Fclip104.png?alt=media&token=ca48ec8a-83fb-4a11-812f-7cea6327df23)

### Recherches

Le panneau ![recherches](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2Fymi3MeIoMWCW37pCfLZG%2Frecherches.png?alt=media&token=a6a5f85c-f7ec-4752-a6d1-bb07e5a1fe0d) **Recherches** présente les requêtes que vous pouvez exécuter pour identifier les éléments qui correspondent à différents critères.

La section [Localiser un emplacement](https://github.com/nycote99/infortu-guide/wiki/Consulter-des-projets#localiser-un-emplacement) présente les requêtes disponibles pour vous aider à localiser un projet dans le territoire en fonction de différents critères.

### Info-RTU

Le panneau ![infortu](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FAVjhoJLxTp5jsvKRWRKZ%2Finfortu.png?alt=media&token=2c633700-0f8f-4efa-93bb-d938d18784a7) **Info-RTU** contient trois sections : ![filtres](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FhZNFWfUgBL94lh4DwKnM%2Ffiltre-gris.png?alt=media&token=50cf4af8-8b1a-424b-b383-036292bfacbc) **Filtres**, ![projets](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FC5kPh5h06YqiPINOVlqa%2Fprojet-gris.png?alt=media&token=62242da1-10a9-4bac-b5eb-276b9e8215a5) **Projets** et ![contacts](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FOhRtw6MHd9ciWrPv5DAy%2Fcontacts-gris.png?alt=media&token=384eca03-a862-45ef-b7c3-ebcd28018c06) **Contacts**.

La section **Filtres** présente les filtres disponibles pour visualiser seulement les projets qui vous intéressent en fonction de plusieurs critères. La section [Filtrer des projets](https://github.com/nycote99/infortu-guide/wiki/Filtrer-des-projets) détaille l'utilisation des filtres.

La section **Projets** présente les projets inscrits dans l'application. Lorsque vous appliquez un filtre, les projets qui correspondent aux critères du filtre s'affichent dans la carte et dans ce panneau. Les sections [Consulter des projets](https://github.com/nycote99/infortu-guide/wiki/Consulter-des-projets), [Créer un nouveau projet](https://github.com/nycote99/infortu-guide/wiki/Creer-un-nouveau-projet), [Modifier des projets](https://github.com/nycote99/infortu-guide/wiki/Modifier-des-projets), [Supprimer un projet](https://github.com/nycote99/infortu-guide/wiki/Supprimer-un-projet) et [Importer et exporter un ensemble de projets](https://github.com/nycote99/infortu-guide/wiki/Importer-et-exporter-un-ensemble-de-projets) détaillent les procédures pour travailler avec les différentes étapes du cycle de vie des projets.

La section **Contacts** permet d'identifier les contacts des partenaires en fonction d'un endroit du territoire. La section [Rechercher les contacts des partenaires](https://github.com/nycote99/infortu-guide/wiki/Rechercher-les-contacts-des-partenaires) offre les détails de cette fonction.

### Aide

L'aide ![aide](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FIXdZ7iCdSU0w3vBzhETE%2Faide.png?alt=media&token=b0d75a96-197e-4021-8ed2-84d4ad076760) contient les hyperliens au **Guide de l'usager d'Info-RTU**, au **Guide d'utilisation de JMap NG** ainsi qu'au **Manuel du développeur de JMap NG**.
