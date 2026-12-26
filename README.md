# Applications pour LG webOS

Dans Homebrew Channel, le [catalogue de Titan IPTV](https://raw.githubusercontent.com/oxmaka/titan-lg/main/apps.json) propose deux applications indépendantes. Si ce catalogue est déjà configuré, actualisez la liste ou relancez Homebrew Channel.

## Ox Stream 1.1.0 pour LG

Dans **Homebrew Channel → Ox Stream**, choisissez **Update**, puis **Launch**. Les favoris et l’historique de la version 1.0.0 sont conservés.

**TV sans M3U** — Ouvrez **TV** pour charger le catalogue d’[Elahmad](https://www.elahmad.ru/tv/mobile-live-stream/?id=arabic). La rubrique France présente en premier France 24 en français quand elle est disponible. Les autres rubriques viennent du menu du site. Vavoo reste indisponible. L’import M3U reste facultatif.

- Depuis la première chaîne, appuyez sur **↑**, puis **OK** pour ouvrir **Pays et rubriques**. Utilisez **← →** depuis la liste pour passer directement à la rubrique voisine.
- Choisissez une chaîne avec **OK**. Utilisez **↑ ↓** pour zapper et **← →** pour changer de lecteur lorsqu’il en existe plusieurs. **OK** ouvre les options et **Retour** revient à la liste.

**Films et séries** — Sur webOS 6, Ox Stream privilégie VixSrc pour éviter l’erreur 81876 de Frembed. La nouvelle intégration transmet l’origine de la page et demande le français en priorité. La piste disponible dépend du lecteur. Sur un épisode, appuyez sur **→** pour choisir le lecteur. Pendant la lecture, **Retour** permet d’en changer.

[Notice et paquet d’essai](https://github.com/oxmaka/titan-lg/releases/tag/oxstream-v1.1.0)

## Titan IPTV 0.1.7 pour LG

Ouvrez **Homebrew Channel → Titan IPTV → Update** dans le catalogue habituel. Gardez le dépôt existant et conservez l’ancienne installation. Si nécessaire, fermez puis relancez Homebrew Channel après quelques minutes. Vérifiez la version **0.1.7** avant de choisir **Launch**.

[IPK de mise à jour](https://github.com/oxmaka/titan-lg/releases/download/v0.1.7/fr.oxmaka.titaniptv_0.1.7_all.ipk) · [Catalogue](https://raw.githubusercontent.com/oxmaka/titan-lg/main/apps.json)

Depuis le menu latéral, ouvrez **Votre espace**. Ajoutez un titre directement sur sa fiche. En lecture locale, **CC +** permet de rechercher ou d’ouvrir des sous-titres par lien HTTPS. **REC** lance une courte capture du direct après confirmation.

La capture expérimentale sur LG s’arrête à 115 secondes ou environ 32 Mio, selon la première limite atteinte. Elle requiert un flux MPEG-TS direct, sans redirection. Elle est enregistrée dans le stockage local de l’application, sous réserve d’espace disponible. Utilisez **Votre espace → Enregistrements** pour la retrouver ou la supprimer. La lecture du fichier capturé reste à vérifier sur votre modèle.

## Ce que vous pouvez essayer

- **Pour vous** s’appuie sur les favoris, les lectures et la liste personnelle. La sélection privilégie les genres ou catégories que vous consultez. En l’absence d’historique, elle présente les ajouts récents. Les calculs se font sur l’appareil.
- **À regarder plus tard** permet de conserver films et séries indépendamment des favoris.
- **Calendrier des séries** affiche les dates de diffusion connues. Dans une fiche série, choisissez **Suivre sur TVmaze**, vérifiez le titre avant envoi et sélectionnez la bonne série. Le titre saisi puis le numéro de série TVmaze servent à interroger ce service. Aucun identifiant de playlist n’est nécessaire. Suivi limité à 12 séries.
- **Nouveaux épisodes** regroupe les diffusions survenues depuis le dernier relevé. Une alerte s’affiche dans le lecteur à la prochaine actualisation. Actualisez le calendrier à la demande. Vous ne recevrez pas de notification système avec l’application fermée. Une diffusion annoncée ne garantit pas la disponibilité chez votre fournisseur. Données de [TVmaze](https://www.tvmaze.com/api), sous [licence CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/), dates adaptées à l’heure locale.
- **Générique automatique** mémorise le début et la fin en secondes sur la fiche d’une série. Exemple pour un générique de 10 à 55 secondes, saisissez 10 puis 55. Ce passage sera sauté pendant la lecture locale des épisodes compatibles. Si les génériques changent de place, modifiez le repère ou désactivez-le. Le lecteur ne réalise pas d’analyse visuelle de la vidéo.
- **Masquer les doublons** conserve la première version d’un même titre de même type et année dans le catalogue affiché. Des flux différents ou des homonymes peuvent être regroupés. **Restaurer les doublons** les réaffiche. Aucune suppression chez le fournisseur.
- **Sous-titres externes** accepte des fichiers SRT et WebVTT UTF-8. Utilisez un lien HTTPS direct ou une recherche par titre dans votre propre catalogue JSON. Le fichier du catalogue est téléchargé et la recherche s’effectue localement. Utilisez uniquement des sources de confiance et des sous-titres que vous êtes autorisé à employer. Aucun annuaire payant ni identifiant tiers n’est intégré.
- **Enregistrements** concerne les directs MPEG-TS accessibles en clair pour lesquels vous avez explicitement le droit d’enregistrer. Une deuxième connexion peut être utilisée. Confirmez avant la capture, gardez l’application ouverte et assurez-vous d’avoir suffisamment d’espace libre. Les flux HLS, les flux protégés et l’enregistrement programmé ne sont pas pris en charge. La lecture dépend des codecs de l’appareil.
- **Langue** permet de choisir français, anglais ou espagnol pour la navigation et les principales commandes. Certains écrans, dialogues et diagnostics restent en français. Le lecteur ne traduit pas les contenus des fournisseurs.

### Format du catalogue de sous-titres

Dans **Votre espace → Catalogue de sous-titres**, indiquez l’adresse HTTPS d’un fichier suivant ce modèle. Les liens ci-dessous sont fictifs. Chaque entrée associe un titre, une langue et un lien direct vers un fichier.

~~~json
[
  { "title": "Voyage S01E01", "lang": "fr", "url": "https://example.test/voyage-fr.vtt" },
  { "title": "Voyage S01E01", "lang": "es", "url": "https://example.test/voyage-es.srt" }
]
~~~

### Retour de test

Indiquez le modèle, la version du système, celle de l’application et les étapes pour reproduire le problème. Ne publiez aucun mot de passe, code d’accès, URL de playlist, sauvegarde ou capture contenant ces informations.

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

[Paquet IPK de la version 0.1.7](https://github.com/oxmaka/titan-lg/releases/download/v0.1.7/fr.oxmaka.titaniptv_0.1.7_all.ipk)

## Premier essai

- Sur l’accueil, **Tester ma TV** lance une vidéo de huit secondes avec mouvement et deux notes, sans saisir d’identifiants. Utilisez OK pour mettre en pause ou reprendre, puis Retour pour revenir à l’accueil.
- Dans **Test TV**, vérifiez que le service du catalogue est disponible. La lecture de la vidéo locale ne vérifie pas la compatibilité des flux du fournisseur.
- Pour charger vos propres contenus, sélectionnez **Code IRON TV MAX**, **Xtream Codes** ou **Playlist M3U**. Pour le code, vérifiez l’adresse de votre serveur avant de confirmer l’activation. Les flux, le guide et le replay dépendent du fournisseur et des formats compatibles avec la TV.
- Utilisez les flèches et OK pour naviguer. En direct, utilisez les flèches haut et bas ou les commandes du lecteur.

## Limites de l’essai

Lors de la connexion par code, Titan transmet l’identifiant d’installation au service d’activation. Le fournisseur peut associer le compte à la TV. Les échanges HTTP circulent en clair. N’utilisez que des sources de confiance et ne partagez ni code, ni URL privée, ni identifiants dans un rapport de test.

Les essais de cette version sur PC utilisent des données fictives. Les téléviseurs physiques restent à valider.


## Vérification du paquet

SHA-256

~~~text
0b7dff6e2e294ffb0be98c061c893145f899e20e63fa3f5acf93267795eca7a6
~~~
