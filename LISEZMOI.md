# Carte scolaire – IEF Oussouye (Android)

## 1. Obtenir l'APK (gratuit, sans installer de logiciel)
1. Créez un compte sur https://github.com puis un dépôt **privé** (« New repository »).
2. Décompressez le zip sur votre ordinateur.
3. Dans le dépôt : « Add file » > « Upload files », glissez tout le **contenu** du dossier, puis « Commit changes ».
4. Vérifiez que le fichier `.github/workflows/apk.yml` est présent (les dossiers commençant par un point sont parfois ignorés).
   Sinon : « Add file » > « Create new file », tapez ce nom exact et collez le contenu du fichier.
5. Onglet **Actions** > « Construire APK » : attendez la coche verte (sinon, lancez « Run workflow »).
6. Ouvrez l'exécution et téléchargez **CarteScolaire-APK** : il contient `app-debug.apk`.
7. Copiez l'APK sur le téléphone, ouvrez-le et autorisez l'installation depuis cette source.

## 2. Activer la synchronisation (une seule fois)
1. Créez un Google Sheet vide, puis « Extensions » > « Apps Script ».
2. Remplacez le code par celui de `serveur/Code.gs`.
3. Remplacez `CHANGEZ-MOI` par un code secret long, puis enregistrez.
4. « Déployer » > « Nouveau déploiement » > type **Application Web** ;
   « Exécuter en tant que » : **Moi** ; « Qui a accès » : **Tout le monde**. Autorisez l'accès.
5. Copiez l'adresse qui se termine par `/exec`.
6. Sur chaque téléphone : bouton **Synchronisation**, collez l'adresse et le code secret.

La synchronisation se fait à l'ouverture, au retour du réseau, après chaque modification et toutes les minutes.
Toute personne ayant l'adresse ET le code peut lire et modifier la liste.

## Reprendre les données du PC
Dans la version PC : « Sauvegarder les données ». Envoyez le fichier au téléphone, puis « Restaurer une sauvegarde ».
Faites-le sur UN seul téléphone, après avoir activé la synchronisation.
Une restauration ne supprime pas de fiches sur les autres appareils.

## À savoir
- Sans Internet, la liste et les modifications fonctionnent ; le fond satellite peut ne pas s'afficher.
- Si deux personnes modifient la même fiche, la modification la plus récente l'emporte (réglez bien l'heure des téléphones).
- La version PC (.exe) ne se synchronise pas.
- `app/cle.keystore` signe l'application : conservez-le pour les mises à jour et gardez le dépôt privé.
