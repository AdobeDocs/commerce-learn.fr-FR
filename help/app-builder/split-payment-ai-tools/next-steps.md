---
title: PdC de paiement fractionné — prochaines étapes après la preuve de concept
description: Découvrez comment déplacer le PDC de paiement partagé vers la production. Interface utilisateur d’Experience Cloud, hooks ERP, maillage API, portée PHP, workflows App Builder et liste de contrôle de déploiement.
feature: App Builder, API Mesh, Extensibility, Paas, REST, Eventing
topic: App Builder, Commerce, Development, I/O Events, Integrations, Runtime
role: Developer, User
level: Intermediate
doc-type: Tutorial
duration: 269
jira: KT-20902
last-substantial-update: 2026-04-27
source-git-commit: 63ac13d8c5a97ee81dcdd1f3785a9875aaf2a4db
workflow-type: tm+mt
source-wordcount: '852'
ht-degree: 0%
---
# PdC de paiement partagé : les étapes suivantes après la preuve de concept

Le tableau de bord de démonstration et le script de simulation que vous avez créés dans ce tutoriel sont intentionnellement approximatifs. Ils existent pour prouver le schéma. Cette page décrit un chemin pratique pour passer de la preuve de concept au développement App Builder de style production.


## Étape 1 — Remplacer le tableau de bord de démonstration par une extension de l’interface utilisateur d’Experience Cloud

L’action web `demo-dashboard` diffuse HTML à partir d’une chaîne dans une fonction Node.js. Cela fonctionne, mais ce n&#39;est pas le modèle de production.

Le remplacement approprié est l’extension `commerce-backend-ui-1` dans `commerce-checkout-starter-kit` - une application React incorporée dans Commerce Admin Shell via l’interface utilisateur d’administration Adobe SDK. Voir [PDC de paiement partagé : invite d’IA de l’extension de l’interface utilisateur d’Experience Cloud](./experience-cloud-ui-prompt.md) pour l’invite de génération.

**Changements :**
* Les opérateurs se connectent via Commerce Admin Shell (authentification IMS au lieu d’un secret partagé).
* La liste de commandes utilise le contexte du jeton IMS : aucun secret de démonstration n’est nécessaire
* Les actions Accepter/Refuser sont limitées à l’identité IMS de l’opérateur
* L’interface utilisateur est incorporée dans Commerce Admin à l’URL que les administrateurs Commerce connaissent déjà

**Qu&#39;est-ce qui reste le même :**
* Les actions App Builder `payment-accept` et `payment-decline` restent inchangées
* Les points d’entrée REST Commerce restent inchangés
* Le module PHP est inchangé


## Etape 2 — Connecter un ERP réel

Le flux d’acceptation/de refus dans cette preuve de concept est généré par un clic humain sur un bouton. En production, cela est géré par votre ERP, votre CRM ou votre processeur de paiement.

**Modèle d&#39;intégration :**
1. Votre système ERP capture l’argent et les appels `POST /payment-accept` (l’URL d’action web d’App Builder) avec `{ orderId: <entity_id> }`
2. App Builder valide l&#39;appel (jeton porteur ou clé API — ajouter le middleware d&#39;authentification à `payment-accept`)
3. App Builder appelle Commerce REST `cash-received`
4. Commerce facture et expédie la commande

Aucune modification PHP n&#39;est requise. La surface REST est déjà là. L’action App Builder a simplement besoin d’un appelant sécurisé au lieu d’un bouton de tableau de bord.

**Options d&#39;authentification pour l&#39;appelant ERP :**
* Adobe I/O Runtime prend en charge `require-adobe-auth: true` pour les jetons IMS (si votre ERP peut obtenir un jeton IMS)
* Pour les systèmes non Adobe : ajoutez une vérification simple de la clé API dans l’action `payment-accept` (vérifiez un en-tête par rapport à un secret stocké dans l’environnement de l’action).


## Étape 3 — Ajouter un maillage API en tant que couche de courtier

Actuellement, App Builder appelle Commerce REST directement avec les informations d’identification OAuth 1.0a. Pour les déploiements plus importants, le maillage API d’Adobe fournit une couche de passerelle gérée entre App Builder et Commerce.

**Avantages :**
* Gestion centralisée des informations d’identification : le maillage API contient les informations d’identification Commerce ; App Builder appelle le maillage API
* Transformation des requêtes : mappez les payloads App Builder aux formes REST Commerce sans modifier l’action App Builder.
* Limitation de débit et mise en cache : protection de Commerce contre le trafic d’événements à volume élevé

**Le modèle :**
* Remplacer `createCommerceClient(params, logger)` appels par des appels vers votre point d’entrée du maillage API
* Le maillage API gère la signature OAuth vers Commerce.


## Étape 4 — Réduire l&#39;empreinte PHP

Le module PHP actuel gère cinq éléments qui doivent rester en cours de traitement (voir [Split Payment POC : architecture and design decisions](./architecture-and-decisions.md)). À mesure que la surface de l’API Adobe Commerce se développe, certaines d’entre elles peuvent devenir mobiles :

