# Diagrammes UML - Application Marketing Hub

## Table des matières
1. [Diagramme de cas d'utilisation](#1-diagramme-de-cas-dutilisation)
2. [Diagramme de classes](#2-diagramme-de-classes)
3. [Diagrammes de séquence](#3-diagrammes-de-séquence)
4. [Diagramme d'états-transitions](#4-diagramme-détats-transitions)
5. [Diagramme d'activité](#5-diagramme-dactivité)
6. [Diagramme de déploiement](#6-diagramme-de-déploiement)
7. [Architecture des données](#7-architecture-des-données)

---

## 1. Diagramme de cas d'utilisation

```mermaid
graph TB
    User((Utilisateur))
    
    subgraph "Gestion des Contacts"
        UC1[Créer un contact]
        UC2[Modifier un contact]
        UC3[Supprimer un contact]
        UC4[Rechercher des contacts]
        UC5[Filtrer par statut]
        UC6[Importer contacts CSV]
        UC7[Ajouter une note]
        UC8[Changer le statut lead]
    end
    
    subgraph "Gestion des Campagnes Marketing"
        UC9[Créer une campagne]
        UC10[Modifier une campagne]
        UC11[Supprimer une campagne]
        UC12[Filtrer campagnes]
        UC13[Suivre le budget]
        UC14[Voir calendrier]
    end
    
    subgraph "Gestion des Emails"
        UC15[Créer campagne email]
        UC16[Éditer email HTML]
        UC17[Choisir template]
        UC18[Programmer envoi]
        UC19[Voir statistiques email]
        UC20[Gérer destinataires]
    end
    
    subgraph "Synchronisation"
        UC21[Sync manuelle]
        UC22[Sync automatique]
        UC23[Travailler hors ligne]
    end
    
    subgraph "Dashboard"
        UC24[Voir statistiques globales]
        UC25[Voir activités récentes]
    end
    
    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    User --> UC6
    User --> UC7
    User --> UC8
    User --> UC9
    User --> UC10
    User --> UC11
    User --> UC12
    User --> UC13
    User --> UC14
    User --> UC15
    User --> UC16
    User --> UC17
    User --> UC18
    User --> UC19
    User --> UC20
    User --> UC21
    User --> UC22
    User --> UC23
    User --> UC24
    User --> UC25
```

---

## 2. Diagramme de classes

### 2.1 Modèle du domaine

```mermaid
classDiagram
    class Contact {
        +String id
        +String organizationId
        +String firstName
        +String lastName
        +String email
        +String phone
        +String company
        +String jobTitle
        +String leadStatus
        +int leadScore
        +List~String~ tags
        +bool optedIn
        +DateTime createdAt
        +DateTime updatedAt
        +String syncStatus
        +toMap()
        +fromMap()
        +copyWith()
    }
    
    class Campaign {
        +String id
        +String organizationId
        +String name
        +String description
        +String campaignType
        +String status
        +DateTime startDate
        +DateTime endDate
        +double budgetAmount
        +double budgetSpent
        +String currency
        +List~String~ tags
        +double budgetUsedPercent
        +bool isOverBudget
        +int daysLeft
        +toMap()
        +fromMap()
        +copyWith()
    }
    
    class EmailCampaign {
        +String id
        +String organizationId
        +String name
        +String subject
        +String previewText
        +String fromName
        +String fromEmail
        +String replyTo
        +String content
        +String templateId
        +String status
        +DateTime scheduledAt
        +DateTime sentAt
        +int totalRecipients
        +int totalSent
        +int totalOpened
        +int totalClicked
        +int totalBounced
        +double openRate
        +double clickRate
        +double bounceRate
        +List~String~ segmentIds
        +toMap()
        +fromMap()
        +copyWith()
    }
    
    class EmailTemplate {
        +String id
        +String organizationId
        +String name
        +String description
        +String content
        +String category
        +bool isActive
        +toMap()
        +fromMap()
        +copyWith()
    }
    
    class ContactActivity {
        +String id
        +String contactId
        +String organizationId
        +String activityType
        +String title
        +String description
        +DateTime createdAt
        +toMap()
        +fromMap()
        +copyWith()
    }
    
    Contact "1" -- "0..*" ContactActivity : has
    EmailCampaign "1" -- "0..*" Contact : targets
    EmailCampaign "0..1" -- "0..1" EmailTemplate : uses
```

### 2.2 Architecture Repository Pattern

```mermaid
classDiagram
    class BaseRepository~T~ {
        <<abstract>>
        #DatabaseHelper db
        #SupabaseClient supabase
        #SyncService sync
        +String tableName
        +T fromMap(Map)
        +Map toMap(T)
        +Future~List~T~~ getAll(orgId)
        +Future~T~ getById(id)
        +Future~T~ create(T)
        +Future~T~ update(id, updates)
        +Future~bool~ delete(id)
        +Future~int~ count(orgId)
        -Map toSupabase(data)
        -Map toSQLite(data)
    }
    
    class ContactRepository {
        +tableName = "contacts"
        +getByStatus(orgId, status)
        +getByLeadScore(orgId, minScore)
        +search(query, orgId)
        +importFromCSV(data)
    }
    
    class CampaignRepository {
        +tableName = "campaigns"
        +getByStatus(orgId, status)
        +getByType(orgId, type)
        +getActive(orgId)
        +getBudgetStats(orgId)
        +updateBudgetSpent(id, spent)
        +updateStatus(id, status)
    }
    
    class EmailCampaignRepository {
        +tableName = "email_campaigns"
        +getByStatus(orgId, status)
        +getDrafts(orgId)
        +getSent(orgId)
        +getStats(orgId)
        +updateStats(id, stats)
    }
    
    class ContactActivityRepository {
        +tableName = "contact_activities"
        +getByContact(contactId)
        +getByType(contactId, type)
        +getNotes(contactId)
    }
    
    BaseRepository <|-- ContactRepository
    BaseRepository <|-- CampaignRepository
    BaseRepository <|-- EmailCampaignRepository
    BaseRepository <|-- ContactActivityRepository
```

### 2.3 Architecture BLoC

```mermaid
classDiagram
    class ContactBloc {
        -ContactRepository repo
        -List~Contact~ all
        -String orgId
        +on~LoadRequested~()
        +on~SearchChanged~()
        +on~FilterChanged~()
        +on~CreateRequested~()
        +on~UpdateRequested~()
        +on~DeleteRequested~()
        +on~StatusChanged~()
        +on~ImportCSV~()
    }
    
    class ContactEvent {
        <<abstract>>
    }
    
    class ContactState {
        <<abstract>>
    }
    
    class ContactsLoaded {
        +List~Contact~ contacts
        +String activeStatus
        +Map groupedByStatus
    }
    
    class CampaignBloc {
        -CampaignRepository repo
        -List~Campaign~ all
        -String orgId
        +on~LoadRequested~()
        +on~CreateRequested~()
        +on~UpdateRequested~()
        +on~DeleteRequested~()
        +on~StatusChanged~()
    }
    
    class EmailCampaignBloc {
        -EmailCampaignRepository repo
        -List~EmailCampaign~ all
        -String orgId
        +on~LoadRequested~()
        +on~CreateRequested~()
        +on~UpdateRequested~()
        +on~DeleteRequested~()
        +on~StatusChanged~()
    }
    
    ContactEvent <|-- LoadRequested
    ContactEvent <|-- SearchChanged
    ContactEvent <|-- CreateRequested
    ContactState <|-- ContactsLoaded
    ContactState <|-- ContactLoading
    ContactState <|-- ContactOperationSuccess
    
    ContactBloc --> ContactEvent
    ContactBloc --> ContactState
    ContactBloc --> ContactRepository
```

---

## 3. Diagrammes de séquence

### 3.1 Création d'un contact (Offline-First)

```mermaid
sequenceDiagram
    actor User
    participant UI as ContactFormPage
    participant Bloc as ContactBloc
    participant Repo as ContactRepository
    participant DB as SQLite
    participant Sync as SyncService
    participant Queue as SyncQueue
    participant Supa as Supabase
    
    User->>UI: Remplit formulaire
    User->>UI: Clique "Créer"
    UI->>Bloc: add(CreateRequested)
    Bloc->>Repo: create(contact)
    
    Note over Repo: Génère UUID v4
    Note over Repo: Auto-rempli organization_id
    Note over Repo: Convertit données SQLite
    
    Repo->>DB: insert(contact)
    DB-->>Repo: Success
    
    Repo->>Sync: addToQueue(table, id, 'insert', data)
    Sync->>Queue: insert sync_queue
    Queue-->>Sync: Queued
    
    Note over Sync: Si online, déclenche sync
    
    Sync->>Supa: upsert(contact)
    Supa-->>Sync: Success
    
    Sync->>Queue: delete from sync_queue
    Sync->>DB: update sync_status='synced'
    
    Repo-->>Bloc: Contact created
    Bloc->>Bloc: emit(OperationSuccess)
    Bloc->>UI: State update
    UI->>User: Affiche snackbar + refresh
```

### 3.2 Synchronisation automatique

```mermaid
sequenceDiagram
    participant Conn as ConnectivityService
    participant Sync as SyncService
    participant Queue as SyncQueue
    participant DB as SQLite
    participant Supa as Supabase
    
    Note over Conn: Détecte connexion
    Conn->>Sync: connectionStatus(true)
    
    activate Sync
    Sync->>Sync: syncAll()
    
    Note over Sync: PUSH local → remote
    Sync->>Queue: query sync_queue
    Queue-->>Sync: pending items
    
    loop Pour chaque item
        Sync->>Supa: upsert/delete
        alt Success
            Supa-->>Sync: OK
            Sync->>Queue: delete item
            Sync->>DB: update sync_status='synced'
        else Error (max 5 retries)
            Supa-->>Sync: Error
            Sync->>Queue: increment retry_count
        end
    end
    
    Note over Sync: PULL remote → local
    loop Pour chaque table
        Sync->>Supa: select where updated_at > lastSync
        Supa-->>Sync: new/updated records
        Sync->>DB: insert/update records
    end
    
    deactivate Sync
```

### 3.3 Création de campagne email avec éditeur

```mermaid
sequenceDiagram
    actor User
    participant List as EmailCampaignsPage
    participant Form as EmailCampaignFormPage
    participant Editor as EmailEditorPage
    participant Bloc as EmailCampaignBloc
    participant Repo as EmailCampaignRepository
    
    User->>List: Clique "Nouvelle"
    List->>Form: Navigate
    
    User->>Form: Remplit infos (nom, objet, etc)
    User->>Form: Clique "Éditeur"
    Form->>Editor: Navigate(initialContent)
    
    User->>Editor: Sélectionne template
    Editor->>Editor: Applique HTML template
    
    User->>Editor: Insère variables {prenom}, {email}
    User->>Editor: Clique "Aperçu"
    Editor->>Editor: Remplace variables par exemples
    Editor->>User: Affiche preview
    
    User->>Editor: Clique "Enregistrer"
    Editor->>Form: onSave(htmlContent)
    Form->>Form: setState(content=html)
    
    User->>Form: Clique "Créer"
    Form->>Bloc: add(CreateRequested)
    Bloc->>Repo: create(campaign)
    Repo-->>Bloc: Campaign created
    Bloc->>List: State update
    List->>User: Affiche dans liste
```

### 3.4 Import CSV de contacts

```mermaid
sequenceDiagram
    actor User
    participant UI as CSVImportPage
    participant Bloc as ContactBloc
    participant Repo as ContactRepository
    participant DB as SQLite
    participant Sync as SyncService
    
    User->>UI: Upload fichier CSV
    UI->>UI: Parse CSV
    UI->>UI: Auto-détecte colonnes
    
    User->>UI: Map colonnes → champs
    User->>UI: Clique "Importer"
    
    UI->>Bloc: add(ImportCSV(data))
    Bloc->>Bloc: emit(Importing(0%))
    
    loop Pour chaque ligne
        Bloc->>Repo: create(contact)
        Repo->>DB: insert
        Repo->>Sync: addToQueue
        
        Bloc->>Bloc: emit(Importing(progress%))
        Bloc->>UI: Update progress bar
    end
    
    Bloc->>Bloc: emit(ImportSuccess)
    Bloc->>UI: State update
    UI->>User: Affiche "X contacts importés"
```

---

## 4. Diagramme d'états-transitions

### 4.1 Cycle de vie d'un Contact

```mermaid
stateDiagram-v2
    [*] --> New: Créé
    
    New --> Contacted: Premier contact
    Contacted --> Qualified: Qualifié
    Contacted --> Lost: Perdu
    
    Qualified --> Converted: Converti
    Qualified --> Lost: Perdu
    
    Converted --> [*]
    Lost --> [*]
    
    New --> New: Mise à jour infos
    Contacted --> Contacted: Nouvelle interaction
    Qualified --> Qualified: Score augmente
```

### 4.2 Cycle de vie d'une Campagne Marketing

```mermaid
stateDiagram-v2
    [*] --> Draft: Créée
    
    Draft --> Active: Lancée
    Draft --> Cancelled: Annulée
    
    Active --> Paused: Mise en pause
    Active --> Completed: Terminée
    Active --> Cancelled: Annulée
    
    Paused --> Active: Reprise
    Paused --> Cancelled: Annulée
    
    Completed --> [*]
    Cancelled --> [*]
    
    Draft --> Draft: Modification
    Active --> Active: Budget modifié
```

### 4.3 Cycle de vie d'une Campagne Email

```mermaid
stateDiagram-v2
    [*] --> Draft: Créée
    
    Draft --> Scheduled: Programmée
    Draft --> Sending: Envoi immédiat
    Draft --> Cancelled: Annulée
    
    Scheduled --> Sending: Date atteinte
    Scheduled --> Draft: Déprogrammée
    Scheduled --> Cancelled: Annulée
    
    Sending --> Sent: Envoi terminé
    Sending --> Paused: Pause urgente
    
    Paused --> Sending: Reprise
    Paused --> Cancelled: Annulée
    
    Sent --> [*]
    Cancelled --> [*]
    
    Draft --> Draft: Modification contenu
    Scheduled --> Scheduled: Modification date
```

### 4.4 État de synchronisation

```mermaid
stateDiagram-v2
    [*] --> Pending: Créé/Modifié offline
    
    Pending --> Syncing: Connexion détectée
    
    Syncing --> Synced: Sync réussie
    Syncing --> Error: Échec (retry < 5)
    Syncing --> Failed: Échec (retry >= 5)
    
    Error --> Syncing: Retry automatique
    
    Synced --> Pending: Modification locale
    
    Failed --> [*]: Retiré de la queue
    Synced --> [*]
```

---

## 5. Diagramme d'activité

### 5.1 Processus de création d'une campagne email complète

```mermaid
flowchart TD
    Start([Utilisateur clique Nouvelle campagne])
    
    Start --> FillBasics[Remplir informations de base<br/>Nom, objet, expéditeur]
    FillBasics --> ChooseStatus{Choisir statut}
    
    ChooseStatus -->|Brouillon| SetDraft[status = draft]
    ChooseStatus -->|Programmée| ScheduleDate[Sélectionner date/heure]
    
    ScheduleDate --> SetScheduled[status = scheduled]
    
    SetDraft --> OpenEditor[Cliquer Ouvrir éditeur]
    SetScheduled --> OpenEditor
    
    OpenEditor --> ChooseTemplate{Template ou<br/>code HTML ?}
    
    ChooseTemplate -->|Template| SelectTemplate[Choisir parmi<br/>Vide, Bienvenue,<br/>Newsletter, Promo]
    ChooseTemplate -->|HTML| WriteHTML[Écrire HTML<br/>manuellement]
    
    SelectTemplate --> InsertVars[Insérer variables<br/>{prenom}, {email}, etc]
    WriteHTML --> InsertVars
    
    InsertVars --> Preview{Vérifier<br/>aperçu ?}
    Preview -->|Oui| ShowPreview[Afficher preview<br/>avec données exemple]
    Preview -->|Non| SaveContent
    
    ShowPreview -->|Modifier| InsertVars
    ShowPreview -->|OK| SaveContent[Enregistrer contenu]
    
    SaveContent --> BackToForm[Retour formulaire]
    BackToForm --> ValidateForm{Formulaire<br/>valide ?}
    
    ValidateForm -->|Non| ShowErrors[Afficher erreurs]
    ShowErrors --> FillBasics
    
    ValidateForm -->|Oui| CreateCampaign[Créer campagne]
    CreateCampaign --> SaveLocal[Sauvegarder SQLite]
    SaveLocal --> AddQueue[Ajouter à sync_queue]
    
    AddQueue --> CheckOnline{Connexion<br/>internet ?}
    
    CheckOnline -->|Oui| SyncNow[Synchroniser immédiatement]
    CheckOnline -->|Non| WaitSync[Attendre connexion]
    
    SyncNow --> SendSupabase[Envoyer à Supabase]
    SendSupabase --> Success{Succès ?}
    
    Success -->|Oui| UpdateStatus[sync_status = synced]
    Success -->|Non| Retry{Retry < 5 ?}
    
    Retry -->|Oui| IncrementRetry[retry_count++]
    Retry -->|Non| MarkFailed[sync_status = error]
    
    IncrementRetry --> WaitSync
    
    UpdateStatus --> ShowSuccess[Afficher notification<br/>Campagne créée]
    MarkFailed --> ShowWarning[Afficher avertissement<br/>Sync échouée]
    WaitSync --> ShowPending[Afficher notification<br/>En attente de sync]
    
    ShowSuccess --> RefreshList[Actualiser liste]
    ShowWarning --> RefreshList
    ShowPending --> RefreshList
    
    RefreshList --> End([Fin])
```

### 5.2 Processus de synchronisation

```mermaid
flowchart TD
    Start([Déclencheur])
    
    Start --> Trigger{Type de<br/>déclencheur ?}
    
    Trigger -->|Manuel| UserSync[Utilisateur clique sync]
    Trigger -->|Auto| AutoSync[Timer 5min<br/>ou connexion détectée]
    
    UserSync --> CheckRunning
    AutoSync --> CheckRunning
    
    CheckRunning{Sync déjà<br/>en cours ?}
    CheckRunning -->|Oui| Skip([Abandonner])
    CheckRunning -->|Non| CheckOnline
    
    CheckOnline{Connexion<br/>internet ?}
    CheckOnline -->|Non| Skip
    CheckOnline -->|Oui| StartSync[Marquer isSyncing = true]
    
    StartSync --> PushPhase[PHASE PUSH]
    
    PushPhase --> GetQueue[Récupérer sync_queue]
    GetQueue --> HasItems{Items en<br/>queue ?}
    
    HasItems -->|Non| PullPhase
    HasItems -->|Oui| ProcessItem[Traiter item]
    
    ProcessItem --> ItemType{Type<br/>opération ?}
    
    ItemType -->|insert/update| Upsert[Supabase.upsert]
    ItemType -->|delete| Delete[Supabase.delete]
    
    Upsert --> ItemSuccess{Succès ?}
    Delete --> ItemSuccess
    
    ItemSuccess -->|Oui| RemoveQueue[Retirer de queue]
    ItemSuccess -->|Non| CheckRetry{retry_count<br/>< 5 ?}
    
    RemoveQueue --> UpdateSynced[sync_status = synced]
    
    CheckRetry -->|Oui| IncrementRetry[retry_count++]
    CheckRetry -->|Non| RemoveFailed[Retirer de queue<br/>+ sync_status = error]
    
    UpdateSynced --> MoreItems{Autres<br/>items ?}
    IncrementRetry --> MoreItems
    RemoveFailed --> MoreItems
    
    MoreItems -->|Oui| ProcessItem
    MoreItems -->|Non| PullPhase[PHASE PULL]
    
    PullPhase --> Tables[Pour chaque table:<br/>contacts, campaigns,<br/>email_campaigns, etc.]
    
    Tables --> GetLastSync[Récupérer dernière<br/>date de sync]
    GetLastSync --> QueryNew[Query Supabase:<br/>WHERE updated_at > lastSync]
    
    QueryNew --> HasNew{Nouveaux<br/>records ?}
    
    HasNew -->|Non| NextTable
    HasNew -->|Oui| ConvertData[Convertir données<br/>Supabase → SQLite]
    
    ConvertData --> MergeLocal[Merge avec données locales<br/>Last-write-wins]
    MergeLocal --> SaveLocal[Sauvegarder SQLite]
    
    SaveLocal --> NextTable{Autres<br/>tables ?}
    
    NextTable -->|Oui| Tables
    NextTable -->|Non| LogSync[Logger sync dans sync_log]
    
    LogSync --> EndSync[isSyncing = false]
    EndSync --> End([Fin])
```

---

## 6. Diagramme de déploiement

```mermaid
graph TB
    subgraph "Client - Appareils"
        subgraph "Mobile iOS/Android"
            Flutter1[Flutter App]
            SQLite1[(SQLite DB)]
        end
        
        subgraph "Desktop Windows/Mac/Linux"
            Flutter2[Flutter App]
            SQLite2[(SQLite DB)]
        end
        
        subgraph "Web Browser"
            Flutter3[Flutter Web App]
            IndexedDB[(IndexedDB)]
        end
    end
    
    subgraph "Backend - Supabase Cloud"
        subgraph "Database"
            Postgres[(PostgreSQL<br/>25+ tables)]
            RLS[Row Level Security<br/>Policies]
        end
        
        subgraph "Authentication"
            Auth[Supabase Auth<br/>Email/Password]
        end
        
        subgraph "Storage"
            Bucket[Storage Buckets<br/>Images, Fichiers]
        end
        
        subgraph "Edge Functions"
            EmailFunc[Email Sender<br/>Resend/SendGrid]
            StatsFunc[Stats Aggregator]
        end
        
        subgraph "Realtime"
            Realtime[Realtime Subscriptions<br/>WebSocket]
        end
    end
    
    Flutter1 -->|HTTPS/REST API| Postgres
    Flutter2 -->|HTTPS/REST API| Postgres
    Flutter3 -->|HTTPS/REST API| Postgres
    
    Flutter1 -->|Offline-First| SQLite1
    Flutter2 -->|Offline-First| SQLite2
    Flutter3 -->|Offline-First| IndexedDB
    
    Flutter1 -->|Auth| Auth
    Flutter2 -->|Auth| Auth
    Flutter3 -->|Auth| Auth
    
    Postgres -.->|RLS| RLS
    
    EmailFunc -->|Trigger| Postgres
    StatsFunc -->|Scheduled| Postgres
    
    Flutter1 -.->|WebSocket| Realtime
    Flutter2 -.->|WebSocket| Realtime
    Flutter3 -.->|WebSocket| Realtime
    
    Postgres -->|Logs| Realtime
```

---

## 7. Architecture des données

### 7.1 Schéma de base de données SQLite (Local)

```mermaid
erDiagram
    contacts ||--o{ contact_activities : has
    contacts {
        string id PK
        string organization_id FK
        string first_name
        string last_name
        string email UK
        string phone
        string company
        string job_title
        string lead_status
        int lead_score
        text tags_json
        int opted_in
        datetime created_at
        datetime updated_at
        string sync_status
    }
    
    campaigns {
        string id PK
        string organization_id FK
        string name
        text description
        string campaign_type
        string status
        datetime start_date
        datetime end_date
        real budget_amount
        real budget_spent
        string currency
        text tags_json
        datetime created_at
        datetime updated_at
        string sync_status
    }
    
    email_campaigns {
        string id PK
        string organization_id FK
        string name
        string subject
        text preview_text
        string from_name
        string from_email
        string reply_to
        text content
        string template_id FK
        string status
        datetime scheduled_at
        datetime sent_at
        int total_recipients
        int total_sent
        int total_delivered
        int total_opened
        int total_clicked
        int total_bounced
        int total_unsubscribed
        text segment_ids_json
        datetime created_at
        datetime updated_at
        string sync_status
    }
    
    email_templates {
        string id PK
        string organization_id FK
        string name
        text description
        text content
        string category
        int is_active
        datetime created_at
        datetime updated_at
        string sync_status
    }
    
    contact_activities {
        string id PK
        string contact_id FK
        string organization_id FK
        string activity_type
        string title
        text description
        datetime created_at
        string created_by
        string sync_status
    }
    
    sync_queue {
        integer id PK
        string table_name
        string record_id
        string operation
        text data_json
        int retry_count
        datetime created_at
        datetime last_attempt
    }
    
    sync_log {
        integer id PK
        string sync_type
        string status
        int records_synced
        text errors
        datetime started_at
        datetime completed_at
    }
```

### 7.2 Flux de synchronisation des données

```mermaid
flowchart LR
    subgraph Local["SQLite Local"]
        L1[(contacts)]
        L2[(campaigns)]
        L3[(email_campaigns)]
        L4[(sync_queue)]
    end
    
    subgraph Queue["File de synchronisation"]
        Q1[Pending Operations]
        Q2[Retry Queue]
    end
    
    subgraph Remote["Supabase PostgreSQL"]
        R1[(contacts)]
        R2[(campaigns)]
        R3[(email_campaigns)]
    end
    
    L1 -->|Create/Update/Delete| Q1
    L2 -->|Create/Update/Delete| Q1
    L3 -->|Create/Update/Delete| Q1
    
    Q1 -->|Sync Service| R1
    Q1 -->|Sync Service| R2
    Q1 -->|Sync Service| R3
    
    Q1 -.->|Error| Q2
    Q2 -.->|Retry| Q1
    
    R1 -->|Pull Changes| L1
    R2 -->|Pull Changes| L2
    R3 -->|Pull Changes| L3
    
    Q1 -->|Success| L4
```

---

## 8. Patterns architecturaux utilisés

### 8.1 Clean Architecture (Couches)

```
┌─────────────────────────────────────────┐
│         Presentation Layer              │
│  (Pages, Widgets, BLoC, Events/States)  │
├─────────────────────────────────────────┤
│           Domain Layer                  │
│    (Models, Entities, Use Cases)        │
├─────────────────────────────────────────┤
│            Data Layer                   │
│  (Repositories, Data Sources: SQLite,   │
│   Supabase, SyncService)                │
└─────────────────────────────────────────┘
```

### 8.2 Repository Pattern

- **BaseRepository** abstrait avec méthodes CRUD génériques
- Conversion automatique SQLite ↔ Supabase
- Repositories spécifiques héritent et ajoutent méthodes métier

### 8.3 BLoC Pattern (Business Logic Component)

- Séparation UI / Logic
- Events → BLoC → States
- Testabilité accrue
- State management réactif

### 8.4 Offline-First Pattern

- SQLite comme source de vérité
- Sync Queue pour opérations en attente
- Auto-sync sur connexion détectée
- Last-write-wins pour conflits

---

## Résumé des fonctionnalités par module

| Module | Fonctionnalités clés |
|--------|---------------------|
| **Contacts** | CRUD, Import CSV, Notes, Statuts lead (new→contacted→qualified→converted/lost), Score, Tags, 4 vues (Kanban/Table/Grid/List) |
| **Campagnes Marketing** | CRUD, Types (email/social/ads/event), Statuts (draft→active→paused/completed/cancelled), Budget tracking, Calendrier, 4 vues |
| **Email** | CRUD campagnes, Éditeur HTML, Templates prédéfinis, Variables dynamiques, Programmation envoi, Stats (ouvertures/clics/bounces), 3 vues |
| **Dashboard** | Stats globales temps réel (contacts, campagnes, emails), Activités récentes |
| **Sync** | Offline-first, Queue avec retry, Auto-sync 5min, Sync manuelle, Gestion conflits |

---

## Technologies & Stack

- **Frontend**: Flutter 3.x (Dart)
- **State Management**: flutter_bloc
- **Database locale**: sqflite (SQLite)
- **Backend**: Supabase (PostgreSQL + Auth + Storage)
- **Routing**: go_router
- **Forms**: Validation intégrée
- **Charts**: fl_chart (pour graphiques)
- **HTTP**: supabase_flutter

---

**Document généré le**: ${DateTime.now().toString()}
**Version de l'application**: 1.0.0
**Architecture**: Clean Architecture + Repository Pattern + BLoC + Offline-First
