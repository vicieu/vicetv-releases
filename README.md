<div align="center">

<img src="docs/icon.png" width="96" alt="" />

# ViceTV

**Un lecteur IPTV pour Xtream Codes, pour Windows.**

TV en direct, guide TV, replay, films et séries. Tout se lit, même les MKV, HEVC et AC3/DTS.

### [⬇️ Télécharger la dernière version](https://github.com/vicieu/vicetv-releases/releases/latest)

</div>

---

## Installer ViceTV

1. Ouvre la [**page de la dernière version**](https://github.com/vicieu/vicetv-releases/releases/latest).
2. En bas, dans **Assets**, clique sur **`ViceTV-Setup-<version>.exe`**.
   Les autres fichiers (`.blockmap`, `latest.yml`) servent aux mises à jour automatiques : pas besoin de les télécharger.
3. Lance le fichier téléchargé. L'installation se fait toute seule en quelques secondes, **sans droits administrateur**.
   Un raccourci **ViceTV** apparaît sur le bureau et dans le menu Démarrer.

Configuration : Windows 10 ou 11, 64 bits.

### « Fichier peu téléchargé » ou « Windows a protégé votre ordinateur » ?

C'est normal : l'installateur n'est pas signé avec un certificat payant, alors Chrome et Windows se méfient par défaut.

- **Chrome** : dans la liste des téléchargements, clique sur **⋮** à côté du fichier, puis sur **Conserver**.
- **Windows SmartScreen** : clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.

## Premier lancement

Connecte ton abonnement **Xtream Codes** avec les trois informations données par ton fournisseur :

| Champ | Exemple |
|---|---|
| Serveur | `http://mon-serveur.com:8080` |
| Utilisateur | `monidentifiant` |
| Mot de passe | `monmotdepasse` |

Les identifiants restent sur ton PC, chiffrés par Windows. Le premier chargement des chaînes, films et séries prend quelques secondes.

## Mises à jour

Tu n'as rien à faire. ViceTV cherche une nouvelle version au lancement puis toutes les 4 h, la télécharge en arrière-plan et l'installe quand tu fermes l'appli.
Pour vérifier à la main : **Réglages → Application → Vérifier**.

## Raccourcis pendant la lecture

| Touche | Action |
|---|---|
| `Espace` | Lecture / pause |
| `←` `→` | Reculer / avancer de 10 s (`Maj` : 60 s) |
| `↑` `↓` | Chaîne précédente / suivante en direct, volume pour un film |
| `G` | Guide TV par-dessus la vidéo (double-clic sur un programme passé pour le revoir) |
| `L` | Liste des chaînes |
| `S` | Passer l'introduction ou le récap |
| `N` | Épisode suivant |
| `F` ou double-clic | Plein écran |
| `M` | Couper le son |
| `Échap` | Fermer le menu, quitter le plein écran puis le lecteur |

Dans l'appli : `Ctrl K` ou `/` pour chercher une chaîne, un film ou une série.

## Désinstaller

**Paramètres Windows → Applications → Applications installées → ViceTV → Désinstaller.**

---

ViceTV est **uniquement un lecteur**, comme VLC : il ne fournit aucune chaîne, aucune liste et aucun abonnement.
Tu es responsable du contenu que tu y ajoutes.
