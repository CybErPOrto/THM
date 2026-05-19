# TryHackMe - Active Directory Basics - Write-up

## Informations générales

- **Plateforme** : TryHackMe [web:17]
- **Room** : [Active Directory Basics](https://tryhackme.com/room/winadbasics) [web:17]
- **Slug** : `winadbasics` [web:19]
- **Difficulté** : Easy / room principalement orientée théorie avec quelques manipulations d'administration AD [page:2][page:1]
- **Thème** : fondamentaux Active Directory, gestion des utilisateurs, ordinateurs, GPO, authentification et relations d'approbation [web:17][page:1]

## Objectif de la room

Cette room introduit les concepts de base d'Active Directory et son fonctionnement dans un environnement Windows d'entreprise. Elle couvre notamment les domaines Windows, les contrôleurs de domaine, les unités d'organisation, les GPO, Kerberos, NetNTLM, ainsi que les notions d'arbres, forêts et relations de confiance. [web:16][page:1][page:2]

## Environnement de labo

Le laboratoire repose sur une machine Windows Server jouant le rôle de contrôleur de domaine, avec une machine d'attaque ou un accès RDP pour effectuer les tâches d'administration demandées. Un des walkthroughs mentionne une cible de type DC et l'usage d'un accès RDP pour se connecter avec certains comptes fournis dans les exercices. [page:1]

## Concepts clés avant la pratique

### Domaine Windows

Dans un domaine Windows, les identifiants sont centralisés dans **Active Directory**, ce qui permet une administration unifiée des utilisateurs, ordinateurs et ressources. Le serveur qui exécute les services Active Directory est appelé **Domain Controller**. [page:1][page:3]

### Groupes et OU

Le groupe qui administre normalement l'ensemble des ordinateurs et ressources du domaine est **Domain Admins**. Les comptes machine suivent la convention `NOMMACHINE$`, par exemple `TOM-PC$`. [page:1][page:3]

Les **Organizational Units** servent à regrouper logiquement utilisateurs et ordinateurs pour appliquer des politiques de manière cohérente, tandis que les groupes de sécurité servent surtout à attribuer des permissions sur des ressources. Un utilisateur peut appartenir à plusieurs groupes, mais il n'est rattaché qu'à une seule OU dans l'arborescence AD. [page:1][page:2]

## Task 2 - Windows Domains

### Q1. In a Windows domain, credentials are stored in a centralised repository called...

**Réponse :** `Active Directory` [page:1][page:3]

### Q2. The server in charge of running the Active Directory services is called...

**Réponse :** `Domain Controller` [page:1][page:3]

## Task 3 - Active Directory

### Q1. Which group normally administrates all computers and resources in a domain?

**Réponse :** `Domain Admins` [page:1][page:3]

### Q2. What would be the name of the machine account associated with a machine named TOM-PC?

**Réponse :** `TOM-PC$` [page:1][page:3]

### Q3. Suppose our company creates a new department for Quality Assurance. What type of containers should we use to group all Quality Assurance users so that policies can be applied consistently to them?

**Réponse :** `Organizational Unit` [page:1][page:3]

## Task 4 - Managing Users in AD

Cette partie demande de réorganiser les OUs et les utilisateurs pour faire correspondre l'annuaire à l'organigramme de l'entreprise. Elle introduit surtout la **delegation**, c'est-à-dire la possibilité d'accorder à un utilisateur des droits précis sur certaines OUs sans lui donner les privilèges complets d'un Domain Admin. [page:1]

Un cas d'usage présenté dans la room consiste à déléguer à **Phillip** la capacité de réinitialiser les mots de passe de certains utilisateurs de départements spécifiques. Le walkthrough récupéré montre l'usage de la commande PowerShell `Set-ADAccountPassword` pour réinitialiser le mot de passe du compte `sophie`, puis une connexion RDP avec ce compte pour lire le flag sur le bureau. [page:1][page:3]

### Commande utile

```powershell
Set-ADAccountPassword sophie -Reset -NewPassword (Read-Host -AsSecureString -Prompt 'New Password') -Verbose
```

Cette commande permet de forcer le changement du mot de passe du compte cible lorsqu'on dispose des droits délégués nécessaires. [page:1]

### Q1. What was the flag found on Sophie's desktop?

**Réponse :** `THM{thanks_for_contacting_support}` [page:1][page:3]

### Q2. The process of granting privileges to a user over some OU or other AD Object is called...

**Réponse :** `delegation` [page:1][page:3]

## Task 5 - Managing Computers in AD

Par défaut, les machines jointes au domaine sont placées dans le conteneur **Computers**, sauf les contrôleurs de domaine. La room recommande de séparer au minimum les machines en catégories **Workstations**, **Servers** et **Domain Controllers** afin de mieux segmenter l'administration et l'application des politiques. [page:1]

Dans l'exercice, il faut créer deux OUs nommées `Workstations` et `Servers`, puis déplacer les machines selon leur rôle. Le walkthrough indique qu'après réorganisation, **7** machines se trouvent dans l'OU `Workstations`, et qu'il est bien recommandé de séparer postes de travail et serveurs. [page:1][page:3]

### Q1. After organising the available computers, how many ended up in the Workstations OU?

**Réponse :** `7` [page:1][page:3]

### Q2. Is it recommendable to create separate OUs for Servers and Workstations? (yay/nay)

**Réponse :** `yay` [page:1][page:3]

## Task 6 - Group Policies

Les **Group Policy Objects (GPO)** sont des ensembles de paramètres appliqués aux OUs pour imposer une configuration cohérente aux utilisateurs ou aux ordinateurs. La room explique qu'un GPO peut contenir à la fois des paramètres orientés utilisateur et ordinateur. [page:1]

Les GPO sont distribués via le partage réseau **SYSVOL**, qui pointe par défaut vers `C:\Windows\SYSVOL\sysvol\` sur les contrôleurs de domaine. Après modification d'une GPO, la propagation peut prendre du temps, mais un `gpupdate /force` permet de forcer l'application immédiate sur une machine cible. [page:1]

### Commande utile

```cmd
gpupdate /force
```

### Cas pratiques de la room

- Création d'un GPO pour bloquer l'accès au Control Panel aux utilisateurs non IT. [page:1]
- Création d'un GPO pour verrouiller automatiquement les postes et serveurs après 5 minutes d'inactivité. [page:1]
- Liaison des GPO aux OUs concernées ou directement au domaine racine selon la portée souhaitée. [page:1]

### Q1. What is the name of the network share used to distribute GPOs to domain machines?

**Réponse :** `SYSVOL` [page:1][page:3]

### Q2. Can a GPO be used to apply settings to users and computers? (yay/nay)

**Réponse :** `yay` [page:1][page:3]

## Task 7 - Authentication Methods

Dans un domaine Windows récent, **Kerberos** est le protocole d'authentification par défaut, tandis que **NetNTLM** est conservé pour des raisons de compatibilité. La room précise qu'une version moderne de Windows n'utilise donc pas NetNTLM comme protocole préféré par défaut. [page:1][page:2]

Avec Kerberos, l'utilisateur obtient d'abord un **Ticket Granting Ticket (TGT)** auprès du **KDC**, puis utilise ce TGT pour demander des **TGS** afin d'accéder à des services spécifiques. Avec NetNTLM, l'authentification repose sur un mécanisme challenge-réponse, et le mot de passe de l'utilisateur n'est pas transmis sur le réseau. [page:1]

### Q1. Will a current version of Windows use NetNTLM as the preferred authentication protocol by default? (yay/nay)

**Réponse :** `nay` [page:1][page:3]

### Q2. When referring to Kerberos, what type of ticket allows us to request further tickets known as TGS?

**Réponse :** `Ticket Granting Ticket` [page:1][page:2][page:3]

### Q3. When using NetNTLM, is a user's password transmitted over the network at any point? (yay/nay)

**Réponse :** `nay` [page:1][page:3]

## Task 8 - Trees, Forests and Trusts

Quand plusieurs domaines partagent le même namespace, ils peuvent être organisés sous forme de **Tree**. Lorsqu'on combine plusieurs arbres avec des namespaces différents dans un même environnement Active Directory, on parle alors de **Forest**. [page:1][page:2][page:3]

Pour permettre à un utilisateur d'un domaine A d'accéder à une ressource d'un domaine B, il faut mettre en place une **trust relationship** entre les domaines. La room décrit notamment les notions de relation de confiance unidirectionnelle et la manière dont elles facilitent l'accès inter-domaines. [page:1][page:2]

### Q1. What is a group of Windows domains that share the same namespace called?

**Réponse :** `Tree` [page:1][page:3]

### Q2. What should be configured between two domains for a user in Domain A to access a resource in Domain B?

**Réponse :** `Trust Relationship` [page:1][page:2]

## Tableau récapitulatif

| Task | Question résumée | Réponse |
|---|---|---|
| 2 | Repository centralisé des credentials | `Active Directory` [page:1][page:3] |
| 2 | Serveur qui exécute AD | `Domain Controller` [page:1][page:3] |
| 3 | Groupe d'administration principal | `Domain Admins` [page:1][page:3] |
| 3 | Compte machine de TOM-PC | `TOM-PC$` [page:1][page:3] |
| 3 | Conteneur pour appliquer des politiques | `Organizational Unit` [page:1][page:3] |
| 4 | Flag de Sophie | `THM{thanks_for_contacting_support}` [page:1][page:3] |
| 4 | Délégation de privilèges sur une OU | `delegation` [page:1][page:3] |
| 5 | Machines dans Workstations | `7` [page:1][page:3] |
| 5 | Séparer serveurs et postes | `yay` [page:1][page:3] |
| 6 | Share de distribution des GPO | `SYSVOL` [page:1][page:3] |
| 6 | GPO pour users et computers | `yay` [page:1][page:3] |
| 7 | NetNTLM par défaut | `nay` [page:1][page:3] |
| 7 | Ticket pour demander des TGS | `Ticket Granting Ticket` [page:1][page:3] |
| 7 | Mot de passe transmis en NetNTLM | `nay` [page:1][page:3] |
| 8 | Groupe de domaines même namespace | `Tree` [page:1][page:3] |
| 8 | Accès entre deux domaines | `Trust Relationship` [page:1][page:2] |

## Ce qu'il faut retenir

Cette room est surtout une **base solide** pour comprendre la structure logique d'un environnement Active Directory avant de passer à l'attaque ou à la défense. Elle est particulièrement utile pour préparer des rooms plus orientées pentest AD, car elle pose les briques essentielles : OUs, groupes, GPO, Kerberos, NetNTLM, arbres, forêts et trusts. [web:20][page:1][page:2]

Pour un profil orienté pentest, les points les plus importants à mémoriser sont la délégation sur les OUs, le rôle critique des Domain Controllers, le fonctionnement de Kerberos, la présence éventuelle de NetNTLM, ainsi que l'importance des relations de confiance entre domaines. Ces notions servent directement de base à des techniques plus avancées comme l'énumération AD, le Kerberoasting, l'abus de délégation ou l'exploitation des trusts inter-domaines. [web:20][page:2]

## Notes Obsidian

- **Tags** : `#TryHackMe` `#ActiveDirectory` `#Windows` `#AD` `#Kerberos` `#GPO` `#BlueTeam` `#RedTeam` `#Pentest`
- **Difficulté ressentie** : facile, très bonne room d'introduction avant des labs comme Attacktive Directory ou des environnements AD plus offensifs. [page:2][web:20]
- **Compétences travaillées** : administration AD de base, organisation des OUs, délégation, GPO, authentification Windows, compréhension des trusts. [page:1][page:2]
