User Story : 

Identification :
001

Titre :
Envoie de mail suite à un refus d’absence

Valeurs métier : 
7

Description : 
En tant qu’utilisateur

Je veux recevoir un mail de rappel 
 
Afin d’être notifié que ma demande d’absence à été refuser


Règle de gestion :
Le mail doit être envoyé automatiquement à l’utilisateur ciblé lors d’un refus de demande d’absence
	

Critère d'acceptation :
Après la création d’une demande d’absence, quand celle-ci sera refusée, l’utilisateur devra recevoir un mail avec un template et comporter les informations tels que: le nom de l’utilisateur, le motif d’absence, les dates de début et de fin de la demande.


------------------------------------------------------------------------------------------------------------------------------------------------------


User Story : 

Identification :
002

Titre :
 Envoie de mail suite à une validation d’absence

Valeurs métier : 
7

Description : 
En tant qu’utilisateur

Je veux recevoir un mail de rappel 
Afin d’être notifié que ma demande d’absence à été acceptée

Règle de gestion :
Le mail doit être envoyé automatiquement à l’utilisateur ciblé lors d’une validation de demande d’absence
	

Critère d'acceptation :
Après la création d’une demande d’absence, quand celle-ci sera acceptée, l’utilisateur devra recevoir un mail avec un template et comporter les informations tels que: le nom de l’utilisateur, le motif d’absence, les dates de début et de fin de la demande.


------------------------------------------------------------------------------------------------------------------------------------------------------


User Story : 

Identification :
003

Titre :
 Bouton de navigation vers la page planning

Valeurs métier : 
1

Description : 

En tant qu’utilisateur je veux cliquer sur un bouton dans ma barre de navigation afin d’accéder à une page planning

Règle de gestion  : 

le bouton doit rediriger vers la page seulement si l’utilisateur est authentifié 
Il n’est pas possible d’accéder à la page par modification d’URL

Test : 
L’utilisateur clique sur le bouton et la page s’affiche correctement

------------------------------------------------------------------------------------------------------------------------------------------------------


User Story : 

Identification :
004

Titre :
 Notification d’approche de date butoir

Valeurs métier : 
1

Description : 
En tant que responsable

Je veux être notifié par mail lorsque des absences en attente de validation arrive à date
 
Afin de ne pas oublier de les refuser ou valider


Règle de gestion :
Un mail est envoyé une semaine avant l'arrivée à date de l’absence. 
Un rappel est envoyé la veille également
Le mail doit contenir l’absence en question
un lien doit-être présent pour aller directement sur l’absence en question


Critère d'acceptation : 

Le responsable doit recevoir un mail sur son adresse enregistré et le lien renvoie vers la bonne 

Si la date de début arrive et que le congés est en cours de validation alors on le refuse 


------------------------------------------------------------------------------------------------------------------------------------------------------


User Story : 

Identification :
005

Titre :
 Notification congé répétitif

Valeurs métier : 
1

Description : 
En tant qu’utilisateur

Je veux avoir une notification sur la demande de congé si cette personne a déjà pris un congé sur cette même période les années d’avant
 
Afin de pouvoir mieux répartir les congé surtout pendant les périodes les plus demandé (Noël, vacances d’été)


Règle de gestion :
	la notification doit être sur la page de la demandé de congé il y a un petit encadré rouge indiquant que la personne a déjà pris des congés à cette dates dans les 5 dernières années

Critère d'acceptation : 
	Il doit avoir poser un congé sur une certaine période et reposé sur la même période un congé dans un intervalle de 5 ans


------------------------------------------------------------------------------------------------------------------------------------------------------


User story : 

Identification : 006

Titre : Accéder à mon planning

Valeur métier : 6

Description : 
En tant qu’utilisateur je veux pour avoir accéder à mon planning afin de consulter mes absences

Règle de gestion : 
Un utilisateur n’a accès qu’à ces absences
Le planning doit afficher les absences en cours de validation accepté mais pas les refusés

L’antériorité d’affichage du planning est de 1 ans mais les données sont conservés
le planning affiche les dates jusqu’à 2 ans en avance

Test d’acceptance
l’utilisateur lorsqu’il est connecté doit pouvoir accéder à son planning et voir uniquement ses congés accepté et en attente de validation sur l’année passé et jusqu’à 2 ans


