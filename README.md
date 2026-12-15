---
title: "Découverte et installation Wazuh"
description: "Découvre le rôle d'un SOC et la plateforme de sécurité open source Wazuh (SIEM et XDR), installe-la en version all-in-one et déploie un premier agent sur un poste Windows."
show_toc: true
---

## Introduction

Bienvenue dans cette première ressource dédiée à l'installation de Wazuh dans un centre de sécurité opérationnelle (SOC).  
Au cours de cette ressource, tu découvriras ce qu'est la solution Wazuh, ainsi que son installation.  
Tu développeras des compétences pratiques essentielles pour protéger les actifs informatiques de ton organisation contre les menaces de cybersécurité.

![](images/introduction-1.png)

## 🤓 Objectifs

- ✅ Comprendre le rôle et l'importance d'un SOC dans une stratégie de cybersécurité
- ✅ Installer Wazuh
- ✅ Déployer un agent Wazuh

---

## 📑 Contexte

Avant de plonger dans l'utilisation de **Wazuh**, il est essentiel de comprendre le contexte dans lequel cet outil est généralement employé : le **SOC**.

### Qu'est ce qu'un SOC ?

Le **SOC**, ou **Security Operations Center (Centre Opérationnel de Sécurité)**, est une équipe de spécialistes en sécurité informatique qui surveille, analyse et répond aux incidents de cybersécurité au sein d’une organisation en général à l'aide d'outils spécifiques.

La force d’un SOC réside dans sa composition. Il s'agit d'un mélange d'analystes de sécurité, d'ingénieurs, de gestionnaires d'incidents et de responsables de la conformité, tous unis par une mission commune : **protéger**.

Le SOC effectue une surveillance constante de divers éléments tels que le trafic Internet, l’infrastructure réseau, les serveurs, les systèmes endpoint (postes de travail, tablettes ou terminaux mobiles, etc.), les bases de données, les applications et les objets connectés (IoT) pour identifier tout incident de sécurité.

### Les outils

Des outils traditionnels de gestion de logs ou de monitoring ne sont pas adaptés car ils ne ciblent pas spécifiquement les évènements de sécurité, et la corrélation d'évènement peut parfois être fastidieuse.

Les experts SOC utilisent une panoplie d’outils de pointe, des systèmes de gestion des informations et des événements de sécurité (SIEM, Security Information and Event Management) aux solutions de détection et de prévention des intrusions (IDS, Intrusion Detection System ; IPS, Intrusion Prevention System ; EDR, Endpoint Detection and Response ; XDR, Extended Detection and Response).

L’utilisation de tous ces outils doit s’appuyer sur des procédures standardisées pour la détection, l’analyse, la réponse et la récupération des incidents de sécurité.

En cas de détection d’une menace, le SOC coordonne une réponse rapide pour contenir et éradiquer la menace.  
Les données recueillies peuvent aussi servir de preuve lors d'enquêtes, ou servir à de l'[analyse forensique](https://fr.wikipedia.org/wiki/Analyse_forensique).

Le SOC peut aussi analyser les tendances et les informations sur les menaces émergentes pour anticiper et prévenir les attaques futures.

Tous ces éléments s’appuient de fait sur une infrastructure informatique robuste pour supporter la collecte et l’analyse de grandes quantités de données.

Comme tu l’as compris, le SOC est un élément vital de la stratégie de cybersécurité d’une entreprise. Il offre une approche proactive et spécialisée pour protéger les actifs informatiques contre les menaces croissantes dans le paysage de la cybersécurité.

En combinant les bons outils, les talents et les processus robustes, un SOC peut grandement renforcer la posture de sécurité d’une organisation.

**Regarde cette vidéo pour en apprendre un peu plus sur l'organisation d'un SOC :**

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=2Fdn7gy_Th0)

---

## 👀 Wazuh

### Introduction

Wazuh est une plateforme de sécurité gratuite et open source qui unifie la protection XDR et SIEM (Security Information and Event Management) pour les endpoints.

