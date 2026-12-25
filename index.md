---
title: Politique de confidentialité de Drum Scores
lang: fr
---

# Politique de confidentialité de Drum Scores

*Dernière mise à jour : 25 décembre 2026.* · [English version](en/) · [Assistance](assistance/)

Drum Scores est une app pour écrire et écouter des partitions de batterie. Elle est conçue pour fonctionner
sans compte et ne collecte rien sans votre accord explicite.

## En bref

- Pas de compte à créer, pas de publicité, pas de suivi, aucun outil d'analyse tiers.
- Vos partitions restent sur votre appareil et dans **votre** iCloud, dont la synchronisation est
  activée par défaut et se coupe dans les réglages de l'app.
- Cette version ne propose aucun achat.
- Rien n'est envoyé au développeur sans un geste de votre part : seuls un signalement d'erreur de reconnaissance ou, dans les versions d'essai, vos essais du parcours guidé, envoyés par vous, lui parviennent. Vous pouvez choisir que ces essais partent ensuite automatiquement ; c'est éteint au départ.

## Vos partitions

Les partitions, leurs versions et vos réglages sont enregistrés sur votre appareil. Si iCloud est
disponible, vos partitions se synchronisent par défaut dans votre espace iCloud privé, géré par
Apple, pour être retrouvées sur vos autres appareils. Vous pouvez couper cette synchronisation dans
les réglages de l'app. Les versions gardées et l'historique des modifications restent sur
l'appareil. Le développeur n'a pas accès à vos partitions.

Si l'appareil passe à un autre compte iCloud, rien n'est envoyé à ce compte et rien n'en est reçu
tant que vous n'avez pas choisi quoi faire de vos partitions.

## Votre écriture

La reconnaissance de l'écriture se fait sur l'appareil, avec le même réglage pour tous : l'app
n'apprend rien de votre écriture et n'en garde pas de collection. Les traits de ce que vous venez
d'écrire restent en mémoire, le temps de pouvoir signaler une erreur ; fermer la partition ou l'app les
oublie. Les traits que l'app n'a pas su lire sont enregistrés avec votre partition.

**Signaler une erreur de reconnaissance.** Depuis le menu d'une note écrite à la main, vous pouvez
envoyer un signalement au développeur. Rien ne part avant que vous touchiez « Envoyer », et un envoi qui
échoue n'est pas repris plus tard sans vous.

- **Ce qui part** : les traits de la figure concernée et de rien d'autre (positions, pression, durée
  écoulée), la hauteur de l'interligne, la figure lue par l'app, celle que vous attendiez, le chiffrage de
  la mesure, la convention de notation, la version de l'app et de son profil de reconnaissance, un
  identifiant tiré au hasard pour ce signalement et votre commentaire si vous en écrivez un.
- **Ce qui ne part pas** : ni votre partition, ni son titre, ni son nom, ni votre nom, ni le nom de
  l'appareil, ni une adresse e-mail.
- **Ce qu'iCloud ajoute** : le signalement est déposé dans la base publique CloudKit de l'app, où seuls
  le compte qui l'envoie et le développeur peuvent le lire. CloudKit joint à tout enregistrement un
  identifiant de compte propre à l'app, qui ne donne ni votre nom ni votre adresse e-mail, et les dates
  de création et de modification. Il faut donc être connecté à iCloud pour envoyer.
- **À quoi ça sert** : uniquement à corriger et vérifier la reconnaissance de l'écriture. Ces données ne
  sont ni vendues, ni partagées avec des tiers, ni utilisées pour vous suivre. Pour demander la
  suppression d'un signalement, écrivez à l'adresse ci-dessous.