------------------------------------------------------------------------------------------------------------------------------------------------------


User story : 

Identification : 007

Titre : Création de feuille de congés

Valeur métier : 7

Description : 
En tant que RH je veux pouvoir générer des feuilles de congés en format pdf et nominative afin de les envoyer à la paye.

Règle de gestion : 
Un/Une RH doit pouvoir générer une feuille de congés par utilisateur.
La feuille de congés doit avoir l’historique des congés déjà posés par l’utilisateur.
Le format de la fiche doit être en pdf.

Test d’acceptance
Lorsque le/la RH génère une feuille de congés cela doit être pour un seul utilisateur avec son historique de jour déjà posés.


------------------------------------------------------------------------------------------------------------------------------------------------------


User story : 

Identification : 008

Titre : Notification jours restant à poser

Valeur métier : 7

Description : 
En tant qu’utilisateur je veux être notifié des jours de congés qu’il me reste avant la fin de la période afin de pouvoir les poser ou me les faire payer.

Règle de gestion : 
Un utilisateur doit recevoir une notification comportant le nombre de jours de congés qu’il lui reste à payer avant la fin de l’échéance.
La notification doit arriver 1 mois avant la date de l’échéance.

Test d’acceptance : 
L’utilisateur doit recevoir une notification l’informant des droits qu’il lui reste 1 mois avant la date d’échéance.


------------------------------------------------------------------------------------------------------------------------------------------------------


User story : 

Identification : 009

Titre : Demande d’information

Valeur métier : 6

Description : 
En tant qu’utilisateur je veux avoir une page pour contacter un administrateur afin de pouvoir demander des renseignements ou problème lié à l’application.

Règle de gestion : 
Un utilisateur doit avoir accès à une page de contact pour contacter un admin.
Il doit avoir un champ texte pour rentrer sa demande.
Il doit avoir un champ pour sélectionner son type de problème .
Il doit avoir un bouton pour envoyer sa demande. 

Test d’acceptance : 
L’utilisateur doit pouvoir contacter un administrateur.


------------------------------------------------------------------------------------------------------------------------------------------------------


User story : 

Identification : 010

Titre : Notification administrateur des demandes utilisateurs

Valeur métier : 6

Description : 
En tant qu’administrateur je veux être notifié des demandes des utilisateurs afin de pouvoir les traiter dans les plus courts délais.

Règle de gestion : 
Un administrateur doit recevoir une notification à chaque nouvelle demande utilisateur.

Test d’acceptance : 
L’administrateur doit recevoir une notification pour les demandes utilisateurs. 


------------------------------------------------------------------------------------------------------------------------------------------------------


Identification :
011

Titre :
Rapport mensuel des congés validés

Valeurs métier :
1
Description :
En tant que responsable,
Je veux recevoir un rapport mensuel par mail des congés validés de mon équipe,
Afin de suivre les absences passées et planifier les futurs besoins de main-d'œuvre.

Règle de gestion :
Un rapport automatique est généré et envoyé le dernier jour de chaque mois.
Le rapport doit inclure la liste des employés, les types de congés pris, et les dates de début et fin.
Les informations sont triées par ordre chronologique des absences.

Critère d'acceptation :
Le rapport est reçu par mail le dernier jour de chaque mois.
Les informations affichées correspondent aux congés validés durant le mois.
Le responsable peut facilement visualiser les données pour chaque employé et vérifier l’exactitude des informations.


------------------------------------------------------------------------------------------------------------------------------------------------------


Identification :
012

Titre :
Exportation des rapports d’absences pour les ressources humaines

Valeurs métier :
3

Description :
En tant que gestionnaire RH,
Je veux pouvoir exporter les rapports d'absences de tous les employés,
Afin de faciliter le suivi des absences, le calcul des congés, et la gestion administrative.

Règle de gestion :
Le rapport inclut les informations des absences validées : nom de l’employé, dates d'absence, type de congé, et solde restant.
Le rapport peut être généré pour une période spécifique (mois, trimestre, année) et exporté en format Excel ou PDF.
Les gestionnaires RH peuvent filtrer les rapports par type de congé, service, ou statut.

Critère d'acceptation :
Le gestionnaire RH peut générer et télécharger un rapport d’absences complet en quelques clics, en choisissant la période et les filtres nécessaires.
Les informations exportées sont exactes et bien formatées, correspondant aux congés validés durant la période sélectionnée.


