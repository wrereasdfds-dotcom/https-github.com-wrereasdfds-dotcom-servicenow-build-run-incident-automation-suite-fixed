# ServiceNow Build & Run – Incident Automation Suite

Projet portfolio conçu pour démontrer une approche **Consultant Développeur ServiceNow** sur une application existante : maintenance RUN, automatisation BUILD, qualité, escalade, intégration et tests.

> Contexte cible : ARRA-ENGINEERING — mission Build & Run sur une application ServiceNow existante.

## Objectif métier

Ce projet simule une amélioration d'une application ITSM existante autour de la table `incident` :

- priorisation automatique des incidents selon impact, urgence et mots-clés critiques ;
- routage vers le bon groupe de support ;
- contrôle qualité avant clôture ;
- journalisation RUN des décisions automatiques ;
- file d'attente d'intégration sortante ;
- API REST de diagnostic ;
- stratégie ATF et tests locaux.

## Pourquoi ce projet impressionne

Il ne montre pas seulement du code. Il montre une logique de consultant ServiceNow capable de :

1. comprendre une application déjà en production ;
2. ajouter des règles sans casser l'existant ;
3. sécuriser les changements avec ATF, logs et documentation ;
4. gérer les incidents RUN avec audit, escalade et reporting ;
5. préparer une livraison propre pour une équipe projet.

## Architecture

```mermaid
flowchart LR
    User[Utilisateur / Agent Service Desk] --> INC[Table incident]
    INC --> BR1[Before Business Rule\nTriage + validation]
    INC --> BR2[After Business Rule\nAudit + outbox]
    BR1 --> SI[Script Include\nARRAIncidentOpsUtils]
    BR2 --> SI
    SJ[Scheduled Job\nStuck Incident Escalation] --> SI
    API[Scripted REST API] --> SI
    SI --> AUDIT[x_arra_incident_run_audit]
    SI --> OUTBOX[x_arra_integration_outbox]
    ATF[ATF Test Suite] --> INC
```

## Contenu du repo

Ce repo est volontairement en format **flat / racine** pour faciliter l'upload GitHub sans dossier compliqué.

| Fichier | Rôle |
|---|---|
| `ARRAIncidentOpsUtils.js` | Script Include ServiceNow : logique commune Build & Run |
| `BR_INC_Before_Triage_And_Closure_Validation.js` | Business Rule before : triage + contrôle de clôture |
| `BR_INC_After_Audit_And_Outbox.js` | Business Rule after : audit RUN + outbox intégration |
| `SJ_INC_Stuck_Incident_Escalation.js` | Scheduled Job : escalade des incidents bloqués |
| `SRIA_Incident_Diagnostics.js` | Scripted REST API : diagnostic incident |
| `ATF_Test_Suite.md` | Scénarios Automated Test Framework |
| `custom-tables.md` | Tables custom proposées |
| `security-model.md` | Proposition ACL / sécurité |
| `Incident_Escalation_Subflow.md` | Documentation Flow Designer / Subflow |
| `triageEngine.js` | Moteur local Node.js qui réplique la logique métier |
| `triageEngine.test.js` | Tests locaux Node.js |
| `demo.js` | Démo exécutable en local |
| `IMPLEMENTATION_GUIDE_FR.md` | Guide d'implémentation ServiceNow |
| `RECRUITER_MESSAGE_FR.md` | Message prêt à envoyer au recruteur |
| `ARRA_ServiceNow_Incident_Diagnostics.postman_collection.json` | Collection Postman mock |

## Démo locale rapide

Ce repo contient un moteur local qui réplique la logique métier ServiceNow pour prouver le raisonnement et permettre des tests simples.

```bash
npm install
npm test
npm run demo
```

Aucune dépendance externe n'est requise.

## Implémentation dans ServiceNow

1. Créer une application scoped : `ARRA Incident Operations`.
2. Créer les tables décrites dans `custom-tables.md`.
3. Créer le Script Include `ARRAIncidentOpsUtils` et copier `ARRAIncidentOpsUtils.js`.
4. Créer les Business Rules depuis les fichiers `BR_INC_*.js`.
5. Créer le Scheduled Script Execution depuis `SJ_INC_Stuck_Incident_Escalation.js`.
6. Créer l'API Scripted REST depuis `SRIA_Incident_Diagnostics.js`.
7. Rejouer les scénarios ATF décrits dans `ATF_Test_Suite.md`.
8. Déployer via Update Set ou pipeline interne selon les standards client.

## Scénario de démonstration pour entretien

> “J'ai préparé un mini-projet Build & Run ServiceNow autour d'une application Incident existante. L'objectif est de montrer comment j'aborde une mission réelle : analyse de l'existant, règles de triage, contrôle de clôture, escalade RUN, journalisation, API de diagnostic et tests ATF. Le repo contient le code ServiceNow, le data model, le guide d'implémentation, les tests et une démo locale.”

## Points ServiceNow couverts

- Business Rules server-side ;
- Script Includes réutilisables ;
- GlideRecord / GlideDateTime / gs logging ;
- Scripted REST APIs ;
- Scheduled Jobs ;
- ATF test strategy ;
- ACL proposal ;
- Build & Run documentation ;
- Clean code and separation of concerns.

## Notes

Le code est fourni comme projet portfolio et doit être adapté à l'instance cible, aux noms exacts des groupes, aux plugins actifs et aux standards de sécurité du client.
