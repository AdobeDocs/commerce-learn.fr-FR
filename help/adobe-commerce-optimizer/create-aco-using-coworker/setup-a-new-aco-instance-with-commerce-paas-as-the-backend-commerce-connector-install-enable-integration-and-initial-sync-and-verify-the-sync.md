---
title: Installation du connecteur Commerce Optimizer et vérification de la synchronisation
description: Utilisez Adobe CX Enterprise Coworker pour installer le connecteur Commerce Optimizer sur le PaaS Commerce, activer l’intégration et vérifier la synchronisation initiale du catalogue.
feature:
  - Paas
  - Install
  - Integration
  - Catalog Management
topic: Commerce
role: Admin, User
level: Intermediate
doc-type: Technical Video
duration: 328
last-substantial-update: 2026-12-14
jira: KT-23401
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: ef0c45ae-6bee-4821-a65e-e1e118e8a01c
    internal-label: Commerce Optimizer
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
TQID: https://experienceleague.adobe.com/nryhlpvV5S1RIrVY2wpG7i0vNmt0EMwCsN0IFEX6sC4
source-git-commit: 784cb93358e13c078cb3b29ebcf723c2cc0e10d6
workflow-type: tm+mt
source-wordcount: '229'
ht-degree: 0%
---
# Installation du connecteur Commerce Optimizer et vérification de la synchronisation

Découvrez comment Adobe CX Enterprise Coworker vous guide tout au long de l’installation du connecteur Adobe Commerce Optimizer sur Adobe Commerce sur les infrastructures cloud (PaaS), de l’activation de l’intégration et de la vérification de la synchronisation initiale du catalogue. Cette session poursuit la série après la collecte des détails de connexion et des informations d’identification de l’API.

## À qui s&#39;adresse cette vidéo ?

* Administrateurs Adobe Commerce
* Utilisateurs configurant une intégration Commerce Optimizer assistée par Coworker avec un serveur principal Commerce

## Contenu vidéo

* Utilisez la commande Composer de Coworker et Copilot dans VS Code pour installer le connecteur, valider les modifications locales et les déployer dans l’environnement Commerce Cloud.
* Activez l&#39;intégration avec `bin/magento aco:config:init` à l&#39;aide de l&#39;ID d&#39;organisation, de l&#39;ID client, de l&#39;ID client et du secret client collectés pour la connexion. L’identifiant du client est l’identifiant de l’instance Commerce Optimizer.
* Vérifiez la synchronisation initiale dans **Système > Transfert de données > Statut de la synchronisation des flux de données** dans Commerce Admin et **Synchronisation des données** dans Commerce Optimizer.

Gardez les informations d’identification d’API privées, en particulier le secret client. Cette présentation du connecteur s’applique aux serveurs principaux Adobe Commerce cloud ou Commerce auto-hébergés ; ignorez-la si vous utilisez un autre serveur principal Commerce.

Une fois le connecteur installé et la synchronisation du catalogue vérifiée, revenez à Coworker pour passer à l’étape suivante de la mise en œuvre.

>[!VIDEO](https://video.tv.adobe.com/v/3510541?captions=fre_fr&learn=on)
