# Titan IPTV pour LG webOS

Version d’essai **0.1.6** conçue pour webOS TV 6.x. Lecteur indépendant, sans abonnement ni playlist intégrés. Ce dépôt distribue le paquet d’essai et son catalogue Homebrew Channel.

## Mise à jour vers la version 0.1.6

Si Titan est déjà installé, ouvrez **Homebrew Channel → Titan IPTV → Update**. Vérifiez la version **0.1.6** avant de choisir **Launch**. Si la version précédente reste affichée, fermez Homebrew Channel et rouvrez-le quelques minutes plus tard. Conservez le dépôt existant.

### Correction de l’association sur webOS 6

La version 0.1.6 corrige un échec de connexion sécurisée à Titan Manager avant l’affichage du code à 10 chiffres. Mettez Titan à jour sans le désinstaller. Fermez complètement Titan, rouvrez-le et choisissez **Sources → Titan Manager → Associer cet appareil**.

Si un problème persiste, sélectionnez **Réessayer** directement dans la fenêtre. Si le code a expiré, choisissez **Nouveau code**. Pour signaler une panne, indiquez seulement la ligne de diagnostic qui contient **TM-**. Ne partagez aucun code numérique, lien personnel ou identifiant.

### Recevoir une playlist avec Titan Manager

Cette fonction est facultative. Vous pouvez continuer à utiliser les formulaires habituels et LG ThinQ.

1. Sur la TV, ouvrez **Sources → Titan Manager → Associer cet appareil**. Le code à 10 chiffres reste valable cinq minutes.
2. Sur un appareil de confiance, ouvrez votre panel privé Titan Manager. Choisissez **Associer une TV**, donnez un nom à la TV et saisissez le code. Gardez votre clé privée sur votre appareil de gestion.
3. Vérifiez que les 6 chiffres sont identiques sur les deux écrans avant de confirmer l’association sur la TV.
4. Dans le panel, sélectionnez cette TV et envoyez une playlist. Dans Titan, laissez l’application ouverte, hors lecture. Pour la recevoir immédiatement, utilisez **Sources → Titan Manager → Vérifier les demandes**.
5. Contrôlez le nom et le fournisseur avant de choisir **Accepter**, **Refuser** ou **Plus tard**. Le panel peut aussi proposer de modifier, actualiser ou retirer ses propres playlists. Validez chaque demande sur la TV.

Les commandes et les comptes rendus sont chiffrés entre le panel et la TV. Seules les listes reçues par cette association sont gérables à distance. **Dissocier cette TV** conserve les playlists et leurs favoris sur la TV. Ne communiquez vos codes d’association à personne.

### Retrouver la bibliothèque

Après une mise à jour depuis la version 0.1.4 ou 0.1.5, la playlist locale et ses favoris restent disponibles si les données de l’application ont été conservées. Les versions antérieures à la 0.1.4 nécessitent un nouvel import.

Si vous avez reçu une playlist, ouvrez **Sources → Choisir une playlist** pour passer d’une bibliothèque à l’autre. Chaque liste garde son catalogue et ses favoris. Une saisie manuelle remplace uniquement la playlist locale.

Attendez la fin de l’enregistrement avant de quitter. À la prochaine ouverture, Titan charge la dernière bibliothèque utilisée sans télécharger à nouveau le catalogue. Dans **Sources**, utilisez **Actualiser la playlist** pour récupérer les nouveautés ou **Oublier la playlist** pour effacer les accès, le catalogue et les favoris de la liste active.

La sauvegarde est chiffrée localement. Toute personne pouvant ouvrir Titan sur cette TV peut utiliser la playlist. En cas d’espace insuffisant, Titan signale que la playlist est disponible uniquement pour cette session. Une mise à jour du système, une réinstallation ou un effacement des données locales peuvent nécessiter un nouvel import. Conservez vos accès en lieu sûr.

### Changer de chaîne

Titan réutilise le lecteur vidéo, regroupe les pressions très rapprochées et attend le début de la lecture avant de demander le programme en cours. La vitesse d’ouverture d’une chaîne dépend aussi du réseau et du fournisseur.