Le **XDR (Extended Detection and Response)** est une solution de sécurité intégrée qui centralise, analyse et corrèle les données provenant de diverses sources pour améliorer la détection des menaces et automatiser la réponse aux incidents.

Le **SIEM (Security Information and Event Management)** est une solution de sécurité qui collecte, corrèle et analyse les données des journaux d'événements et des alertes de sécurité en temps réel pour détecter les menaces et permettre une réponse rapide aux incidents.

Tu peux parcourir le site officiel pour en apprendre plus sur les fonctionnalités de la solution Wazuh :  
[https://wazuh.com/](https://wazuh.com/)
{:.alert-info}

Wazuh offre une défense en profondeur grâce à un ensemble de fonctionnalités qui couvrent plusieurs couches de sécurité :

- **Surveillance des Endpoints**
  - **File Integrity Monitoring (FIM)** : Surveille les changements dans les fichiers, les registres et les répertoires pour détecter les modifications non autorisées.
  - **Malware Detection** : Utilise des signatures de menaces pour identifier les logiciels malveillants.
  - **Vulnerability Detection** : Analyse les systèmes pour détecter et signaler les vulnérabilités connues en se basant sur des bases de données de CVE mises à jour en continu.
- **Analyse des Données de Journal**
  - **Log Data Analysis** : Collecte et analyse les journaux des systèmes et des applications pour identifier les anomalies et les activités suspectes.
  - **Intrusion Detection** : Utilise des règles basées sur des signatures pour détecter les tentatives d'intrusion et les activités malveillantes.
- **Évaluation de la Configuration de Sécurité**
  - **Security Configuration Assessment (SCA)** : Évalue les configurations des systèmes et des applications pour s'assurer qu'elles respectent les meilleures pratiques de sécurité et les normes de l'industrie. Cela aide à identifier et corriger les configurations vulnérables.
- **Réponse aux Incidents**
  - **Active Response** : Déploie automatiquement des contre-mesures en réponse à des événements spécifiques pour atténuer les menaces en temps réel. Par exemple, bloquer des attaques par force brute SSH ou désactiver des comptes utilisateurs compromis.
- **Sécurité du Cloud et des Conteneurs**
  - **Cloud Security** : Intègre la sécurité des charges de travail dans le cloud, y compris les infrastructures hybrides et les conteneurs, en collectant et en analysant les télémétries pour détecter et répondre aux menaces.
- **Conformité Réglementaire**
  - **Compliance Monitoring** : Prend en charge la conformité avec diverses réglementations comme PCI DSS, HIPAA, GDPR, et NIST SP 800-53, en fournissant des outils pour détecter les erreurs système, les mauvaises configurations de sécurité et les violations de politiques.
- **Threat Intelligence et Hunting**
  - **Threat Intelligence** : Intègre des flux de renseignements sur les menaces pour détecter les menaces connues.
  - **Threat Hunting** : Permet aux analystes de sécurité de rechercher activement des signes de compromission dans les systèmes en utilisant des données de télémétrie corrélées et des requêtes personnalisées.

Pour information, lorsqu'on parle de conformité (ou compliance) dans le domaine de la cybersécurité, nous parlons de l'ensemble des **mesures**, des **politiques** et des **procédures** qu'une organisation doit mettre en place pour se conformer aux **lois**, aux **règlements**, aux **normes** et aux **meilleures pratiques** en matière de protection des informations et des systèmes informatiques.

Le **Security Configuration Assessment (SCA)** est le processus d'évaluation des configurations de sécurité des systèmes et des applications pour identifier les mauvaises configurations, les vulnérabilités et les écarts par rapport aux meilleures pratiques.

### Les composants de Wazuh

La solution Wazuh repose sur l'**agent Wazuh**, déployé sur les endpoints surveillés, et trois composants centraux : le **serveur Wazuh**, **l'indexeur Wazuh** et le **tableau de bord Wazuh**.

* **L'indexeur Wazuh** est un puissant moteur de recherche qui indexe et stocke les alertes générées par le serveur Wazuh sous forme de documents. Il est basé sur [OpenSearch](https://opensearch.org/), un fork de Elasticsearch.

* **Le serveur Wazuh** analyse les données des agents avec des règles et des patterns, et cherche des signes de compromission connus grâce aux renseignements sur les menaces. En cas de menace ou d'anomalie, il déclenche une alerte. Il utilise Filebeat pour envoyer des évènements et des alertes à l'indexeur Wazuh. Il permet aussi de configurer et de mettre à jour les agents à distance.

* **Le tableau de bord Wazuh** est une interface Web pour visualiser et analyser les données. Il permet aussi de configurer et de surveiller Wazuh. Le dashboard est une version customisée de Kibana.

* Les **agents Wazuh**, s'installent sur des endpoints comme des ordinateurs portables, des serveurs, des instances cloud, des conteneurs ou des machines virtuelles. On retrouve des agents pour les systèmes Linux, Windows, macOS, Solaris, AIX ...

La plateforme Wazuh peut aussi surveiller des appareils sans agent tels que des pare-feu, des commutateurs, des routeurs ou des IDS de réseau, entre autres.  
Par exemple, les données d'un journal système peuvent être collectées via Syslog et sa configuration peut être surveillée via une analyse périodique de ses données, via SSH ou via une API.

### Installation de Wazuh

Après cette rapide présentation, nous allons installer le cœur de notre SOC : le SIEM Wazuh.

La documentation officielle est une vraie pépite ⭐ ⭐ ⭐  
N'hésite pas à en faire ta lecture de chevet.  
[https://documentation.wazuh.com/current/index.html](https://documentation.wazuh.com/current/index.html)
{:.alert-info}

Il y a différentes façons de déployer Wazuh, depuis les sources, en conteneur, à l'aide d'une appliance .ova ...

En environnement de test, on peut déployer tous les composants Wazuh sur un noeud unique.  
En production, il est recommandé d'installer le serveur et l'indexeur sur différents hôtes, et pourquoi pas, en cluster multi-noeuds si on doit surveiller de nombreux endpoints ou que la haute disponibilité ou l'équilibrage de charge est requise.

Dans notre cas une version **all-in-one** suffira largement.  
Tu peux te référer à la documentation officielle pour installer Wazuh sur l'environnement de ton choix : [https://documentation.wazuh.com/current/quickstart.html](https://documentation.wazuh.com/current/quickstart.html)

Dans cette ressource, l'installation de Wazuh se fait sur une machine virtuelle Debian 12 Bookworm :
* 4 Go de RAM
* 2 processeurs logiques
* 32 Go de stockage
* Adressage statique

<div class="alert-warning" markdown="1">

La documentation indique que l'on peut installer les composants Wazuh sur n'importe quel système Linux 64 bits, mais recommande les versions suivantes :
* Amazon Linux 2
* CentOS 7, 8
* Red Hat Entreprise Linux 7, 8, 9
* Ubuntu 16.04, 18.04, 20.04, 22.04

</div>

#### Étapes d'installation

````stepper
# Téléchargement et exécution du script d'installation :
```bash
wilder@wazuh:~$ curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
# Vérification des prérequis :

Le script d'installation vérifie si le système d'exploitation fait partie de la liste des distributions recommandées (comme cité précédemment).  
Si ton système ne correspond pas à cette liste, tu vois un avertissement et le script téléchargé ne se lance pas.

Dans ce cas, relance le script en utilisant l'option `-i` pour ignorer cette vérification :
```bash
wilder@wazuh:~$ sudo bash ./wazuh-install.sh -a -i
```
# Finalisation de l'installation :

Une fois l'installation terminée, le script affiche les informations d'identification pour accéder à l'interface web de Wazuh :
```bash
04/06/2024 15:26:57 INFO: You can access the web interface https://<wazuh-dashboard-ip>:443
    User: admin
    Password: ?fV*U4c1baS6Jm8XEXBTQR3yQqgac3jh
...
04/06/2024 15:27:00 INFO: Installation finished.
```
# Récupération des mots de passe :
Avant d'aller plus loin, la documentation nous indique la marche à suivre pour afficher un fichier contenant tous les mots de passe de tous les utilisateurs Wazuh. 

Je te suggère de réaliser cette procédure afin de retrouver facilement le mot de passe qui te servira, entre autre, à la connexion au dashboard Wazuh.
```bash
wilder@wazuh:~$ sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```
# Accès au tableau de bord :

Tu peux maintenant accéder au tableau de bord Wazuh via ton navigateur en utilisant l'adresse `https://<wazuh-ip>`.
````

Installation terminée, plutôt simple non ?

---

### Agent Wazuh

#### Architecture

Les agents Wazuh transmettent les données collectées au serveur Wazuh via un canal sécurisé (TCP ou UDP), en utilisant le chiffrement AES avec 128 bits par bloc et des clés de 256 bits ainsi que la compression du flux.

#### Agent Windows

Installons maintenant l'agent Wazuh sur une machine virtuelle Windows 11 Pro.

Les instructions sur la façon de déployer l'agent Wazuh peuvent être trouvées dans l'interface utilisateur Web Wazuh ou sur la [documentation](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html).

Si tu utilises l'interface web, il suffit de cliquer sur le lien `Ajouter un agent` depuis la page d'accueil de ton serveur Wazuh et de suivre la procédure :

![](images/agent-windows-1.png)

![](images/agent-windows-2.png)

Les étapes 4 & 5 t'indiquent la commande à taper dans un terminal Powershell sur la machine cible pour installer l'agent ainsi que la commande pour démarrer l'agent.

```powershell
PS C:\Windows\system32> Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.5-1.msi -OutFile ${env.tmp}\wazuh-agent; msiexec.exe /i ${env.tmp}\wazuh-agent /q WAZUH_MANAGER='10.10.10.40' WAZUH_AGENT_NAME='VM_Windows11_01' WAZUH_REGISTRATION_SERVER='10.10.10.40'

PS C:\Windows\system32> NET START WazuhSvc
```

N'oublie pas d'ouvrir ton terminal Powershell en tant qu'administrateur.
{:.alert-warning}

L'agent Wazuh est installé par défaut dans `C:\Program Files (x86)` il s'agit du dossier `ossec-agent` :

![](images/agent-windows-3.png)

Tu peux piloter l'agent Wazuh (le démarrer, l'arrêter, accéder à sa configuration, ...) en effectuant une recherche sur le mot clé `Manage Agent` (Tu peux aussi y accéder depuis l'explorateur de fichier Windows à l'emplacement `C:\Program Files (x86)\ossec-agent\win32ui`) :

![](images/agent-windows-4.png)

![](images/agent-windows-5.png)

**[OSSEC](https://www.ossec.net/) (Open Source Security Event Correlator)** est une solution de sécurité open source qui offre des fonctionnalités pour la détection des intrusions (HIDS, Host Intrusion Detection Systems : détection d'intrusion basée sur l'hôte), la surveillance de l'intégrité des fichiers, l'audit des journaux, la détection des rootkits, la gestion des politiques de sécurité et la surveillance en temps réel.

#### Vérification

Une fois ton agent installé, je t'invite à vérifier s'il est remonté correctement dans ton serveur Wazuh.

Si tu as déjà réalisé les ressources sur ELK, tu verras une certaine similitude entre l'interface web de Wazuh et l'interface web de Kibana au niveau de la navigation et dans la présentation du dashboard.

Tu peux voir que ton agent apparait désormais comme synchronisé au serveur Wazuh :

![](images/verification-1.png)

Depuis le menu `Agents` , tu peux accéder aux informations collectée par ton agent :

![](images/verification-2.png)

![](images/verification-3.png)

![](images/verification-4.png)

C'est aussi simple que ça !!!  
Bien sûr, nous irons plus loin dans la configuration de l'outil dans les prochaines ressources.

---

## 📝 Quiz

{% capture quiz_data %}
[{"question": "Qu'est-ce qu'un SOC ?", "options": ["Un centre de données", "Un centre opérationnel de sécurité", "Un logiciel de sécurité", "Un pare-feu"], "correct": 1}, {"question": "Quel est le rôle principal d'un SOC ?", "options": ["Développer des logiciels", "Surveiller, analyser et répondre aux incidents de cybersécurité", "Gérer les bases de données", "Fournir un support client"], "correct": 1}, {"question": "Quel outil n'est pas couramment utilisé dans un SOC ?", "options": ["SIEM", "IDS", "CRM", "IPS"], "correct": 2}, {"question": "Qu'est-ce que Wazuh ?", "options": ["Un logiciel de gestion de réseau", "Une plateforme de sécurité open source", "Un système de gestion de base de données", "Un outil de développement web"], "correct": 1}, {"question": "Qu'est-ce qu'un XDR ?", "options": ["Un logiciel de gestion de bases de données", "Une solution de sécurité intégrée qui centralise et analyse les données pour améliorer la détection des menaces", "Un outil de développement web", "Un système de gestion de réseau"], "correct": 1}, {"question": "Quelle fonction n'est pas assurée par Wazuh ?", "options": ["Surveillance des Endpoints", "Analyse des Données de Journal", "Évaluation de la Configuration de Sécurité", "Gestion des utilisateurs de l'entreprise"], "correct": 3}, {"question": "Quel est le but du Security Configuration Assessment (SCA) dans Wazuh ?", "options": ["Évaluer les configurations de sécurité des systèmes et des applications pour s'assurer qu'elles respectent les meilleures pratiques de sécurité", "Analyser les performances réseau", "Gérer les utilisateurs de l'entreprise", "Développer des logiciels"], "correct": 0}]
{% endcapture %}
{% include quiz.html data=quiz_data %}

---

## 💪 Challenge

**CONTEXTE :**  
Tu fais partie d'une équipe de cybersécurité et ta mission est de mettre en place un SOC en utilisant Wazuh pour surveiller et protéger les systèmes d'information de l'entreprise.  
Dans un premier temps, ton RSSI te demande d'installer et vérifier le bon fonctionnement de Wazuh sur une infrastructure de test pour valider la solution.

**OBJECTIFS :**
- ✅ Installer Wazuh sur un serveur dédié
- ✅ Configurer Wazuh pour surveiller plusieurs endpoints (machines virtuelles Windows, Linux et hôte Docker faisant tourner une stack Wordpress)
- ✅ Déployer des agents Wazuh sur ces endpoints

**INSTRUCTIONS :**
* Installe le **serveur Wazuh** sur une machine virtuelle Linux (par exemple, Debian 12 ou Ubuntu 20.04)

* Installe l'**agent Wazuh** sur une machine Windows, une machine Linux et une machine permettant d'exécuter des conteneurs Docker.

  * **Windows** : version de ton choix, mais édition **Pro**
  * **Linux** : distribution de ton choix
  * **Docker** : Sur l'hôte docker, installe Docker Compose pour pouvoir déployer la stack Wordpress accessible via [ce dépôt GitHub](https://github.com/WildCodeSchool/simple_stack_wordpress.git)

* Configure les agents pour qu'ils communiquent correctement avec le serveur Wazuh.

* Assure-toi que les agents sont correctement synchronisés avec le serveur.

Sers-toi de la documentation officielle pour réaliser ce challenge, notamment pour la surveillance de la machine Docker et de ses conteneurs ([documentation](https://documentation.wazuh.com/current/user-manual/capabilities/container-security/monitoring-docker.html))
{:.alert-info}

### 🧐 Critères d'acceptation

Les machines Windows, Linux et Docker sont correctement inventoriées dans Wazuh.
