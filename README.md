# Débit Perf

Calcul du débit d'une perfusion (gouttes/min ou ml/h) avec une goutte animée au bon rythme
pour régler la molette. Deux versions :

- App Android (un seul APK) : sur la Galaxy Watch, interface ronde (`src/fr/debitperf/DripView.java`) ;
  sur le téléphone, interface téléphone (`web/index.html`, embarquée dans l'APK, hors ligne).
- Version web installable (iPhone et Android) : dossier `web/` (page, manifeste, service worker, icônes).
  En ligne sur https://morauxpaul-jpg.github.io/Debit-perf/ (D majuscule obligatoire) (publiée par `.github/workflows/pages.yml`).
  Sur iPhone : ouvrir l'adresse dans Safari → Partager → « Sur l'écran d'accueil ».

## Formules
- volume = poche + ajouts
- ml/h = volume (ml) × 60 / durée (min)
- gouttes/min = ml/h × gouttes par ml / 60
- Perfuseur : 20 gouttes/ml (standard), 60 (micro-goutte), 15 (transfusion), 10.

## Tests du calcul
```
mkdir -p /tmp/ct && javac -encoding UTF-8 -d /tmp/ct src/fr/debitperf/Calc.java test/CalcTest.java && java -cp /tmp/ct CalcTest
```

## Compiler l'APK
Il faut un JDK 17+ et, depuis dl.google.com, build-tools 35.0.1 et platform android-34.
```
./build.sh <dossier SDK Android>
```
La clé de signature `debitperf.keystore` n'est **pas** dans ce dépôt (fichier secret). Gardez-la à part :
sans elle, une mise à jour ne peut pas s'installer par-dessus la version existante.

## Installer sur le téléphone (Android)
Le même APK s'installe sur le téléphone : ouvrir `DebitPerf.apk` depuis les téléchargements,
autoriser « Installer des applis inconnues » pour l'appli qui l'ouvre (Fichiers ou Chrome), puis Installer.

## Installer sur la montre (Galaxy Watch, sans PC)
L'app Claude n'est pas nécessaire sur la montre : Débit Perf est une app à part.
1. Montre : Paramètres → À propos de la montre → Informations sur le logiciel → toucher 5 fois « Version du logiciel ».
2. Montre : Paramètres → Options de développement → activer « Débogage ADB » puis « Débogage sans fil »,
   puis « Associer un nouvel appareil » : la montre affiche une adresse (ex. 192.168.1.20:37000) et un code à 6 chiffres.
3. Téléphone (même Wi-Fi) : installer l'app « Bugjaeger » depuis le Play Store, choisir l'association par code,
   saisir l'adresse et le code (le code expire vite), puis se connecter et installer `DebitPerf.apk`.
Avec un PC : `adb pair <ip:port> <code>`, `adb connect <ip:port>`, `adb install DebitPerf.apk`.
