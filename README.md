# Titan IPTV pour LG webOS

Version d’essai **0.1.1** conçue pour webOS TV 6.x. Lecteur indépendant, sans abonnement ni playlist intégrés. Ce dépôt distribue le paquet d’essai et son catalogue Homebrew Channel.

## Mise à jour vers la version 0.1.1

Si Titan est déjà installé, ouvrez **Homebrew Channel → Titan IPTV → Update**. Vérifiez la version **0.1.1** avant de choisir **Launch**. Si la version précédente reste affichée, fermez Homebrew Channel et rouvrez-le quelques minutes plus tard. Conservez le dépôt existant.

Cette version corrige un cas où une taille d’écran indisponible au démarrage rendait le menu invisible. Le lecteur vidéo démarre uniquement à la demande. L’accueil fonctionne sans connexion au fournisseur.

Si Titan reste bloqué, attendez dix secondes et notez le dernier élément visible avant de relancer. Il peut s’agir du logo Titan, du repère **W1**, **W2** ou **W3**, ou d’un écran entièrement noir. Si **Relancer** apparaît, appuyez sur **OK**.

## Installation avec Homebrew Channel déjà présent

1. Sur la TV, ouvrez **Homebrew Channel → Settings → Repositories → Add repository**.
2. Saisissez l’adresse complète du catalogue ci-dessous, puis validez.
3. Revenez à la liste des applications. Sélectionnez **Titan IPTV → Install**, puis **Launch**. Si la liste ne s’actualise pas, fermez et rouvrez Homebrew Channel.

```text
https://raw.githubusercontent.com/oxmaka/titan-lg/main/apps.json
```

[Paquet IPK de la version 0.1.1](https://github.com/oxmaka/titan-lg/releases/download/v0.1.1/fr.oxmaka.titaniptv_0.1.1_all.ipk)

## Premier essai

- Sur l’accueil, **Tester ma TV** lance une vidéo de huit secondes avec mouvement et deux notes, sans saisir d’identifiants. Utilisez OK pour mettre en pause ou reprendre, puis Retour pour revenir à l’accueil.
- Dans **Test TV**, vérifiez que le service du catalogue est disponible. La lecture de la vidéo locale ne vérifie pas la compatibilité des flux du fournisseur.
- Pour charger vos propres contenus, sélectionnez **Code IRON TV MAX**, **Xtream Codes** ou **Playlist M3U**. Pour le code, vérifiez l’adresse de votre serveur avant de confirmer l’activation. Les flux, le guide et le replay dépendent du fournisseur et des formats compatibles avec la TV.
- Utilisez les flèches et OK pour naviguer. En direct, utilisez les touches de changement de chaîne ou les commandes du lecteur.

## Limites de l’essai

Le catalogue, les accès et les favoris sont conservés pour la session en cours. L’identifiant d’installation utilisé avec la connexion par code reste sur la TV. Le fournisseur peut associer le compte à la TV. Les échanges HTTP circulent en clair. N’utilisez que des sources de confiance et ne partagez ni code, ni URL privée, ni identifiants dans un rapport de test.

Les essais automatisés sur PC utilisent un catalogue fictif et simulent le service webOS. La validation sur téléviseur et sur les flux réels reste à effectuer.

## Vérification du paquet

L’empreinte SHA-256 du paquet est également renseignée dans le catalogue.

```text
17923e82b161cef9c0d3edaad7e1f359c0690089aa5a84b93bc87a9e01e5626e
```
