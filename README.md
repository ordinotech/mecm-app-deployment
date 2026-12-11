# MECM : déploiement d'une application avec Configuration Manager

Laboratoire d'installation de Microsoft Endpoint Configuration Manager (MECM, anciennement SCCM) en site principal autonome, de la préparation du domaine jusqu'au déploiement d'une application sur un poste client. Le parc est volontairement petit (un contrôleur de domaine, un serveur de site, un poste Windows), mais la chaîne est celle d'une vraie installation : Active Directory, SQL Server, découverte des ressources, installation du client, collections, puis distribution du contenu.

Le document suit l'ordre réel des opérations. Chaque étape dit ce qui est fait, pourquoi, et ce qui prouve que ça a fonctionné. Les étapes pour lesquelles aucune capture n'existe sont signalées comme telles.

## Objectifs

- Préparer un domaine Active Directory exploitable par MECM (schéma étendu, conteneur `System Management`, compte de service).
- Installer les composants d'infrastructure : ADK, Windows PE, SQL Server 2022, SSRS.
- Mettre en place un site principal autonome (code `SA1`) et ouvrir la console.
- Configurer l'administration, les limites, les méthodes de découverte et le client.
- Regrouper utilisateurs et ordinateurs dans des collections, y poser une fenêtre de maintenance.
- Déployer une application MSI (Notepad++) et vérifier l'installation depuis le Software Center.

## Prérequis

