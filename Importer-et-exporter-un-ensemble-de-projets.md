# Importer et exporter un ensemble de projets

Certaines fonctionnalités permettent de charger et d'exporter massivement des données : importation à partir d'un fichier Excel et exportation en format Shapefile.

---

## Importer un ensemble de projets à partir d'un fichier Excel

Cette fonction permet aux utilisateurs ayant la permission d'importer des projets dans Info-RTU à partir d'un fichier Excel (versions .xls et .xlsx).

La fonction est accessible à partir du panneau **Projets** des outils **Info-RTU**.

![Panneau importation](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2F8sM1HjNiLVxRCedeZODH%2Fclip089.png?alt=media&token=e26bba0f-f8c6-44a0-94ad-e42e8c8c8bdc)

### Étapes d'importation

1. Cliquez sur l'icône **Importation de projets à partir d'un fichier Excel** ![Chargement](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FnFu3BxOvVICIfwl2YPFH%2Fchargement-projets.png?alt=media&token=4d418f8d-71dc-43aa-9fcb-b48533b0b93e). Une fenêtre s'ouvre pour sélectionner le fichier Excel.

2. Sélectionnez le fichier Excel. La fenêtre d'importation s'ouvre automatiquement avec le nombre de lignes valides.

   - Si le format correspond au format Info-RTU, tous les champs sont remplis automatiquement.
   - Sinon, saisissez tous les champs obligatoires (marqués d'un \*).

3. Associez les colonnes du fichier aux attributs des projets.

   ![Correspondance colonnes](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2Fozj5sXsq9K8rbSYr6JZC%2Fclip090.png?alt=media&token=e35d6724-0796-43d8-9964-40177ec914e3)

4. Cliquez sur **CHARGER**. Un message indique les projets importés et les erreurs rencontrées.

5. Cliquez **OK** pour fermer. Les projets importés s'affichent dans le panneau et la carte.

### Traitement automatique

Info-RTU effectue les étapes suivantes automatiquement :

- Vérifier les permissions de l'utilisateur
- Valider les attributs descriptifs et remplir les champs vides avec des valeurs par défaut
- Valider que la localisation réfère à la géobase existante (si la localisation est introuvable, le projet n'est pas importé)
- Placer le logotype au centre de tous les endroits du projet
- Sauvegarder un fichier **Rapport.xls** contenant les projets rejetés (réutilisable pour réimportation)

### Structure du fichier Excel

Le fichier peut contenir les noms des champs en français ou en anglais. Les données **Statut**, **Type** et **Phase** doivent obligatoirement être en français.

| Français | Anglais | Requis | Format |
|----------|---------|:------:|--------|
| Numéro de référence | Reference number | * | Max 15 caractères |
| Partenaire | Partner | * | |
| Nom du projet | Project name | * | Max 109 caractères |
| Date de début | Start date | * | yyyy-MM-dd |
| Date de fin | End date | * | yyyy-MM-dd |
| Date de saisie | Data entry | | yyyy-MM-dd |
| Juridiction | Jurisdiction | | Max 200 caractères |
| **Statut** | **Status** | * | En français uniquement |
| **Type** | **Type** | * | En français uniquement |
| **Phase** | **Phase** | * | En français uniquement |
| Rue | Street | | |
| De | From | | |
| À | To | | |
| Description | Description | | Max 750 caractères |
| Conflit | Conflicts | | Max 4000 caractères |
| Géométrie geojson | Geometries geojson | | Chaque objet dans un tableau |
| Géométrie texts | Geometries texts | | Chaque texte entre guillemets dans un tableau |

> Si vous entrez une valeur pour **Géométrie geojson**, vous devez aussi entrer une valeur pour **Géométrie texte**.

![Exemple structure Excel](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FwFUX76CZrZhqDi7QoCWC%2Fclip107.png?alt=media&token=c213f6c2-bd07-40e3-a64c-1eb43134e2a5)

---

## Exporter des projets en format Shapefile

Les utilisateurs peuvent exporter les projets affichés en format Shapefile pour les traiter avec d'autres logiciels SIG.

### Étapes d'exportation

1. Cliquez sur l'icône **Exporter les projets en format Shapefile** ![Download](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2Fs5MWVXzYGS0JhzGAS3z1%2Fdownload.png?alt=media&token=308869e0-682b-46aa-9026-340e68c78be8). Un dossier est téléchargé automatiquement sur votre poste.

Ce dossier contient les fichiers composant le Shapefile avec trois couches possibles :
- Une couche de **points** pour le positionnement des logotypes des projets
- Une couche de **lignes** pour le positionnement des tronçons des projets
- Une couche de **points** pour le positionnement des intersections des projets

> Les caractères du Shapefile sont encodés selon la norme **ISO 8859-1**. Sélectionnez cette option pour afficher correctement les données dans votre logiciel SIG.

![Exportation Shapefile](https://2073262506-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FpMtw9IOGZx2EEZQlp4AS%2Fuploads%2FZcTnDUQ25ayNoilRhWT6%2Fclip101.png?alt=media&token=f284bb2b-84a3-4971-873d-f7c9c680c9b7)