Pendant le direct, **↑** passe à la chaîne suivante et **↓** à la précédente. Le zapping suit la liste sélectionnée et revient au début après la dernière chaîne. Titan reconnaît également **CH+** et **CH−** si le téléviseur les lui transmet. [LG précise que webOS peut réserver ces touches](https://forum.webostv.developer.lge.com/t/cannot-press-channel-up-down-to-trigger-an-event/18008).

### Coller les accès depuis un téléphone

1. Connectez la TV et le téléphone au même réseau Wi-Fi. [Associez le téléviseur dans LG ThinQ](https://www.lg.com/us/support/help-library/lg-tv-how-to-set-up-the-lg-thinq-app-on-your-lg-smart-tv-CT10000018-20152745625356) et ouvrez sa télécommande.
2. Sur la TV, ouvrez **Titan IPTV → Sources → Depuis mon téléphone**. Sélectionnez le champ de saisie pour faire apparaître le clavier webOS. Si le clavier du téléphone ne s’ouvre pas, sélectionnez de nouveau le champ avec le pointeur et vérifiez que la télécommande ThinQ est active.
3. Dans le clavier du téléphone, collez votre **code numérique**, votre **lien M3U complet** ou vos **accès Xtream**. Pour une saisie sur une ligne, séparez les trois valeurs Xtream par un espace, par exemple **https://tv.example:8080 identifiant mot-de-passe**. Si une valeur contient un espace, séparez les champs par une barre verticale, par exemple **https://tv.example:8080 | identifiant | mot de passe**.
4. Sur la TV, vérifiez le format reconnu. Pour un code, vérifiez aussi le serveur. Sélectionnez **Se connecter**. Pour renoncer, choisissez **Annuler**.

Vous pouvez également coller le bloc Xtream complet dans le même champ. Exemple fictif avec les trois libellés, dans l’ordre de votre choix.

    username: exemple
    password: mot-de-passe-de-test
    URL: https://tv.example:8080

Vérifiez que **Accès Xtream reconnus** apparaît avant de confirmer. Les libellés restent lisibles par Titan même si le clavier supprime les sauts de ligne.

La saisie est masquée dans Titan. Elle peut rester visible sur le téléphone ou dans son presse-papiers. Utilisez uniquement des appareils de confiance. La disponibilité du clavier mobile dépend de LG ThinQ et du téléviseur. Les formulaires habituels restent disponibles.

### Test image et son

Dans **Tester ma TV**, Titan lit les pistes vidéo et audio en mémoire. Si la TV refuse cette méthode, Titan essaie automatiquement le fichier MP4 local. Ces deux essais fonctionnent sans connexion au fournisseur.

Si la vidéo ne démarre pas, notez les deux codes de **Diagnostic TV**. Ils indiquent ce qui s’est produit lors de chaque essai. Vous pouvez quand même ajouter une playlist et vérifier la lecture de vos propres contenus.

### Diagnostic au démarrage

Si Titan reste bloqué, attendez dix secondes et notez le dernier élément visible avant de relancer. Il peut s’agir du logo Titan, du repère **W1**, **W2** ou **W3**, ou d’un écran entièrement noir. Si **Relancer** apparaît, appuyez sur **OK**.

## Installation avec Homebrew Channel déjà présent

1. Sur la TV, ouvrez **Homebrew Channel → Settings → Repositories → Add repository**.
2. Saisissez l’adresse complète du catalogue ci-dessous, puis validez.
3. Revenez à la liste des applications. Sélectionnez **Titan IPTV → Install**, puis **Launch**. Si la liste ne s’actualise pas, fermez et rouvrez Homebrew Channel.

```text
https://raw.githubusercontent.com/oxmaka/titan-lg/main/apps.json
```

[Paquet IPK de la version 0.1.6](https://github.com/oxmaka/titan-lg/releases/download/v0.1.6/fr.oxmaka.titaniptv_0.1.6_all.ipk)

## Premier essai

- Sur l’accueil, **Tester ma TV** lance une vidéo de huit secondes avec mouvement et deux notes, sans saisir d’identifiants. Utilisez OK pour mettre en pause ou reprendre, puis Retour pour revenir à l’accueil.
- Dans **Test TV**, vérifiez que le service du catalogue est disponible. La lecture de la vidéo locale ne vérifie pas la compatibilité des flux du fournisseur.
- Pour charger vos propres contenus, sélectionnez **Code IRON TV MAX**, **Xtream Codes** ou **Playlist M3U**. Pour le code, vérifiez l’adresse de votre serveur avant de confirmer l’activation. Les flux, le guide et le replay dépendent du fournisseur et des formats compatibles avec la TV.
- Utilisez les flèches et OK pour naviguer. En direct, utilisez les flèches haut et bas ou les commandes du lecteur.

## Limites de l’essai

Lors de la connexion par code, Titan transmet l’identifiant d’installation au service d’activation. Le fournisseur peut associer le compte à la TV. Les échanges HTTP circulent en clair. N’utilisez que des sources de confiance et ne partagez ni code, ni URL privée, ni identifiants dans un rapport de test.

Les essais automatisés sur PC utilisent un catalogue fictif et simulent le service webOS. La création et la suppression d’un code temporaire ont aussi été testées avec le service extrait du paquet, sous Node.js 8.12.0, sur le vrai panel. La validation sur téléviseur reste à effectuer.

## Vérification du paquet

L’empreinte SHA-256 du paquet est également renseignée dans le catalogue.

```text
5e509cb72e73e143371a1ecc937a2eb4604a2cc17868cf2dc5980b99107102d9
```
