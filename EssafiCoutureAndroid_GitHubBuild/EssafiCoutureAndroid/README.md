# Essafi Couture – Application Android

Ce projet Android Studio emballe le site Essafi Couture dans une application Android via WebView. Le fichier web original est conservé dans `app/src/main/assets/index.html`.

## Ouvrir et compiler
1. Installer Android Studio (version récente) et le JDK requis.
2. Ouvrir le dossier `EssafiCoutureAndroid` dans Android Studio.
3. Laisser Gradle synchroniser le projet et installer Android SDK Platform 35 si demandé.
4. Pour tester : choisir un téléphone Android ou un émulateur, puis cliquer sur **Run**.
5. Pour générer l'APK : **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

L'APK de débogage sera normalement généré dans `app/build/outputs/apk/debug/app-debug.apk`.

## Fonctionnalités prises en charge
- Site HTML/CSS/JavaScript embarqué dans l'application.
- JavaScript et stockage local activés (localStorage/DOM storage).
- Sélection d'images depuis le téléphone pour les photos de profil, produits et demandes personnalisées.
- Liens `tel:`, `mailto:` et autres schémas ouverts avec l'application Android correspondante.
- Navigation retour Android dans l'historique de la page.

## À savoir
- Cette version est un emballage Android du site existant, pas une réécriture native de toutes les pages.
- Les données enregistrées en stockage local restent sur l'appareil. Pour partager les comptes, commandes et rôles entre plusieurs téléphones, il faut configurer le backend/base de données du site.
- Les polices et ressources distantes nécessitent une connexion Internet.
- Vérifier le compte administrateur et remplacer tout mot de passe par défaut avant une mise en production.

## Mise à jour visuelle
- Direction artistique plus premium : ivoire chaud, brun espresso et champagne.
- Effets de profondeur 3D sur les cartes produits, les visuels et le showroom, avec animations réduites si le système préfère moins de mouvement.
- Les 8 modèles de démonstration du catalogue possèdent maintenant une photo de référence réelle (chargée en ligne).
- Les photos du catalogue sont des images d'inspiration provenant de sites tiers, pas des photos garanties des créations de l'atelier Essafi. Avant publication commerciale, utiliser les photos de vos propres créations ou des images dont vous détenez les droits.

## Générer l'APK sans installer Android Studio (GitHub Actions)
1. Crée un dépôt GitHub vide et envoie **le contenu** de ce dossier `EssafiCoutureAndroid` (y compris le dossier caché `.github`) à la racine du dépôt.
2. Ouvre l'onglet **Actions** du dépôt. Si GitHub demande d'autoriser les workflows, accepte.
3. Le workflow `Build Essafi Couture APK` démarre automatiquement après le push. Tu peux aussi le lancer avec **Run workflow**.
4. Quand le workflow affiche une coche verte, ouvre son exécution et télécharge l'artefact `Essafi-Couture-debug-apk`.
5. Décompresse l'artefact sur ton téléphone et ouvre `app-debug.apk` pour installer l'application.

L'APK produit est une version **debug** pour test, pas une version signée destinée à une publication sur Play Store. Le workflow compile le projet sur les serveurs GitHub ; aucun APK n'est créé tant que le workflow n'a pas été exécuté.