**Envoyer ses essais du parcours guidé (versions d'essai TestFlight).** Le parcours guidé fait recopier des mesures
imposées. Vos essais restent sur l'appareil. À la fin, vous pouvez choisir de les envoyer au développeur, si vous avez
15 ans ou plus. Rien ne part avant que vous ayez donné votre accord et touché « Envoyer ». Des séances gardées sur
l'appareil peuvent partir ensemble avec « Tout envoyer » : chaque personne donne alors son propre accord, sans lequel ses séances ne
partent pas. Après un envoi, vous pouvez aussi choisir que vos prochains parcours partent automatiquement à la fin. Ce choix est
éteint au départ, propre à chaque personne et à cet appareil. Il s'arrête au début du parcours guidé, ou quand vous retirez vos
essais.

- **Ce qui part** : les tracés de la séance, aussi ceux des fiches recommencées ou passées (positions, pression, rythme
  d'écriture), les mesures demandées, ce que l'app a lu, le temps de lecture, votre main d'écriture, l'outil (Pencil ou
  doigt), la version de l'app, et un code tiré au hasard qui remplace votre pseudo.
- **Ce qui ne part pas** : ni votre pseudo, ni votre nom, ni une adresse e-mail, ni le nom de l'appareil, ni l'heure
  d'écriture, ni vos partitions.
- **Ce qu'iCloud ajoute** : comme pour un signalement, un identifiant de compte propre à l'app et les dates d'envoi. Seuls
  le compte qui envoie et le développeur peuvent lire l'envoi.
- **À quoi ça sert** : uniquement à mesurer, corriger et entraîner la reconnaissance de l'écriture de Drum Scores. Pour
  analyser les erreurs de lecture, le développeur peut faire traiter ces essais par Claude, un service d'intelligence
  artificielle de la société Anthropic, sans votre pseudo ni votre nom. Ces données ne sont ni vendues, ni utilisées pour
  vous suivre.
- **Retirer votre accord** : « Retirer mes essais envoyés », au début ou à la fin du parcours guidé, efface d'iCloud tous
  les essais envoyés avec votre compte. Le développeur efface ensuite ses copies. Une reconnaissance déjà entraînée ne peut
  pas les oublier, mais les suivantes sont préparées sans eux.

**Versions précédentes.** Elles proposaient une calibration et, sur accord, l'envoi d'exemples
d'écriture. Cette collecte est supprimée : plus rien n'est envoyé, même si vous aviez donné votre accord.
Pour faire supprimer des exemples déjà envoyés, écrivez à l'adresse ci-dessous. Ce que la calibration
avait enregistré sur l'appareil ou dans votre iCloud privé reste en place et n'est pas envoyé.

## Fonctions pas encore proposées

Cette version ne permet ni d'importer une photo ou un fichier, ni d'exporter ou de partager une partition,
ni d'acheter quoi que ce soit. Cette page sera complétée avant l'arrivée de ces fonctions.

## Diagnostics

Les rapports de plantage et de lenteur fournis par iOS restent dans l'app, sur votre appareil.
Ils ne sont transmis que si vous choisissez de partager un rapport.

**Versions d'essai (TestFlight).** Apple transmet au développeur vos retours, les plantages et le nombre
d'utilisations, selon les [règles de TestFlight](https://www.apple.com/legal/privacy/data/fr/test-flight/).
Le journal de l'app garde aussi, sur votre appareil, les tracés qu'elle n'a pas su lire.

## Enfants

L'app n'envoie rien au développeur d'elle-même, sauf les parcours guidés d'une personne de 15 ans ou plus qui a
choisi l'envoi automatique. Un
signalement demande de toucher « Envoyer » après lecture de ce qui part. L'envoi des essais du parcours guidé est
réservé aux personnes de 15 ans et plus.

## Qui est responsable de vos données

Michael Baruch, développeur de Drum Scores, décide de l'usage des données décrites sur cette page. Contact :
l'adresse e-mail donnée dans « Vos droits ».

## Vos droits

Vous pouvez supprimer vos partitions dans l'app, demander la suppression d'un signalement ou d'anciens
exemples, et supprimer vos données iCloud dans les réglages iCloud de l'appareil. Pour toute question,
écrivez à [mbaruch@me.com](mailto:mbaruch@me.com).

## Modifications

Cette page sera mise à jour si l'app change. La date en tête indique la dernière version.
