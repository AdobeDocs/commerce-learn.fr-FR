---
title: Conditions préalables pour un site Commerce Optimizer avec PaaS
description: Découvrez la version de Commerce, les autorisations IMS, les informations d’identification du compositeur et l’accès SSH dont vous avez besoin avant d’utiliser Coworker pour créer un site Adobe Commerce Optimizer.
feature:
  - Paas
  - Integration
  - Install
topic: Commerce
role: Admin, User
level: Intermediate
doc-type: Technical Video
duration: 203
last-substantial-update: 2026-12-04
jira: KT-23343
source-git-commit: 3761e4759c611b08e7b6077cd767f667fddbb67b
workflow-type: tm+mt
source-wordcount: '209'
ht-degree: 0%
---
# Conditions préalables pour un site Commerce Optimizer avec PaaS

Découvrez les conditions préalables à vérifier avant d’utiliser Adobe CX Enterprise Coworker pour créer un site Adobe Commerce Optimizer avec Adobe Commerce sur l’infrastructure cloud (PaaS) en tant que serveur principal. Cette vidéo couvre les exigences d’accès, les informations d’identification et les contrôles des modules susceptibles d’entrer en conflit avec le connecteur.

## À qui s&#39;adresse cette vidéo ?

* Administrateurs Adobe Commerce
* Utilisateurs préparant une implémentation de Commerce Optimizer assistée par un collègue

## Contenu vidéo

* Vérifiez que le serveur principal Commerce exécute la version 2.4.7 ou une version ultérieure, comme l’exige le module connecteur.
* Vérifiez l’accès à l’organisation Adobe Identity Management System (IMS) appropriée et l’autorisation de création d’une instance Commerce Optimizer.
* Préparez les informations d’identification du compositeur pour ajouter le module de connecteur et le code push au projet Commerce Cloud.
* Vérifiez l’accès SSH pour enregistrer les valeurs de configuration et mettre en file d’attente la synchronisation des données de produit.
* Utilisez la liste des modules en conflit potentiel de Coworker avec VS Code et Copilot pour vérifier le serveur principal de Commerce avant d’installer le connecteur.

Cette session vérifie uniquement les conditions préalables. La session suivante porte sur la collecte des détails de connexion.

>[!VIDEO](https://video.tv.adobe.com/v/3509225?captions=fre_fr)

## Vidéos connexes

* [Commerce Optimizer avec un serveur principal PaaS Commerce : présentation](./setup-a-new-aco-instance-with-commerce-paas-as-the-backend-overview.md)
