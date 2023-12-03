Lisez ceci dans d'autres langues : [English](https://github.com/Anarios/return-youtube-dislike/wiki/Troubleshooting-Guide), [Tiếng Việt](https://github.com/Anarios/return-youtube-dislike/wiki/Hướng-dẫn-Khắc-phục-Sự-cố)

**Contenu**

- [Extension](#extension)
  - [Contrôles de base](#contrôles-de-base)
  - [Vérifier le statut de l'API](#vérifier-le-statut-de-lapi)
  - [Installer les certificats](#installer-les-certificats)
  - [Vérifier les journaux dans la console](#vérifier-les-journaux-dans-la-console)
    - [Dans les navigateurs basés sur Chromium](#dans-les-navigateurs-basés-sur-chromium)
    - [Dans les navigateurs basés sur Firefox](#dans-les-navigateurs-basés-sur-firefox)
  - [Vérifier les extensions conflictuelles](#vérifier-les-extensions-conflictuelles)
  - [Conflits connus](#conflits-connus)
- [Application iOS](#application-ios)
- [Vanced](#vanced)
- [Contact dans le serveur Discord](#contact-dans-le-serveur-discord)
- [Liens utiles](#liens-utiles)

<br>

## Extension

(pour Windows et Macs)

### Contrôles de base

1. Assurez-vous que vous avez installé la dernière version de l'extension. ([Cliquez ici pour vérifier](https://chrome.google.com/webstore/detail/return-youtube-dislike/gebbhagfogifgggkldgodflihgfeippi))
2. Fermez tous les onglets et redémarrez votre navigateur.
3. Réinstallez l'extension.
4. [Vérifier le statut de l'API]
5. [Vérifier service worker] (uniquement pour les navigateurs basés sur chrome)
6. [Si vous êtes sous Windows 7, lisez ceci](#installer-les-certificats)

<br>

### Vérifier le statut de l'API

Si les vérifications de base n'ont rien résolu

[Voyez si vous obtenez une réponse à ce lien (cliquez ici).](https://returnyoutubedislikeapi.com/votes?videoId=QOFEgexls14)

- Si vous **ne voyez pas quelque chose comme** ceci, alors **l'API est en panne** et **tout va bien de votre côté**.
  `{"id":"QOFEgexls14","dateCreated":"2021-12-28T02:53:20.995329Z","likes":2968,"dislikes":204,"rating":4.725047080979285,"viewCount":29157,"deleted":false}`
- Si vous voyez des réponses mais pas dans le format ci-dessus (avec des likes et des dislikes), il est probable que votre limites de requêtes à été atteinte. Cette mesure permet de limité les attaques de robots et le vandalisme des bases de données. Les contre-mesures dépendent de l'IP (son hachage - qui n'est jamais stocké dans une mémoire non volatile). Si de nombreuses personnes accèdent au serveur à partir de la même IP (comme dans le cas du Wi-Fi public/institutionnel), il est possible que l'IP soit limitée. Dans ce cas, il n'y a aucun moyen pour nous de vous différencier d'un bot/attaquant.

**Si vous voyez "Erreur de certificat" et [si vous êtes sur Windows 7 (ou antérieur) lisez ceci](#install-certificates)**

<br><br>

### Installer les certificats

**S'applique uniquement à Windows 7 (et antérieur)**

et seulement pour [les navigateurs basés sur Chromium][1]

- [Navigateurs basés sur Chromium][1] ne disposent pas de leur propre gestionnaire de certificats.
- Ils utilisent le gestionnaire de certificats de Windows.
- Microsoft a officiellement abandonné la prise en charge de Windows 7

Pour cela, vous devez installer les derniers certificats.

Vous pouvez suivre ce guide :

[Fix error NET::ERR CERT DATE INVALID - Your connection is not private - Windows 7 - 2021](https://youtu.be/JYZLxP2Z8G4)

Si vous ne voulez pas installer le certificat depuis Google drive

- Voici le lien officiel vers le certificat [**x1.i.lencr.org**](http://x1.i.lencr.org/).
- **Vous devrez fermer tous les onglets** avant de télécharger ce certificat.

**L'empreinte du certificat réel est `cabd2a79a1076a31f21d253635cb039d4329a5e8`**

**Pour vous assurer que vous avez installé le bon certificat, vous devriez envisager de vérifier si les empreintes correspondent.** Pour ce faire, vous pouvez suivre ce guide : [Comment vérifier l'empreinte d'un certificat](https://knowledge.digicert.com/solution/SO9840.html)

<br>

### Vérifier les journaux dans la console

#### [Dans les navigateurs basés sur Chromium][1]

1. Dans les outils du développeur, allez dans [le panneau `console`](https://developer.chrome.com/docs/devtools/open/#console).
   - Pour Windows, appuyez sur `Ctrl` + `Shift` + `J` en même temps
   - Pour Mac, appuyez sur `Cmd` + `Option` + `J` en même temps
2. Trouvez la case `filter` dans la fenêtre qui vient d'apparaître.
3. Taper `Return`.
4. [Vérifier le statut de l'API](#vérifier-le-statut-de-lapi) et voyez si vous obtenez des réponses similaires.
5. Si vous voyez des erreurs en rouge [merci de nous contacter][4] et les signaler sur notre [serveur discord][3]

<!-- En cas de besoin
   - Pour Android, voir cet article (en anglais) : [Remote debug Android devices](https://developer.chrome.com/docs/devtools/remote-debugging/) -->

<br>

#### [Dans les navigateurs basés sur Firefox][2]

1. Ouvrir la console du navigateur
   - Pour la disposition standard du clavier, appuyez sur `Ctrl` + `Shift` + `K` en même temps
   - Pour la disposition du clavier Mac, appuyez sur `Cmd` + `Option` + `K` en même temps
   - Pour Android, consultez cet article (en anglais) : [Remotely debugging Firefox <36 for Android](https://developer.mozilla.org/en-US/docs/Tools/Remote_Debugging/Firefox_for_Android)
2. Trouvez la case `Filtrer` dans la fenêtre qui vient d'apparaître.
3. Taper `Return`.
4. Si vous voyez des erreurs en rouge [merci de nous contacter][4] et les signaler sur notre [serveur discord][3]

<br>

### Vérifier les extensions conflictuelles

Certaines extensions axées sur la confidentialité et/ou la sécurité, telles que les bloqueurs de publicités ou de scripts, ainsi que les plugins de personnalisation de YouTube, peuvent empêcher l'extension de fonctionner correctement. 
Essayez de désactiver toutes les autres extensions et testez si l'extension fonctionne.
Si c'est le cas, trouvez la ou les extensions qui empêchent RYD de fonctionner correctement et reconfigurez-les de manière à ce qu'elles n'interfèrent plus.

<br>

### Conflits connus

> ### scriptSafe
> 
> **Solution:** Faire confiance à `returnyoutubedislikeapi.com` manuellement
>
> ![rust returnyoutubedislikeapi.com manually](https://cdn.discordapp.com/attachments/821116437720334397/929814357708247060/unknown.png)

<br>

> ### uMatrix
>
> **Solution:** Autoriser XHR pour `returnyoutubedislikeapi.com` manuellement
>
> ![Allow XHR for `returnyoutubedislikeapi.com` manually](https://media.discordapp.net/attachments/821116437720334397/929813724238336141/unknown.png)

<br>

> ### uBlock Origin (mode utilisateur avancé)
>
> **Problème :** Le compte de dislikes de YouTube montre DÉSACTIVÉ PAR LE CRÉATEUR au lieu du nombre réel. Cela est dû au fait que l'accès à l'API RYD est bloqué par uBlock Origin, mais _**seulement**_ en mode utilisateur avancé avec le filtrage dynamique des URL activé (similaire à uMatrix).
>
> **Solution :** Excluez les requêtes réseau pour `returnyoutubedislikeapi.com` du filtrage dynamique avec _noop_. Soit par l'intermédiaire de l'interface utilisateur du journal de uBlock Origin, soit en ajoutant `behind-the-scene returnyoutubedislikeapi.com * noop` à votre liste _Mes règles_.
>
> ![fix_RYD_conflict_in_uBlock_Origin](https://user-images.githubusercontent.com/23041682/156930513-a36cc874-fc5a-4994-8695-b9fa404611de.png)

<br>

<br>

## Application iOS

Prochainement. Veuillez faire preuve de patience.

<br>

<br>

## Vanced
<!-- Vanced -->
Si vous avez un problème, veuillez consulter nos liens ci-dessous.
1. [Vanced - Guide de dépannage (en anglais)](https://vanced.notion.site/vanced/17fe35c2ed654afaab7d0e544f1b805e?v=e8649f4155574e35b5c8d8097bbf5c3f)
2. [Vanced - FAQ (en anglais)](https://vanced.notion.site/vanced/f280fa39e4dd4285aeb2d175465903cc?v=92f52aafdf634222b71c68cd7dddbf22)
3. [Vanced - Dépannage (À utiliser si vous ne pouvez pas trouver les problèmes dans le guide de dépannage | en anglais)](https://telegra.ph/Troubleshooting-for-vanced-03-19)
4. [Vanced - FAQ (À utiliser si vous ne pouvez pas trouver les questions dans FAQ | en anglais)](https://telegra.ph/Vanced-FAQ-08-31)

Si vous ne voyez pas votre problème ci-dessus, veuillez rejoindre notre serveur.
1. [Contacter l'équipe Vanced - Discord][5]
2. [Contacter l'équipe Vanced - Telegram](https://t.me/joinchat/nF8JXiQur9A5OGZk)

**YouTube est la propriété de Google LLC.**

**Vanced n'est en aucun cas affilié à Google/YouTube.**

<br><br>

## Contact dans le serveur Discord

**Seulement si rien de ce qui a été mentionné ci-dessus ne vous a aidé et que vous avez toujours un problème.**

[Lien vers le serveur Discord (anglophone/russophone) : https://discord.gg/mYnESY4Md5][3]

0. Rejoignez le serveur discord si ce n'est pas déjà fait.
1. Aller sur le canal #Bugs-and-problems
2. Là, décrivez bien (en anglais) :
   - votre problème
   - ce que vous avez essayé et ce qui n'a pas fonctionné
   - les résultats des étapes du dépannage

<!-- {
  "update_frequency" : "low"
} -->

<br>

<br>

## Liens utiles

[Liste des navigateurs basés sur Chromium][1]

[Liste des navigateurs basés sur Firefox][2]

[Serveur Discord de Return-YouTube-Dislike (anglophone/russophone)][3]

[Serveur Discord de YouTube Vanced][5]

<!-- liens -->

[1]: https://fr.wikipedia.org/wiki/Chromium#Autres_navigateurs_fond%C3%A9s_sur_Chromium

[2]: https://en.wikipedia.org/wiki/Category:Web_browsers_based_on_Firefox

[3]: https://discord.gg/mYnESY4Md5

[4]: #contact-dans-le-serveur-discord

[5]: https://discord.gg/vanced