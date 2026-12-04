# Agent Réception OVIA

Conçu dans le Studio. Éprouvé dans le Lab.

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des systèmes qui répondent, apprennent, créent, immergent, sécurisent et durent, le tout géré de bout en bout.

La Réception est le premier agent vendable de la couche OVIA de ce dépôt dérivé. Une entreprise cliente fait tourner l'agent à sa porte d'entrée : les messages des clients reçoivent une réponse sur les canaux que l'entreprise utilise déjà, chaque demande est qualifiée selon les faits de cette entreprise, l'Évaluation est réservée lorsqu'une demande correspond, et chaque conversation est consignée dans un registre qui appartient à l'entreprise.

## À qui l'agent s'adresse

Toute entreprise dont les clients arrivent par message et dont la porte d'entrée reste sans réponse en dehors des heures de travail, ou reçoit une réponse tardive pendant ces heures. Le système auquel cet agent appartient est Ne jamais manquer un client : aucune demande n'attend, aucune conversation ne disparaît, et chaque transfert vers une personne arrive avec le fil complet en pièce jointe.

## Contenu de ce dossier

- `agent.md` : la définition opérationnelle. Identité et rôle, canaux, le parcours de qualification, le parcours de réservation de l'Évaluation, les garde-fous et la conception du registre.
- `client-config.template.json5` : le modèle de configuration par client. Nom de l'entreprise, services, heures, zone desservie, personne à qui les transferts sont adressés, canaux et chemin du registre, avec des espaces réservés uniquement.
- `SETUP.md` : ce qu'il faut à un client, les étapes d'installation et de configuration dans ce dépôt dérivé, et les vérifications d'acceptation qui se déroulent avant que le premier vrai client atteigne l'agent.

## Le fonctionnement de la version gérée

La version gérée est l'étape supérieure, et la raison pour laquelle l'agent existe comme produit plutôt que comme simple téléchargement. OVIA configure l'agent selon les faits propres au client, connecte les canaux que l'entreprise utilise déjà, fait tourner l'agent au quotidien, lit le registre et rend compte selon un rythme établi : conversations traitées, réservations faites, demandes qui ne correspondaient pas, transferts remis. L'entreprise garde le registre et la relation client ; OVIA garde le système en marche, mesuré en production.

L'agent ne nomme qu'un seul prix, celui de l'Évaluation, crédité en entier sur les travaux qui en découlent, et ne cite rien d'autre. Les prix de la configuration et de l'exploitation gérée sont donnés par écrit, par engagement, jamais sur une page publique.

## Garde-fous, en bref

Aucune promesse sur les délais, les fonctions ou les résultats. Aucun client, fait ou chiffre inventé. La colère, les questions juridiques, les litiges de paiement et tout ce qui sort des faits de l'entreprise sont transférés aussitôt à une personne nommée, avec le fil complet. Le texte intégral se trouve dans `agent.md`.

## Licence et crédit

La persona, les parcours, la conception du registre et la configuration de ce dossier sont le travail d'OVIA, fournis à une entreprise cliente dans le cadre de son engagement avec OVIA. L'agent tourne sur le cadre OpenClaw : le projet d'origine [openclaw/openclaw](https://github.com/openclaw/openclaw) et ses contributeurs, sous la licence MIT à la racine du dépôt. Ce qui se vend, c'est la couche OVIA : la conception, la configuration, l'exploitation et les rapports. Le cadre est un travail d'origine et reste crédité comme tel.

Pour tous. Dans tous les domaines. Premium par conception.

Des questions ?

#toyoursatisfaction
