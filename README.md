# TP : Intégration Slack avec Jenkins

## 1. Introduction

L'objectif de ce TP est d'intégrer Slack avec Jenkins afin d'envoyer automatiquement des notifications concernant l'exécution d'un pipeline CI/CD.

Cette intégration permet de suivre les résultats des builds directement depuis un canal Slack.

## 2. Environnement technique

Les outils utilisés dans ce TP sont :

- Git et GitHub : gestion du code source.
- Jenkins : automatisation du pipeline CI/CD.
- Docker : environnement d'exécution isolé.
- Maven : compilation et vérification du projet Java.
- Slack : réception des notifications.
- OWASP Dependency-Check : analyse des vulnérabilités des dépendances.

## 3. Préparation du dépôt GitHub

Une nouvelle branche a été créée conformément aux consignes :

`SlackPipeLine-MouadBenjelloun`

Le fichier `Jenkinsfile` a été ajouté à la racine du dépôt.

**Lien du dépôt :**  
https://github.com/MouadBjl/java-maven

## 4. Configuration du pipeline Jenkins

Le pipeline contient les étapes suivantes :

1. **Checkout :** récupération du code source depuis GitHub.
2. **Debug Git :** vérification de l'environnement et du dépôt.
3. **Build & Test :** compilation et vérification du projet avec Maven, puis analyse des dépendances avec OWASP Dependency-Check.
4. **Run :** exécution de l'application Java.
5. **Post Actions :** envoi automatique des notifications Slack selon le résultat du pipeline.

## 5. Intégration de Slack

Le plugin Slack Notification a été installé dans Jenkins.

Une application Slack a été configurée et connectée à Jenkins à l'aide d'un token stocké de manière sécurisée dans les credentials Jenkins.

Les notifications sont envoyées dans le canal :

`#jenkins-notifications`

Trois types de notifications sont configurés :

- **SUCCESS :** lorsque le pipeline se termine avec succès.
- **FAILURE :** lorsque le pipeline échoue.
- **ABORTED :** lorsque le pipeline est interrompu.

## 6. Résultats et captures d'écran

### 6.1 Exécution du pipeline Jenkins

Le build numéro 4 s'est terminé avec succès. Tous les stages ont été exécutés correctement.

![Pipeline Jenkins - Build 4](captures/Pipeline-build-succes.png)

### 6.2 Notification Slack

Après l'exécution réussie du pipeline, Jenkins a envoyé automatiquement une notification de succès dans le canal Slack.

![Notification Slack - Build Successful](captures/Slack-succes.png)

## 7. Conclusion

Ce TP nous a permis de mettre en pratique l'intégration continue avec Jenkins, Docker, Maven et GitHub, ainsi que l'automatisation des notifications avec Slack.

Le pipeline a été exécuté avec succès et la réception de la notification Slack a été vérifiée. L'objectif du TP est donc atteint.