| Élément | Détail |
|---|---|
| Hyperviseur | VMware Workstation, trois machines virtuelles |
| Système serveur | Windows Server 2022 (contrôleur de domaine et serveur MECM) |
| Système client | Windows en poste de travail, joint au domaine |
| MECM | Version d'évaluation, branche *baseline* 2403 |
| Base de données | SQL Server 2022 (évaluation) et SQL Server Reporting Services |
| Outils de déploiement | Windows ADK et module complémentaire Windows PE, versions compatibles avec la version de MECM |
| Application à déployer | Paquet MSI de Notepad++ 8.8.8 (x86) |
| Ressources conseillées pour le serveur MECM | 4 vCPU, 8 Go de RAM, 150 Go de disque (la machine de la capture 4 compte seulement 4 Go de RAM, ce qui rend l'installation lente) |

Les logiciels sont tous disponibles en évaluation. Il vaut mieux tout télécharger avant de commencer, puisque certaines machines n'auront pas accès à Internet.

## Architecture

| Machine | Rôle | Adresse IP |
|---|---|---|
| DC01 | Contrôleur de domaine : Active Directory et DNS, domaine `testm.lan` | 192.168.73.172 |
| MECM | Serveur de site : SQL Server, SSRS, IIS, WSUS, MECM (code de site `SA1`) | 192.168.73.173 |
| WIN11 (VM `Client1`) | Poste géré : client MECM, Software Center | Même réseau, `192.168.73.0/24` |

Passerelle `192.168.73.2`, DNS de toutes les machines : `192.168.73.172` (le contrôleur de domaine).

### Choisir le type de site

MECM propose trois types de site. Le site d'administration centrale (CAS) ne gère aucun client directement et sert à superviser plusieurs sites principaux. Un site secondaire se rattache à un site principal pour des postes distants à faible bande passante. Le site principal autonome gère à lui seul ses clients et contient tous les rôles. C'est le choix de ce labo : un seul serveur, aucune réplication à comprendre ni à dépanner.

## 1. Préparation du domaine et des machines

**Pourquoi.** MECM ne fonctionne pas sans Active Directory. Il y trouve les utilisateurs et les ordinateurs, et il y publie les informations de son site pour que les clients retrouvent leur serveur. Le DNS du domaine doit donc être le DNS de toutes les machines, sinon la jonction au domaine échoue.

Le contrôleur `DC01` porte le domaine `testm.lan` (Windows Server 2022, 2 Go de RAM, rôle AD DS et DNS).

![Gestionnaire de serveur sur DC01 : nom, domaine testm.lan et adresse IP](images/001-dc01-serveur-local.png)

Dans l'annuaire, quatre unités d'organisation sont créées : `Comptes de service`, `Groupes`, `Utilisateurs` et `Workstation`. Le compte `sqlservice` (dossier `Comptes de service`) est celui sous lequel tournera SQL Server. Son mot de passe n'expire jamais : un mot de passe expiré empêcherait le service SQL de démarrer.

![Propriétés du compte sqlservice dans Utilisateurs et ordinateurs Active Directory](images/002-compte-sqlservice.png)

Un compte de service dédié évite de faire tourner SQL Server avec un compte personnel ou avec l'administrateur du domaine. Les groupes (`SQLadmins`, `SCCM Admins`) servent à donner des droits à plusieurs personnes sans toucher à chaque compte.

Le serveur `MECM` reçoit une adresse statique. Le DNS préféré pointe vers le contrôleur de domaine.

![Configuration IPv4 statique du serveur MECM](images/003-ip-statique-mecm.png)

Avant la jonction, la machine est encore dans un groupe de travail (`WORKGROUP`) :

![Serveur MECM avant la jonction au domaine : groupe de travail, 4 Go de RAM](images/004-mecm-groupe-de-travail.png)

Côté client, la résolution DNS et la connectivité sont contrôlées avant de joindre le domaine. Quelques délais d'attente apparaissent avant la réponse, puis `dc01.testm.lan` est résolu vers `192.168.73.172`.

![ping et nslookup depuis le poste client vers le contrôleur de domaine](images/005-client-ping-nslookup.png)

Le poste rejoint ensuite le domaine `TESTM` avec le compte administrateur du domaine.

![Jonction du poste client au domaine TESTM](images/006-client-jonction-domaine.png)

Un instantané (snapshot) de chaque machine est pris avant d'installer MECM. L'installation dure longtemps et un prérequis manquant peut obliger à tout reprendre : revenir en arrière en quelques secondes vaut largement l'espace disque.

## 2. Windows ADK et module Windows PE

**Pourquoi.** L'ADK (Assessment and Deployment Kit) contient les outils que MECM utilise pour manipuler les images Windows (DISM, USMT). Le module Windows PE fournit le mini-système en mémoire sur lequel MECM démarre un poste vierge pour un déploiement de système d'exploitation. L'installation de MECM échoue si l'un des deux manque, et leur version doit correspondre à celle de MECM.

L'ADK est installé avec *Deployment Tools* et *User State Migration Tool*, dans le chemin par défaut :

![Installation de l'ADK en cours](images/007-adk-installation.png)

Puis le module complémentaire Windows PE, qui reste longtemps sur l'étape d'acquisition des fichiers (environ 3,8 Go) :

![Installation du module complémentaire Windows PE](images/008-winpe-installation.png)

Le contrôle se fait dans *Programmes et fonctionnalités* : les deux composants apparaissent, en version 10.1.26100.

![Programmes et fonctionnalités : ADK et module Windows PE installés](images/009-adk-winpe-installes.png)

## 3. Conteneur System Management dans Active Directory

**Pourquoi.** À l'installation, MECM publie dans l'annuaire le code de site, le point de gestion et les limites. Pour que les clients du domaine retrouvent automatiquement leur serveur, un conteneur doit exister et le compte ordinateur du serveur MECM doit pouvoir y écrire. Sans lui, la vérification des prérequis bloque l'installation.

Depuis `DC01`, avec ADSI Edit, un objet de classe `container` nommé `System Management` (orthographe exacte, avec l'espace) est créé sous `CN=System`.

![ADSI Edit : conteneur System Management sous CN=System](images/010-adsi-system-management.png)

Le compte ordinateur `MECM$` reçoit le contrôle total, avec la portée *Cet objet et tous les descendants*. Ce dernier réglage est indispensable : MECM crée des objets sous le conteneur, pas dedans seulement.

![Autorisations de System Management : MECM$ en contrôle total sur l'objet et ses descendants](images/011-system-management-droits.png)

## 4. Droit d'ouvrir une session en tant que service

**Pourquoi.** Un compte qui exécute un service Windows doit posséder ce droit. `sqlservice` fera tourner SQL Server (étape 6) : on le lui accorde à l'avance, dans la stratégie de sécurité locale du serveur MECM, pour éviter un service qui refuse de démarrer.

![Stratégie de sécurité locale : Ouvrir une session en tant que service avec TESTM\sqlservice](images/012-droit-session-service.png)

## 5. Extension du schéma Active Directory

**Pourquoi.** Le schéma décrit les types d'objets que l'annuaire accepte. MECM y ajoute ses propres classes et attributs. L'opération est irréversible dans une forêt, ce qui justifie le snapshot du contrôleur de domaine pris plus tôt, et elle exige un compte membre de *Schema Admins* (le compte administrateur du domaine racine l'est par défaut).

L'outil `extadsch.exe` se trouve dans `SMSSETUP\BIN\X64` du média MECM. Il est copié dans un dossier de travail avec les trois bibliothèques dont il dépend (`mfc140.dll`, `vcruntime140.dll`, `vcruntime140_1.dll`), de façon à pouvoir s'exécuter même sur une machine qui ne les possède pas.

![Dossier X64 d'origine et dossier de travail contenant extadsch.exe et les trois DLL](images/013-extension-schema-fichiers.png)

Le résultat se lit dans `C:\ExtADSch.log` : la dernière ligne doit annoncer que le schéma a été étendu avec succès. Sans cette ligne, inutile de poursuivre.

## 6. SQL Server 2022

**Pourquoi.** SQL Server est la base de MECM : inventaire, applications, collections et stratégies y sont stockés. Seul le moteur de base de données (*Database Engine Services*) est installé, ce qui limite la mémoire consommée et la surface d'attaque. Les points critiques de l'assistant :

- **Collation** : `SQL_Latin1_General_CP1_CI_AS`, exigée par MECM. Un autre classement bloque l'installation de MECM et ne se corrige pas sans tout réinstaller. Elle se choisit avant de cliquer sur *Install*.
- **Authentification Windows** : MECM se connecte à SQL avec des comptes Windows, pas avec `sa`.
- **Comptes de service** : le moteur et l'agent tournent sous `TESTM\sqlservice`.
- **Administrateurs SQL** : l'administrateur du domaine, le groupe `SQLadmins`, `sqlservice` et l'administrateur local du serveur.
- Instance par défaut (`MSSQLSERVER`).

L'installation se termine sans erreur : moteur de base de données, SQL Browser et SQL Writer indiquent « Succeeded ».

![Fin de l'installation de SQL Server 2022](images/014-sql-installation-terminee.png)

Dans la console des services, `SQL Server (MSSQLSERVER)` est démarré en automatique avec le compte `TESTM\sqlservice`.

![Services Windows : SQL Server démarré sous TESTM\sqlservice](images/015-sql-service-demarre.png)

## 7. SQL Server Reporting Services (SSRS)

**Pourquoi.** SSRS fournit les rapports de MECM (inventaire, conformité, usage). Depuis SQL Server 2017, il s'installe séparément du moteur, ce qui explique qu'il n'ait pas été coché à l'étape précédente.

Dans *Report Server Configuration Manager*, la connexion à l'instance `MECM\SSRS` aboutit et le service de rapports est démarré.

![Report Server Configuration Manager : instance SSRS démarrée](images/016-ssrs-report-server.png)

Pour exploiter réellement les rapports, il faudrait encore créer la base du serveur de rapports, définir l'URL web et ajouter le rôle *Reporting services point* dans MECM. Ce n'est pas nécessaire pour la suite et n'a pas été fait.

## 8. Étapes sans capture : SSMS, mémoire de SQL, rôles Windows

Ces trois étapes précèdent l'installation de MECM. Elles ne sont pas illustrées, mais le site ne passe pas la vérification des prérequis sans elles.

### SSMS et limite de mémoire de SQL

**Pourquoi.** SQL Server Management Studio est l'interface graphique de SQL Server. Elle sert ici à vérifier que la base répond et à régler un paramètre critique : par défaut, SQL réserve presque toute la RAM disponible, ce qui étouffe Windows, IIS et MECM sur la même machine.

1. Lancer l'installeur de SSMS 21. Dans *Workloads*, ne garder que *SSMS Core Components*, puis *Install*.
2. Ouvrir SSMS. Dans la fenêtre de connexion : serveur `MECM`, authentification Windows, case *Trust Server Certificate* cochée (le certificat de SQL est auto-signé), puis *Connect*.
3. Clic droit sur le serveur > *Properties* > page *Memory*.
4. Régler *Maximum server memory (in MB)* sur une valeur raisonnable, puis *OK*. Avec 8 Go de RAM, environ 4096 Mo (la moitié) laisse de la place à Windows, IIS, WSUS et MECM. Avec 4 Go, 2048 Mo.

MECM peut afficher un avertissement de mémoire SQL faible à la vérification des prérequis. En laboratoire, il est acceptable.

### Rôles et fonctionnalités Windows

**Pourquoi.** MECM n'est pas autonome : IIS publie ses services web (point de gestion, point de distribution), BITS et RDC permettent aux clients de télécharger en arrière-plan et de ne transférer que les différences, WSUS est le moteur des mises à jour que MECM pilote. WSUS est branché sur SQL Server plutôt que sur la base interne (WID) pour centraliser les données.

Dans le Gestionnaire de serveur, *Gérer > Ajouter des rôles et fonctionnalités* (installation basée sur un rôle ou une fonctionnalité, serveur `MECM`) :

1. **WSUS** : cocher *Windows Server Update Services*. Dans les services de rôle, cocher *WSUS Services* et *SQL Server Connectivity* (et non *WID Connectivity*). Emplacement du contenu : `C:\WSUS`. Instance de base de données : `localhost` (ou `MECM`), puis *Check connection*, qui doit répondre « Successfully connected to server ».
2. **IIS** : dans *Application Development*, cocher *.NET Extensibility 3.5 et 4.8*, *ASP.NET 3.5 et 4.8*, *ISAPI Extensions* et *ISAPI Filters*. Dans *Management Tools*, cocher *IIS Management Console* et *IIS 6 Management Compatibility* avec ses quatre sous-options (Metabase, Management Console, Scripting Tools, WMI).
3. **Fonctionnalités** : cocher *Background Intelligent Transfer Service (BITS)* et *Remote Differential Compression*, et vérifier que .NET Framework 4.8 et les outils d'administration de serveur distant sont présents.
4. Lancer l'installation. À la fin, l'écran de résultats indique que WSUS demande une configuration supplémentaire : cliquer sur *Launch Post-Installation tasks* et attendre la fin.

Vérification : les rôles IIS et WSUS apparaissent dans le Gestionnaire de serveur sans erreur, et le dossier `C:\WSUS` existe. Un instantané « Prérequis OK » est pris à ce stade.

## 9. Installation de MECM et première ouverture de la console

**Pourquoi.** Le site principal autonome (code `SA1`) regroupe tous les rôles sur un seul serveur. Le code de site, trois caractères, est unique dans la hiérarchie et ne se change plus ensuite. Il sert aussi de paramètre à l'installation du client (`SMSSITECODE=SA1`). Le point de connexion de service (lien avec le cloud Microsoft pour les mises à jour de MECM) est ignoré : inutile ici, et il peut être ajouté plus tard.

Procédure suivie (sans capture) :

1. Dans le dossier du média MECM décompressé, lancer `splash.hta` en administrateur et choisir *Install*.
2. Cocher *Use typical installation options for a stand-alone primary site*, choisir l'édition d'évaluation, accepter les licences.
3. Pour les fichiers requis, choisir de les télécharger dans un dossier (le serveur doit avoir accès à Internet).
4. Renseigner le code de site `SA1` et un nom de site.
5. *Service Connection Point* : *Skip this for now*.
6. Attendre la vérification des prérequis, puis l'installation (environ 25 minutes). Quand « Core setup has completed » s'affiche, fermer l'assistant.

Si la vérification des prérequis échoue, le message nomme le composant fautif : schéma non étendu, conteneur absent, SQL mal configuré, rôle IIS manquant. Les journaux utiles sont `C:\ConfigMgrPrereq.log` et `C:\ConfigMgrSetup.log`. On corrige puis on clique sur *Run check*, sans refaire toute l'installation. Vérification : le dossier `C:\Program Files\Microsoft Configuration Manager` existe et la console est installée. Un instantané « MECM installé » est pris avant la partie suivante.

La console s'ouvre depuis le menu Démarrer :

![Recherche de la console Configuration Manager dans le menu Démarrer](images/017-ouverture-console.png)

Elle se présente en quatre espaces de travail : *Assets and Compliance* (utilisateurs, appareils, collections), *Software Library* (applications), *Monitoring* et *Administration* (droits, limites, découverte).

## 10. Gestion des administrateurs

**Pourquoi.** MECM possède son propre modèle de droits, distinct de celui de Windows. Être administrateur du serveur ne suffit pas pour utiliser la console : il faut être déclaré *Administrative User*. Passer par un groupe permet d'ajouter ou de retirer un administrateur en modifiant seulement l'appartenance au groupe dans Active Directory.

Procédure (sans capture de l'ajout) :

1. Dans Active Directory, créer le groupe `SCCM Admins` et y ajouter `test.user`.
2. Dans la console : *Administration > Overview > Security > Administrative Users*. Au départ, seul l'administrateur du site est listé.
3. Ruban : *Add User or Group*. Avec *Browse*, choisir `TESTM\SCCM Admins`.
4. Sous *Assigned security roles*, *Add…* puis cocher *Full Administrator*. Garder *All instances of the objects that are related to the assigned security roles*, puis *OK*.

Le rôle *Full Administrator* donne tous les droits sur tous les objets. MECM propose aussi des rôles limités (*Application Administrator*, *Read-only Analyst*…) pour le moindre privilège.

**Test.** Une session ouverte sur le serveur avec `test.user` (la commande `whoami` renvoie `testm\test.user`) donne accès à la console avec ses espaces de travail : le droit passe bien par le groupe.

![Console MECM ouverte par test.user, whoami dans PowerShell](images/018-test-administrateur-console.png)

## 11. Limites, groupes de limites et méthodes de découverte

**Pourquoi des limites.** Une limite est un emplacement réseau (sous-réseau IP, site Active Directory). Un groupe de limites relie ces emplacements à des serveurs MECM. Au démarrage, un client est situé grâce à sa limite pour deux raisons : être affecté au bon site (*site assignment*) et savoir quel serveur utiliser pour télécharger ses logiciels. Un client sans limite correspondante ne trouve pas de contenu.

Procédure (seul le résultat est visible, dans l'arborescence de l'espace *Administration* à gauche de la capture suivante) :

1. *Administration > Hierarchy Configuration > Boundaries*, clic droit > *Create Boundary*. Description `Test Boundary`, type *Active Directory site*, puis *Browse* et choix de `Default-First-Site-Name`.
2. *Boundary Groups*, clic droit > *Create Boundary Group*. Nom `Test Boundary group`, onglet *General* : *Add…* et ajout de la limite.
3. Onglet *References* : cocher *Use this boundary group for site assignment* et choisir le site `SA1`. Sous *Site system servers*, ajouter le serveur `MECM`.

Vérification : une ligne `Default-First-Site-Name` de type *Active Directory site* dans *Boundaries*, et le groupe référence bien le serveur MECM.

Côté découverte, la configuration est la suivante :

- **Forest Discovery** : activée, avec création automatique des limites pour les sites AD et les sous-réseaux IP, planifiée toutes les heures, puis *Run Forest Discovery Now*.
- **Group Discovery** : activée, avec un emplacement `Test` couvrant le domaine `testm` (recherche récursive, compte d'ordinateur du serveur de site).
- **System Discovery** : activée sur `LDAP://DC=testm,DC=lan`, avec l'option de ne découvrir que les ordinateurs connectés au domaine dans les 90 derniers jours (pour éviter les ordinateurs fantômes). En labo, la découverte complète et la découverte delta toutes les 5 minutes permettent de voir vite les résultats.
- **User Discovery** : activée sur le même conteneur LDAP.

**Pourquoi la découverte.** À l'installation, MECM ne connaît aucun ordinateur ni utilisateur. Les méthodes de découverte vont les chercher dans Active Directory : sans elles, impossible de constituer des collections utiles. La *Heartbeat Discovery* est différente, c'est le client lui-même qui signale périodiquement qu'il est vivant.

Cinq méthodes sont actives sur le site `SA1` : forêts, groupes, systèmes, utilisateurs et pulsations. Seule la découverte réseau reste désactivée.

![Méthodes de découverte : forêts, groupes, systèmes et utilisateurs activés, réseau désactivé](images/019-methodes-de-decouverte.png)

Résultat dans *Assets and Compliance > Devices* : sept appareils, dont `DC01`, `MECM` et `WIN11`. La colonne *Client* indique « Non », ce qui est normal puisque l'agent n'est pas encore installé.

![Appareils découverts : WIN11, DC01 et MECM sans client](images/020-appareils-decouverts.png)

## 12. Installation du client MECM

**Pourquoi.** Le client est l'agent installé sur chaque poste : il reçoit les stratégies, installe les logiciels et remonte l'inventaire. Il n'existe sur aucun poste tant qu'on ne l'y installe pas, d'où le « Non » de l'étape précédente.

Le dossier `Client` est copié depuis le partage du site (`\\MECM\SMS_SA1`, le nom du partage étant `SMS_` suivi du code de site) vers `C:\` sur le poste, avec l'outil de lecture de journaux `CMTrace` du dossier `tools`.

![Copie du dossier Client depuis le partage du serveur MECM](images/021-copie-dossier-client.png)

L'installation se lance depuis une invite de commandes administrateur :

```
cd C:\Client
ccmsetup.exe /mp:MECM /logon SMSSITECODE=SA1 FSP=MECM
```

`/mp` désigne le point de gestion à contacter, `SMSSITECODE` le site auquel s'affecter, `FSP` le point d'état de secours où remonter les erreurs. Le processus `ccmsetup.exe` tourne ensuite plusieurs minutes, visible dans le Gestionnaire des tâches.

![Commande ccmsetup et processus ccmsetup.exe dans le Gestionnaire des tâches](images/022-ccmsetup-execution.png)

L'agent a bien été installé : l'élément *Configuration Manager* apparaît dans le Panneau de configuration.

![Panneau de configuration du poste avec l'élément Configuration Manager](images/023-panneau-configuration-manager.png)

Ses propriétés listent les cycles d'actions (récupération de la stratégie machine, évaluation des déploiements d'applications, inventaires). Le cycle *Machine Policy Retrieval & Evaluation Cycle* est celui qu'on relance quand une application n'apparaît pas.

![Propriétés de Configuration Manager : onglet Actions](images/024-actions-client.png)

Quelques minutes plus tard, dans la console, `WIN11` passe à *Client = Oui*.

![WIN11 avec client installé dans la liste des appareils](images/025-client-actif-console.png)

En cas d'échec, l'ordre des vérifications est : DNS du poste, accès à `\\MECM\SMS_SA1`, limites et groupes de limites, puis lecture de `C:\Windows\ccmsetup\Logs\ccmsetup.log` avec CMTrace.

### Installation par poussée (client push)

L'installation automatique depuis le serveur est ici préparée côté console, dans les propriétés du site : poussée automatique activée pour les serveurs et les postes de travail, jamais sur les contrôleurs de domaine.

![Client Push Installation : types de systèmes ciblés](images/026-client-push-parametres.png)

Un compte d'installation est déclaré. Il doit appartenir au groupe local *Administrateurs* de la machine cible.

![Compte d'installation de la poussée : TESTM\Administrateur](images/027-client-push-compte.png)

### Variante par stratégie de groupe (sans capture, non appliquée)

Plutôt que de déclarer un compte d'installation, on peut donner au serveur MECM les droits d'administrateur local sur les postes par une GPO liée à l'unité d'organisation `Workstation`, dans laquelle `WIN11` est placé. C'est plus propre à grande échelle : le serveur ouvre alors une session administrateur sur chaque poste sans qu'on le configure à la main.

1. Dans `gpmc.msc`, clic droit sur l'OU `Workstation` > *Créer un objet GPO dans ce domaine, et le lier ici*, nom `Stratégie MECM clients`.
2. Modifier la GPO : *Configuration ordinateur > Préférences > Paramètres du Panneau de configuration > Utilisateurs et groupes locaux*.
3. *Nouveau > Groupe local*, action *Mettre à jour*, groupe *Administrateurs (intégré)*.
4. *Ajouter…* et saisir le compte ordinateur du serveur : `testm\MECM$` (avec le `$` final).
5. Sur le poste : `gpupdate /force`, puis redémarrage.

Les GPO « Préférences » appliquent un réglage sans empêcher de le modifier ensuite. Cette variante n'a pas été mise en place ici, et la poussée n'est de toute façon pas testée puisque le client a été installé à la main.

## 13. Collections d'utilisateurs

**Pourquoi.** Une collection est un regroupement d'utilisateurs ou d'appareils qui sert de cible : déploiement d'applications, rôles, fenêtres de maintenance. Il en existe de quatre natures : les collections par défaut (identifiants en `SMS`, non modifiables), les collections statiques (membres ajoutés à la main), les collections dynamiques (alimentées par une requête planifiée) et les collections qui incluent ou excluent le contenu d'autres collections. Quatre types de règles d'adhésion existent : directe, requête, inclusion, exclusion.

La collection `collection utilisateurs ADirect` est limitée à *All Users*. La **collection limitante** fixe le réservoir dans lequel on peut choisir des membres : une collection ne contient jamais plus que sa limitante. Trois règles directes sont créées, sur l'administrateur, `sqlservice` et `test.user`. La recherche des ressources utilise la classe *User Resource*, l'attribut *Name* et le caractère générique `%` (qui signifie « tout » dans les recherches MECM).

![Assistant de création : règles d'adhésion directes pour les utilisateurs](images/028-collection-utilisateurs-regles.png)

Juste après la création, la collection affiche 0 membre : l'appartenance est évaluée selon une planification (ici une mise à jour complète tous les 7 jours), ou à la demande.

![Liste des collections d'utilisateurs : collection ADirect à 0 membre](images/029-collections-utilisateurs-liste.png)

Une mise à jour manuelle de l'adhésion est lancée, avec confirmation :

![Confirmation de la mise à jour de l'adhésion](images/030-mise-a-jour-adhesion.png)

Les trois membres apparaissent ensuite.

![Collection d'utilisateurs ADirect avec 3 membres](images/031-collection-utilisateurs-membres.png)

Retirer ou ajouter un utilisateur se fait de deux manières : depuis les propriétés de la collection (onglet des règles d'adhésion) ou depuis l'objet lui-même (clic droit sur l'utilisateur, ajout à une collection existante). Dans les deux cas MECM crée ou supprime une règle directe.

## 14. Collection d'ordinateurs et fenêtre de maintenance

**Pourquoi.** Une collection d'appareils cible des machines, alors qu'une collection d'utilisateurs cible des personnes, quel que soit leur poste. La limitante *All Systems* permet de choisir parmi tous les ordinateurs découverts à l'étape 11 : si la découverte n'a pas tourné, la liste est vide.

La collection `Test Collection pour ordinateurs direct` reçoit, par règle directe (classe *System Resource*, attribut *Name*), les trois machines `DC01`, `MECM` et `WIN11`.

![Sélection des ressources : DC01, MECM et WIN11 comme membres directs](images/032-collection-ordinateurs-regle.png)

Après mise à jour de l'adhésion, elle compte trois membres.

![Liste des collections d'appareils : Test Collection pour ordinateurs direct à 3 membres](images/033-collection-ordinateurs-liste.png)

Une fenêtre de maintenance est ensuite posée sur cette collection. Elle définit les créneaux pendant lesquels MECM peut installer des logiciels ou des mises à jour, et redémarrer, sur ses membres. Ici, elle s'applique à tous les déploiements et se répète une fois par semaine.

![Fenêtre de maintenance de la collection : hebdomadaire, tous les déploiements](images/034-fenetre-de-maintenance.png)

Un déploiement obligatoire (*Required*) planifié hors de la fenêtre n'est exécuté qu'à son ouverture. C'est le piège classique quand une installation « ne part pas » : soit on teste en mode *Available*, soit on retire la fenêtre pendant le test.

## 15. Déploiement d'une application : Notepad++

MECM propose deux méthodes : les paquets (copie de fichiers et ligne de commande, sans notion de détection) et les applications (modèle récent, avec méthode de détection, conditions d'installation, désinstallation intégrée et affichage dans le Software Center). Le labo utilise les applications.

### Dossier source partagé

**Pourquoi.** MECM n'installe pas directement depuis le disque du serveur : il lui faut un chemin réseau (UNC) d'où copier le contenu vers ses points de distribution. Le dossier doit donc être partagé et lisible par le compte ordinateur du site. Un sous-dossier par logiciel évite de mélanger les fichiers d'installation.

Un dossier `C:\Logiciel` est partagé, avec un sous-dossier `notepad` qui contient le MSI. Le partage donne la lecture à *Tout le monde* : MECM n'a besoin que de lire, et en production on restreint toujours au minimum.

![Partage avancé du dossier Logiciel et autorisations en lecture](images/035-partage-logiciel.png)

Depuis le poste client, `\\MECM\Logiciel` s'ouvre et affiche le sous-dossier de l'application.

![Dossier partagé Logiciel vu depuis le poste client](images/036-partage-depuis-client.png)

### Création de l'application

L'assistant lit le MSI et renseigne seul le nom, la version, la ligne d'installation et le code produit. C'est plus sûr qu'une saisie manuelle : le code produit (GUID) est propre à chaque version. Le récapitulatif confirme chaque élément : informations générales, type de déploiement (Windows Installer, fichier MSI), contenu `\\MECM\Logiciel\notepad`, ligne d'installation `msiexec /i … /q`, méthode de détection par code produit et comportement *Install for system*.

![Fin de l'assistant de création de l'application Notepad++ 8.8.8 (x86)](images/037-application-creee.png)

Les propriétés générales de l'application sont ensuite contrôlées.

![Propriétés de l'application Notepad++ 8.8.8 (x86)](images/038-application-proprietes.png)

### Vérification du type de déploiement

C'est la partie qui décide du succès. Le type de déploiement est ouvert onglet par onglet :

- **Content** : emplacement des fichiers source et option de déploiement pour un point de distribution voisin. La désinstallation utilise le même contenu que l'installation.

![Onglet Contenu du type de déploiement](images/039-type-deploiement-contenu.png)

- **Programs** : commande d'installation `msiexec /i "npp.8.8.8.installer.x86.en-us.msi" /q` et commande de désinstallation `msiexec /x {code produit} /q`. Le `/q` rend l'installation silencieuse, indispensable pour un déploiement sans intervention.

![Onglet Programmes : commandes d'installation et de désinstallation](images/040-type-deploiement-programmes.png)

- **Requirements** : une condition sur le système d'exploitation est ajoutée (appareil, système d'exploitation, opérateur *One of*, Windows 10 et Windows 11). MECM n'installe que sur les machines qui la satisfont, les autres sont ignorées sans erreur.

![Onglet Spécifications : règle sur le système d'exploitation, versions de Windows 10 et 11](images/041-type-deploiement-conditions.png)

La **méthode de détection** (code produit MSI) est tout aussi importante : MECM l'évalue avant l'installation, pour ne pas réinstaller un logiciel déjà présent, et après, pour savoir si l'installation a réussi. Sans détection correcte, un déploiement réussi peut être signalé en échec.

### Distribution du contenu et déploiement

**Pourquoi.** Distribuer copie les fichiers du dossier source vers un point de distribution, le serveur depuis lequel les clients téléchargent. Déployer associe ensuite l'application à une collection : seuls les membres la reçoivent.

L'assistant *Déploiement logiciel* cible ici la collection d'utilisateurs `collection utilisateurs ADirect`, avec distribution automatique du contenu pour les dépendances.

![Assistant de déploiement : sélection de la collection d'utilisateurs](images/042-deploiement-collection.png)

L'action est *Installer* et l'objet *Disponible* : l'utilisateur décide du moment depuis le Software Center. Le mode *Required* installerait seul, selon la planification et la fenêtre de maintenance éventuelle.

![Paramètres de déploiement : action Installer, objet Disponible](images/043-deploiement-parametres.png)

L'assistant se termine avec succès. Le récapitulatif indique 3 membres dans la collection cible.

![Fin de l'assistant de déploiement logiciel](images/044-deploiement-termine.png)

Dans *Monitoring > Distribution Status > Content Status*, l'application apparaît avec une distribution réussie (1 opération réussie, 100 % de conformité). C'est la condition pour que le poste puisse télécharger le contenu.

![État du contenu : Notepad++ 8.8.8 (x86) distribué avec succès](images/045-etat-du-contenu.png)

**Test client.** Sur le poste, le Software Center affiche Notepad++ dans l'onglet *Applications*.

![Software Center : Notepad++ 8.8.8 (x86) disponible](images/046-software-center.png)

Après *Install*, la notification « Installation complete » confirme l'installation, et la page de l'application propose désormais *Uninstall*.

![Software Center : installation terminée](images/047-installation-terminee.png)

Notepad++ figure dans la liste « Récemment ajouté » du menu Démarrer, à côté du Software Center.

![Menu Démarrer : Notepad++ récemment ajouté](images/048-menu-demarrer.png)

Et le logiciel se lance.

![Notepad++ ouvert sur le poste client](images/049-notepad-lance.png)

## Écarts par rapport à la procédure de référence

Quelques choix diffèrent de ce qu'une installation « de manuel » ferait, sans conséquence sur le résultat :

- L'application déployée est Notepad++ 8.8.8 (x86) en MSI plutôt qu'un archiveur. Seul le MSI compte : son code produit sert à la détection comme à la désinstallation.
- Le déploiement vise une collection d'**utilisateurs** (en mode *Disponible*) et non une collection d'ordinateurs. Un déploiement utilisateur s'affiche dans le Software Center de la session de l'utilisateur concerné, qui doit avoir été découvert. La fenêtre de maintenance de la collection d'ordinateurs ne s'applique donc pas à cette installation.
- La poussée du client est configurée côté console, mais le client a été installé manuellement ; la stratégie de groupe qui donne les droits d'administrateur local au serveur n'a pas été créée.
- Les noms réels sont `DC01`, `MECM` et `WIN11` (machine virtuelle `Client1`), avec le réseau `192.168.73.0/24`.

## Journaux utiles

| Journal | Machine | Contenu |
|---|---|---|
| `C:\ConfigMgrPrereq.log`, `C:\ConfigMgrSetup.log` | Serveur MECM | Prérequis et installation du site |
| `C:\ExtADSch.log` | Machine qui lance `extadsch` | Résultat de l'extension du schéma |
| `C:\Windows\ccmsetup\Logs\ccmsetup.log` | Client | Installation du client |
| `C:\Windows\CCM\Logs\AppEnforce.log`, `AppDiscovery.log` | Client | Installation et détection des applications |
| `distmgr.log` (dossier `Logs` de MECM) | Serveur MECM | Distribution du contenu vers les points de distribution |

Tous se lisent avec `CMTrace`, dans le dossier `tools` du partage `SMS_SA1`.

## Bilan

L'installation tient en une série de prérequis qui s'enchaînent, puis en une chaîne d'objets qui se préparent les uns les autres. Trois points ressortent.

**1. MECM est une chaîne de prérequis, et le moindre maillon faible casse la suite.** Schéma étendu, conteneur `System Management` avec les droits sur `MECM$` pour les descendants, collation SQL exacte, compte de service avec le droit de session de service, ADK et Windows PE compatibles : aucun n'est optionnel, et la plupart s'oublient jusqu'à ce que la vérification des prérequis les nomme. Les snapshots et la lecture des journaux (`ConfigMgrPrereq.log`) sont ce qui évite de tout recommencer.

**2. Rien ne se cible sans découverte, et rien ne se déploie sans collection.** Les méthodes de découverte remplissent la base depuis Active Directory, les limites situent les clients sur le réseau, les collections (avec leur limitante et leur évaluation planifiée) définissent la cible. Un « 0 membre » juste après la création, une liste vide dans l'assistant ou une application qui n'apparaît pas viennent presque toujours d'un maillon de cette chaîne qui n'a pas encore tourné.

**3. Une application MECM, c'est un contenu à distribuer et une méthode de détection, pas seulement un installeur.** Le chemin UNC source, la distribution vers le point de distribution (vérifiée dans *Content Status*), la commande silencieuse, le code produit utilisé pour détecter et désinstaller, les conditions sur le système d'exploitation : c'est cet ensemble qui fait qu'un déploiement aboutit dans le Software Center, ou qu'il échoue sans bruit.