------------------------------------------------------------------------------------------------------------------------------------------------------


Identification : 
013

Titre :
Visualisation des demandes d’aide

Valeurs métier :
6

Description :
En tant qu’Administrateur,
Je veux pouvoir visualiser l’ensemble des demandes utilisateur (en cours, résolue ou non résolue)
Afin d'avoir un aperçu global des problèmes et de leurs raisons(bug applicatif, non compréhension d’une fonctionnalité…)

Règle de gestion :
	L’affichage doit être dans la même typologie et thématique que le reste de l’application

Critère d'acceptation :
En appuyant sur un bouton dans la navbar uniquement visible par les admins, nous accédons à une page avec le listing des demandes, l’utilisateur qui fait la demande, la raison, ainsi que son statut


------------------------------------------------------------------------------------------------------------------------------------------------------


Identification : 
014

Titre :
Modification du statut des demande

Valeurs métier :
6

Description :
En tant qu’Administrateur,
Je veux pouvoir modifier le statut des demandes
Afin d’organiser le listing et de savoir quelles sont les demandes réalisées, celles en attentes et les demandes non réalisées.

Règle de gestion :
	Le statut des par défaut “en attente”, si un modification doit être faite dessus, il passera en réalisée ou en non réalisée via un 2 boutons au choix.
	Une fois le changement fait, il n’est plus possible de le changer par la suite.

Critère d'acceptation :
Après la création d’une demande, suivant l’avancé du traitement de cette dernière, l’admin peut passer le statut en “réaliser” après avoir appuyer sur le bouton correspondant, et inversement pour le statut “non réaliser“.


------------------------------------------------------------------------------------------------------------------------------------------------------


User story : 

Identification : 015

Titre : consultation des horaires de travail

Valeur métier : 4

Description : 
En tant qu’utilisateur je veux pouvoir consulter mes horaires de travail dans mon planning afin que mon planning soit pertinent lorsque je le consulte

Règle de gestion : 
Le planning doit refléter les horaires de travail de l’utilisateur


Test d’acceptance : 
Un utilisateur à des heures de travail et des heures de repos


------------------------------------------------------------------------------------------------------------------------------------------------------


User story : 

Identification : 016

Titre: Consulter le planning de ces équipes

Valeur métier : 

Description : 
En tant que responsable je veux avoir accès aux plannings de mes équipes afin de pouvoir coordonner leur absence

Règle de gestion : 
Un responsable à accès aux plannings de toutes les personnes en dessous de lui dans son service
Il doit voir de façon intuitive à qui appartient qu’elle demande
Il a accès à un système de filtre pour afficher les congés d’une personne ou non
Il voit les congés acceptés et les congés en attente

Test d’acceptance : 
Le responsable doit avoir accès à son planning et celui de ses équipes via un bouton et pas par URL. Un système de filtre doit être présent avec un système de filtre. Les demandes doivent être claires et afficher  le demandeur, la plage de congés demandée et leur état.




Identification :
017

Titre :
Historique des congés par employé

Valeurs métier :
1

Description :
En tant qu'employé,
Je veux pouvoir consulter l'historique de mes demandes de congé,
Afin de voir les congés pris et planifier mes futures absences.

Règle de gestion :
L’historique affiche toutes les demandes de congés passées (validées et refusées) ainsi que celles en attente de validation.
L’historique inclut la date de la demande, les dates du congé, le type de congé, et le statut (validé, refusé, en attente).
Les employés peuvent accéder à leur historique depuis leur profil.

Critère d'acceptation :
Chaque employé peut consulter un historique complet de ses demandes de congé, triées par date.
Les informations affichées incluent toutes les demandes de l’année en cours et des années précédentes, avec les statuts mis à jour.


------------------------------------------------------------------------------------------------------------------------------------------------------


User story : 

Identification : RH-001

Titre : paramétrage des horaires de planning des salariés

Valeur métier : 7

Description : 
En tant que RH, je veux pouvoir paramétrer les horaires des salariés de l’application afin que ces derniers puissent les consulter dans leur planning

Règle de gestion : 
Il doit pouvoir s’authentifier en tant que RH 
Il doit accéder à ce paramétrage par navigation et non par URL
Il n’est pas possible de faire travailler quelqu’un plus de 6h sans pause. 
Il doit y avoir 11h de repos entre 2 journées de travail pour un salarié