**Potentiellement déplaçable à l&#39;avenir :**
* L’API REST de crédit de magasin est en évolution. Les versions futures pourront prendre en charge l’application de crédit après commande ou aux paniers inactifs.
* À mesure que davantage d’opérations Commerce deviennent asynchrones, le dispositif de protection du seuil peut être déplacé vers un résolveur de maillage API en précommande

**Non déplaçable (contraintes architecturales) :**
* La manipulation des citations avant `placeOrder()` nécessitera toujours du code en cours de traitement, sauf si Commerce expose un hook propre via un point d’extension API-first
* Les points d’entrée REST (`/V1/split-payment/*`) sont spécifiques à cette fonctionnalité ; ils se trouvent dans Commerce, car ils appellent les services internes Commerce


## Étape 5 : ajouter d’autres workflows à App Builder

La preuve de concept actuelle effectue une opération : écoute le placement de la commande, puis active accepter/refuser. Extensions naturelles :

**Score de fraude avant acceptation :**
Dans `payment-orchestrator`, après avoir enregistré les espèces en attente, appelez une API de notation de fraude avant que le résultat de l’orchestration ne soit considéré comme final. Si le score est supérieur à un seuil, décline automatiquement au lieu d’attendre l’action de l’opérateur.

**E-mails de notification :**
Lorsque `payment-accept` réussit, déclenchez un e-mail (via Adobe Campaign, SendGrid ou toute API HTTPS) informant le client que son paiement en espèces a été confirmé.

**Récompenses de points de fidélité :**
Une fois l’argent confirmé, appelez une API de fidélité pour attribuer des points. C&#39;est de l&#39;App Builder pure — aucun PHP requis.

**Gestion du délai d&#39;expiration :**
Ajoutez une action App Builder planifiée (à l’aide de `cron` dans `app.config.yaml`) qui recherche les commandes de `split_cash_status = 'pending'` plus de X jours et les refuse automatiquement.


## Étape 6 - Déploiement en production

La preuve de concept est configurée pour l’espace de travail `Stage`. Passage en exploitation :

```bash
# Switch to production workspace
aio app use
# Select Production workspace

# Update .env for production
# (same credentials, but production Commerce base URL)

# Deploy
aio app deploy
```

**Liste de contrôle pour la préparation à la production :**
* [ ] `DEMO_UI_SECRET` défini (ou tableau de bord de démonstration remplacé par l’interface utilisateur Experience Cloud)
* [ ] `LOG_LEVEL=warn` ou `error` en production (et non `debug`)
* [ ] `PAYMENT_THRESHOLD` correspond à la configuration de production Commerce
* [ Les informations d’identification d’intégration de Commerce ] dans `.env` sont destinées à une intégration de production dédiée (et non à une évaluation)
* [ ] Mise à jour de la liste autorisée d’adresses IP Fastly avec les adresses IP de sortie de production App Builder (Commerce Cloud)
* [ Enregistrement de l’événement d’E/S ] confirmé dans l’espace de travail de production


## Diagramme d’évolution de l’architecture

```
PoC (this tutorial)
┌─────────────────────────────────────────────────┐
│  Commerce                 App Builder            │
│  ┌─────────────┐         ┌──────────────────┐   │
│  │  PHP Module │◄────────│ payment-orchestr │   │
│  │  REST API   │────────►│ payment-accept   │   │
│  │  Checkout UI│         │ payment-decline  │   │
│  └─────────────┘         │ demo-dashboard   │   │
└─────────────────────────────────────────────────┘

Phase 2: Experience Cloud UI
┌─────────────────────────────────────────────────┐
│  Commerce                 App Builder            │
│  ┌─────────────┐         ┌──────────────────┐   │
│  │  PHP Module │◄────────│ payment-orchestr │   │
│  │  REST API   │────────►│ payment-accept   │   │
│  │  Checkout UI│         │ payment-decline  │   │
│  │             │         │ Admin UI ext.    │   │
│  └─────────────┘         └──────────────────┘   │
└─────────────────────────────────────────────────┘

Phase 3: Real ERP + API Mesh
┌──────────────────────────────────────────────────────────┐
│  ERP  ──►  App Builder  ──►  API Mesh  ──►  Commerce     │
│            (orchestrator)   (gateway)    (PHP module      │
│            (accept)                      REST surface)    │
└──────────────────────────────────────────────────────────┘
```


## Références clés

* [Documentation Adobe App Builder](https://developer.adobe.com/app-builder/docs/overview/){target="_blank"}
* [Adobe I/O Events pour Commerce](https://developer.adobe.com/commerce/extensibility/events/){target="_blank"}
* [Kit de démarrage pour le passage en caisse Commerce](https://github.com/adobe/commerce-checkout-starter-kit){target="_blank"}
* [SDK de l’interface utilisateur d’administration d’Adobe](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/){target="_blank"}
* [Maillage API Adobe](https://developer.adobe.com/graphql-mesh-gateway/){target="_blank"}
* [Adobe I/O Runtime (OpenWhisk)](https://developer.adobe.com/runtime/docs/){target="_blank"}



{{$include /help/_includes/split-payment-ai-tools-related-links.md}}
