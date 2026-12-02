# Blur – Reversed Maps (pack LAN)

> **Pas encore publié : aucun téléchargement n’est disponible pour le moment.**

*[English version: README.md](README.md)*

**23 circuits inversés** pour Blur (PC), jouables en LAN et en course perso, avec des IA qui connaissent les
nouvelles trajectoires.

- 23 circuits inversés : nom, vignette, minicartes, IA qui prennent les raccourcis (sauf le saut de LA River et le
  parking de Russian Hill). Ils sont dans la liste des courses perso.
- Une tuile **« Reversed Maps v1 »** dans le menu multijoueur LAN : une course par circuit inversé, avec power-ups.
- Course perso (LAN et écran partagé) : jusqu'à **19 IA** (20 voitures), difficulté montée d'un cran
  (Normal / Difficile / Hardcore), **IA avec des mods** quand l'option Mods est activée.
- Aussi en carrière : IA qui zigzaguent moins, et Shannon (dernier boss) plus coriace.

> **En ligne (AMAX) : désinstaller le pack d'abord.** Il modifie des fichiers que le jeu utilise aussi en ligne.

## Télécharger

Prendre `Blur_Reversed_Maps_vX.Y.zip` dans la **[dernière release](https://github.com/Ov3r-MAG1STR4L/blur-reversed-maps/releases/latest)**.
Ne le télécharger que depuis cette page. Les notes de la release donnent le SHA-256 du zip.

## Il faut

- Blur PC avec [AMAX](https://amax-emu.com) installé (dossier `amax` à côté de `Blur.exe`).
- Environ 150 Mo de libre (1,5 Go la première fois si vos paks ne sont pas encore extraits).
- En LAN : **tous les joueurs avec la même version du pack** (le « v1 » du nom de la tuile). Sinon il manque des
  circuits chez certains : plantage probable.

## Installer (pas à pas)

1. Fermer Blur.
2. Clic droit sur le zip téléchargé > **Propriétés** > cocher **Débloquer** (en bas) > OK.
   Sinon Windows affiche « Windows a protégé votre ordinateur » au lancement (alors : *Informations
   complémentaires* > *Exécuter quand même*).
3. Trouver le dossier de Blur : clic droit sur le raccourci de Blur > *Ouvrir l'emplacement du fichier*.
   En général `C:\Program Files (x86)\Activision\Blur(TM)`.
4. Décompresser le dossier `Blur_Reversed_Maps` **dans** ce dossier, à côté de `Blur.exe` :
   `...\Blur(TM)\Blur_Reversed_Maps\Install.bat`
5. Double-cliquer sur `Install.bat`. Si la fenêtre dit que Windows interdit d'écrire :
   clic droit sur `Install.bat` > **Exécuter en tant qu'administrateur**.
6. Attendre la ligne verte « Pack 1.0 installé », puis appuyer sur une touche.
7. Lancer Blur comme d'habitude (avec AMAX) : *Multijoueur > LAN*, tuile « Reversed Maps v1 ».

La première installation extrait `cache\gamedata.pak` et `cache\root.pak` s'ils sont encore actifs (quelques minutes,
une seule fois) et les renomme en `.off` : le jeu ignore les fichiers remplacés tant que leur pak est là.

## Mettre à jour

1. Double-cliquer sur `Check for updates.bat` : il dit quelle version est installée et s'il en existe une plus
   récente. Il ne télécharge rien : il propose seulement d'ouvrir cette page. `Install.bat` le dit aussi à la fin.
2. Télécharger le nouveau zip, fermer Blur.
3. Supprimer l'ancien dossier `Blur_Reversed_Maps`, décompresser le nouveau à la même place.
4. Lancer `Install.bat` : il remet le jeu d'origine puis installe la nouvelle version, tout seul.

Ne jamais supprimer `Blur_Reversed_Maps_backup` (à côté de `Blur.exe`) tant que le pack est installé : c'est la
copie de vos fichiers d'origine.

## Désinstaller

`Uninstall.bat` (en administrateur si besoin) : chaque fichier remplacé est remis, chaque fichier ajouté est retiré,
le jeu redevient comme avant, et les paks mis de côté sont renommés comme à l'origine (les fichiers extraits restent,
le jeu les ignore). Ensuite le dossier `Blur_Reversed_Maps` peut être supprimé.

## Problèmes

| Problème | Solution |
|---|---|
| La fenêtre se ferme aussitôt | Ancienne version de test : prendre celle de la page des releases. |
| « Blur.exe introuvable » | Le dossier n'est pas au bon endroit (étape 4). |
| « AMAX n'est pas installé » | Installer [AMAX](https://amax-emu.com) d'abord. |
| « Windows interdit d'écrire » | Clic droit sur le `.bat` > *Exécuter en tant qu'administrateur*. |
| Alerte antivirus | Un zip neuf qui contient des scripts peut être signalé à tort (verdict `!ml` = supposition automatique). Les `.bat` et `install.ps1` sont du texte lisible avant de lancer ; `amax\dlls\aimods.dll` est la seule partie compilée. |
| Plantage en course perso | Mettre `Preset=off` dans `amax\dlls\aimods.txt` (dossier de Blur) : IA sans mods. Tous les joueurs pareil. |

## Pour aller plus loin

- **Fichiers touchés** : `gamedata\xt` (`multiplayer.bin`, `amax.bin`, `air.bin`, `finalracebook.bin`,
  `loc\*.loc`), `gamedata\events\*.csv`, `gamedata\levels\<ville>\` (`actorpack.xt` et les `.aid` des circuits
  inversés), `ui\data` (`ui_frontend.bpr`, minicartes `.ipf`), `amax\plugins\ai19`, `amax\dlls\aimods.*`. Une ligne
  `require("ai19.ai19")` est ajoutée à `amax\plugins\plugins.lua` (votre liste de plugins est gardée).
- **Sauvegarde** : `Blur_Reversed_Maps_backup\` = fichiers d'origine remplacés (même arborescence), `added.txt` =
  fichiers ajoutés, `version.txt` = version installée.
- **Autres mods** (Blur Map Builder…) qui modifient les mêmes fichiers : désinstaller ce pack *avant* de les
  utiliser, puis le réinstaller. Sinon la désinstallation remettrait les anciens fichiers par-dessus ceux de l'autre
  mod.
- **Mods des IA** (`amax\dlls\aimods.txt`) : `Preset=player` (par défaut), `md` (les choix de Md) ou `off`.
  `aimods.dll` applique en mémoire le patch « IA avec mods » de Md : `Blur.exe` n'est pas modifié.
- **Vérifier le zip** : `Get-FileHash .\Blur_Reversed_Maps_v1.0.zip` dans PowerShell, comparer aux notes de la
  release.
- **Versions** : `X.Y`, où `X` est la version des données du jeu affichée sur la tuile (tous les joueurs LAN doivent
  avoir le même `X`) et `Y` une correction de l'installateur seulement.

## Crédits

- Patch « IA avec mods » : **Md** (MDPRO, Blur Map Builder), licence MIT (`files\amax\dlls\LICENSE_aimods.txt` dans
  le zip).
- Merci à l'équipe AMAX qui fait vivre Blur en ligne.

## Sans lien officiel

Création de fans, sans lien avec Activision ni Bizarre Creations. Blur est une marque de ses propriétaires.