Test d’acceptance : 
Je peux attribuer des horaires de travail aux salariés, ces horaires se répercute dans leur planning


------------------------------------------------------------------------------------------------------------------------------------------------------


User story : 

Identification : RH-002

Titre : Liste des salariés

Valeur métier : 8

Description : 
En tant que RH, je veux pouvoir consulter la liste des salariés afin d’avoir accès à leur informations

Règle de gestion : 
Il doit pouvoir s’authentifier en tant que RH 
Il doit accéder à ce liste par navigation et non par URL
La page doit se présenter sous forme de liste avec nom, prénom, poste et service


Test d’acceptance : 
Je peux accéder à cette liste par navigation, elle affiche tous les salariés


------------------------------------------------------------------------------------------------------------------------------------------------------


User story : 

Identification : RH-003

Titre : ajout salariés

Valeur métier : 8

Description : 
En tant que RH, je veux pouvoir ajouter des salariés à la liste afin de refléter les embauche de l’entreprise

Règle de gestion : 
Il doit pouvoir s’authentifier en tant que RH 
Il doit accéder à ce paramétrage par navigation et non par URL
Un nouveau salarié à un prénom, un nom, un poste, un service, un âge, une date d’embauche, une durée d’ancienneté, des horaires, des congés pris et restant à poser


Test d’acceptance : 
Je peux ajouter de nouveau salarié à l’application


------------------------------------------------------------------------------------------------------------------------------------------------------


User story : 

Identification : RH-004

Titre : modification salariés

Valeur métier : 7

Description : 
En tant que RH, je veux pouvoir modifier les informations des salariés existant à la liste afin de garder la liste à jour

Règle de gestion : 
Il doit pouvoir s’authentifier en tant que RH 
Il doit accéder à ce paramétrage par navigation et non par URL
La page de modification doit avoir l’historique des informations actuel
On accède à la page de modification depuis la liste des salariés


Test d’acceptance : 
Je peux modifier les informations des salariés existant


------------------------------------------------------------------------------------------------------------------------------------------------------



User story : 

Identification : RH-005

Titre : suppression salariés

Valeur métier : 6

Description : 
En tant que RH, je veux pouvoir supprimer des salariés existant à la liste afin de refléter les départ de l’entreprise

Règle de gestion : 
Il doit pouvoir s’authentifier en tant que RH 
Il doit accéder à ce paramétrage par navigation et non par URL
le bouton de suppression comporte une sécurité en cas de faux clique
Les informations doivent pour être totalement effacer de la base de données conformément au normes RGPD


Test d’acceptance : 
Je peux modifier les informations des salariés existant


------------------------------------------------------------------------------------------------------------------------------------------------------


Back Log : 

Code d’identification : 001 - FAIT
Titre : Envoie de mail suite à un refus d’absence

Code d’identification : 002
Titre : Envoie de mail suite à une validation d’absence

Code d’identification : 003 - FAIT
Titre : Bouton de navigation vers la page planning

Code d’identification : 004
Titre : Notification à l’approche de la date butoir

Code d’identification : 005
Titre : Notification de congés répétitives

Code d’identification : 006
Titre : Accéder à mon planning

Code d’identification : 007
Titre : Création de feuille de congés

Code d’identification : 008
Titre : Notification date d’échéance 

Code d’identification : 009
Titre : Demande d’information

Code d’identification : 010
Titre : Notification administrateur des demandes utilisateurs

Code d’identification : 011
Titre : Rapport mensuel des congés validés

Code d’identification : 012
Titre : Exportation des rapports d’absences pour les ressources humaines

Code d’identification : 013
Titre : Visualisation des demandes d’aide

Code d’identification : 014
Titre : Modification du statut des demande

Code d’identification : 015
Titre : consultation des horaires de travail


Code d’identification : 016
Titre : consulter le planning de ces équipes

Code d’identification : 017
Titre : Historique des congées par employées

Code d’identification : RH-001
Titre : paramétrage des horaires des salariés

Code d’identification : RH-002
Titre : listes des salariés

Code d’identification : RH-003
Titre : ajout salariés

Code d’identification : RH-004
Titre : modification salariés

Code d’identification : RH-005
Titre : suppression salariés

