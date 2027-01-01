# Installer Ouispr sur votre Mac

Ouispr écrit ce que vous dites : maintenez la touche **Fn**, parlez, relâchez. Votre voix reste sur votre Mac.

**Il vous faut** : un Mac avec une puce Apple (M1 ou plus récent), macOS 14 ou plus récent, environ 1 Go libre et
Internet pour la première dictée. Pour vérifier : menu  › À propos de ce Mac.

## Installer

Page officielle, la seule à utiliser : <https://github.com/Naosou-3355/ouispr-official/releases/latest>

1. Sur cette page, téléchargez **Ouispr.dmg**, puis ouvrez-le.
2. Glissez **Ouispr** sur le dossier **Applications**.
3. Ouvrez le dossier Applications, puis Ouispr.
4. macOS bloque la première ouverture : Ouispr n'est pas vérifié par Apple, c'est normal pour une app partagée en
   famille. Fermez ce message (jamais « Placer dans la corbeille »), puis :
   - **macOS 15 ou plus récent** : Réglages Système › Confidentialité et sécurité, tout en bas › **Ouvrir quand même**,
     puis le mot de passe d'un compte administrateur du Mac. Le bouton reste affiché environ une heure après l'essai d'ouverture.
   - **macOS 14** : dans Applications, clic droit sur Ouispr › **Ouvrir** › **Ouvrir**.
5. Laissez-vous guider : Ouispr demande le micro, vous fait essayer, puis ouvre les réglages au bon endroit pour marcher
   dans vos autres apps. Vous pouvez répondre à voix haute.
6. À la fin, Ouispr propose de supprimer le fichier téléchargé. Sinon, éjectez le disque « Ouispr » et mettez-le à la corbeille.

N'ouvrez que le fichier venu de la page officielle. Ne désactivez jamais la sécurité de votre Mac et ne tapez aucune
commande dans le Terminal : Ouispr n'en a pas besoin. Si quelqu'un vous le demande, ce n'est pas nous.

Ouispr vous propose de télécharger son modèle de reconnaissance (environ 630 Mo) : comptez quelques minutes, une seule fois.

## Mettre à jour

Quand une nouvelle version existe, la fenêtre d'Ouispr s'ouvre une fois, au lancement. L'annonce reste ensuite dans cette
fenêtre et dans le menu (icône en haut de l'écran). Ouispr ne télécharge et n'installe rien tout seul.

1. Cliquez sur **Télécharger** dans la fenêtre d'Ouispr : la page des versions s'ouvre.
2. Téléchargez **Ouispr.dmg**.
3. **Quittez Ouispr** : clic droit sur son icône en haut de l'écran › Quitter Ouispr.
4. Ouvrez le fichier, glissez Ouispr sur Applications, puis choisissez **Remplacer** (pas « Garder les deux »).
5. Ouvrez Ouispr. Si macOS le bloque, refaites l'étape 4 de l'installation.

Vos réglages, votre historique et le modèle sont conservés.

## Vie privée

- Votre voix est transcrite sur votre Mac.
- Version bêta : un journal garde les étapes et les durées de la prise en main et des premières dictées, jamais ce que vous
  dites. Il reste sur votre Mac. Pour nous l'envoyer : Dépannage › Outils › **Journal de la bêta**.
- Une fois par jour, Ouispr demande à GitHub le numéro de la dernière version. GitHub voit alors l'adresse Internet de
  votre Mac, comme tout site visité, jamais vos dictées. Pour l'arrêter : Réglages d'Ouispr › Général ›
  **Signaler les nouvelles versions**.
- Si vous choisissez vous-même l'amélioration par Gemini, le texte dicté est envoyé à Google. Ce n'est pas activé au départ.

## En cas de souci

| Problème | Solution |
| --- | --- |
| « Ouvrir quand même » n'apparaît pas | Essayez d'abord d'ouvrir Ouispr, puis revenez dans Réglages Système |
| Le Finder dit qu'Ouispr est utilisé | Quittez Ouispr, puis recommencez |
| « Deux copies d'Ouispr sur ce Mac » | Cliquez sur **Montrer**, quittez Ouispr, mettez l'ancienne copie à la corbeille |
| « Ouispr est ouvert depuis le fichier téléchargé » | Quittez Ouispr, glissez-le dans Applications, ouvrez-le depuis ce dossier |
| Fn ne fait rien après une mise à jour | Fenêtre d'Ouispr : suivez l'autorisation demandée, puis relancez. Si Ouispr est déjà coché : Réglages Système › Confidentialité et sécurité › Surveillance de l'entrée, puis « Contrôle de l'appareil et accès aux données » (« Accessibilité » avant macOS 27) : dans chacune, retirez Ouispr avec **–**, rajoutez-le avec **+**, relancez |

## Désinstaller

Quittez Ouispr et mettez-le à la corbeille. Pour effacer aussi l'historique et le modèle : dans le Finder, menu Aller ›
Aller au dossier… › `~/Library/Application Support/Ouispr`, puis mettez ce dossier à la corbeille. Si vous aviez
enregistré une clé Gemini, effacez-la d'abord dans les réglages d'Ouispr.
