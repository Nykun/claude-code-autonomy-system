# Ticket Pipeline - Alimentation & Qualité du Backlog

## Vue d'ensemble

Le backlog est alimenté par **deux sources** et protégé par une **quality gate
automatique**. Aucun ticket n'entre dans `pending/` sans avoir été validé.

```
Sources                    Quality Gate              Backlog
┌─────────────────┐       ┌──────────────┐       ┌──────────┐
│ 🧑 Humain       │──→    │              │       │          │
│ slash commands   │  ──→  │  📋 draft/   │──→    │ pending/ │──→  Workers
│ session Claude   │       │              │       │          │
└─────────────────┘       │  Auto-valid.  │       └──────────┘
┌─────────────────┐       │  par Claude   │
│ 🤖 Bug Hunters  │──→    │              │
│ exploration auto │  ──→  │  Critères    │──→  ❌ rejected/
│ chaos testing    │       │  qualité     │
└─────────────────┘       └──────────────┘
```

---

## Diagramme 1 - Vue globale du système (3 types d'agents)

```mermaid
flowchart TD
    subgraph CREATION["📝 Création de tickets"]
        direction LR
        HUMAN["🧑 Humain<br/>slash commands<br/>+ session Claude"]
        BUGHUNT["🤖 Bug Hunters<br/>N agents autonomes<br/>explorent l'app via Chrome"]
    end

    subgraph REFINEMENT["🔍 Enrichissement & Validation"]
        DRAFT["📋 backlog/draft/<br/>Tickets bruts"]
        ANALYZE["🧠 Claude analyse le codebase<br/>fichiers concernés, patterns,<br/>risques, dépendances"]
        VALIDATE["✅ Quality Gate<br/>auto-validation par critères"]
    end

    subgraph EXECUTION["⚡ Exécution (pipeline existant)"]
        PENDING["📂 backlog/pending/"]
        WORKERS["👷 Worker Pool<br/>worktrees + sandboxes"]
        DONE["📂 backlog/done/"]
    end

    REJECTED["❌ backlog/rejected/<br/>+ raison du rejet"]

    HUMAN --> DRAFT
    BUGHUNT --> DRAFT
    DRAFT --> ANALYZE
    ANALYZE --> VALIDATE

    VALIDATE -- "qualité OK" --> PENDING
    VALIDATE -- "insuffisant" --> REJECTED
    REJECTED -. "correction manuelle<br/>ou automatique" .-> DRAFT

    PENDING --> WORKERS
    WORKERS --> DONE
```

---

## Diagramme 2 - Source 1 : Création humaine (slash commands)

L'humain interagit avec Claude Code via des slash commands dédiées
pour créer des tickets structurés.

```mermaid
flowchart TD
    USER([🧑 Utilisateur]) --> CMD{Slash command ?}

    CMD --> NEW["/ticket-new<br/>Créer un nouveau ticket<br/>depuis une description libre"]
    CMD --> SPEC["/ticket-from-spec<br/>Découper une spec/PRD<br/>en N tickets atomiques"]
    CMD --> IMPROVE["/ticket-improve<br/>Améliorer un ticket<br/>existant dans draft/"]

    NEW --> DIALOG["🧠 Claude dialogue avec l'humain<br/>Clarifie les besoins<br/>Pose des questions"]
    SPEC --> DECOMPOSE["🧠 Claude analyse la spec<br/>Identifie les features<br/>Découpe en tâches atomiques"]
    IMPROVE --> REFINE["🧠 Claude lit le ticket<br/>Propose des améliorations"]

    DIALOG --> EXPLORE["🔍 Claude explore le codebase<br/>Fichiers existants, patterns,<br/>tests existants, dépendances"]
    DECOMPOSE --> EXPLORE
    REFINE --> EXPLORE

    EXPLORE --> GENERATE["📝 Générer le(s) fichier(s) .md<br/>Frontmatter + contexte + critères<br/>+ scénarios E2E"]

    GENERATE --> DRAFT["📋 Écrire dans backlog/draft/"]
    DRAFT --> PREVIEW["👁️ Aperçu au user :<br/>résumé des tickets créés"]
    PREVIEW --> CONFIRM{User confirme ?}
    CONFIRM -- Oui --> GATE["→ Quality Gate"]
    CONFIRM -- Modifier --> DIALOG
    CONFIRM -- Annuler --> DELETE["🗑️ Supprimer le draft"]
```

### Slash commands proposées

| Commande | Description | Input | Output |
|----------|-------------|-------|--------|
| `/ticket-new` | Créer un ticket depuis une description | Description libre en langage naturel | 1 fichier .md dans draft/ |
| `/ticket-from-spec` | Découper une spec en tickets | Fichier .md ou texte de spec | N fichiers .md dans draft/ |
| `/ticket-improve` | Améliorer un ticket existant | ID du ticket dans draft/ | Ticket mis à jour |
| `/ticket-list` | Voir l'état du backlog | - | Résumé par statut |
| `/ticket-validate` | Forcer la validation d'un draft | ID du ticket | Résultat quality gate |
| `/ticket-priority` | Réorganiser les priorités | - | Priorités mises à jour |

---

## Diagramme 3 - Source 2 : Bug Hunters (agents autonomes)

Des instances Claude autonomes explorent l'application via Claude in Chrome,
cherchent activement à la faire buguer, et créent des tickets pour chaque
problème trouvé.

```mermaid
flowchart TD
    START([🤖 Lancement Bug Hunter]) --> DEPLOY["🐳 Démarrer l'app<br/>dans un container dédié<br/>sur un port dédié"]
    DEPLOY --> HEALTH["⏳ Health check"]

    HEALTH --> STRATEGY{Stratégie<br/>d'exploration ?}

    STRATEGY --> HAPPY["😊 Happy Path<br/>Parcourir les flux normaux<br/>Vérifier les fonctionnalités"]
    STRATEGY --> EDGE["🔪 Edge Cases<br/>Inputs vides, très longs,<br/>caractères spéciaux, Unicode"]
    STRATEGY --> CHAOS["💥 Chaos Testing<br/>Actions inattendues,<br/>double-click, back/forward,<br/>multi-onglets, timeouts"]
    STRATEGY --> SECURITY["🔒 Security Scan<br/>XSS basique, injections,<br/>accès non autorisés,<br/>endpoints exposés"]
    STRATEGY --> PERF["⚡ Performance<br/>Pages lentes,<br/>images non optimisées,<br/>requêtes N+1"]

    HAPPY --> EXPLORE["🌐 Claude in Chrome<br/>Naviguer, interagir,<br/>observer le comportement"]
    EDGE --> EXPLORE
    CHAOS --> EXPLORE
    SECURITY --> EXPLORE
    PERF --> EXPLORE

    EXPLORE --> DETECT{Bug détecté ?}

    DETECT -- Non --> NEXT["Continuer l'exploration<br/>Changer de stratégie"]
    NEXT --> STRATEGY

    DETECT -- Oui --> CAPTURE["📸 Capturer les preuves<br/>Screenshot, console errors,<br/>network requests, étapes<br/>de reproduction"]

    CAPTURE --> ANALYZE_CODE["🔍 Analyser le codebase<br/>Identifier le fichier/fonction<br/>probable de la source du bug"]

    ANALYZE_CODE --> WRITE_TICKET["📝 Rédiger le ticket bug<br/>Reproduction steps,<br/>comportement attendu vs actuel,<br/>fichiers suspects,<br/>scénario E2E de vérification"]

    WRITE_TICKET --> DEDUP{Doublon ?<br/>Chercher dans<br/>draft/ + pending/<br/>+ in_progress/}

    DEDUP -- "Doublon trouvé" --> ENRICH["📎 Enrichir le ticket existant<br/>Ajouter le nouveau cas"]
    DEDUP -- "Nouveau bug" --> DRAFT["📋 Écrire dans backlog/draft/"]

    DRAFT --> GATE["→ Quality Gate"]
    ENRICH --> GATE

    GATE --> CONTINUE{Temps restant ?}
    CONTINUE -- Oui --> STRATEGY
    CONTINUE -- Non --> REPORT["📊 Rapport de session<br/>Bugs trouvés, couverture,<br/>zones explorées"]
    REPORT --> TEARDOWN["🗑️ Teardown container"]
```

### Format d'un ticket bug (généré par Bug Hunter)

```markdown
---
id: BUG-042
priority: 2
tags: [bug, ui, edge-case]
depends_on: []
source: bug-hunter
hunter_session: session-2026-02-20-14h30
created_at: 2026-02-20T14:45:00Z
---
# Bug : Le formulaire de login accepte un email vide

## Bug trouvé par
Agent Bug Hunter - Session session-2026-02-20-14h30
Stratégie : Edge Cases

## Comportement actuel
Cliquer sur "Se connecter" avec le champ email vide envoie une requête
POST /auth/login avec `email: ""`. Le serveur retourne une 500 au lieu
d'une erreur de validation.

## Comportement attendu
Le bouton devrait être désactivé ou une erreur de validation côté client
devrait empêcher la soumission.

## Étapes de reproduction
1. Naviguer vers /login
2. Laisser le champ email vide
3. Remplir le champ password avec "test123"
4. Cliquer sur "Se connecter"

## Preuves
- Screenshot : screenshots/BUG-042-empty-email.png
- Console error : `POST /auth/login 500 Internal Server Error`
- Network : Response body `{"error":"Cannot read property 'toLowerCase' of undefined"}`

## Analyse du code source
- **Fichier suspect** : src/routes/auth.ts:42
- **Cause probable** : Pas de validation de l'input avant `email.toLowerCase()`
- **Fix suggéré** : Ajouter une validation Zod/Joi sur le body de la requête

## Fichiers concernés
- src/routes/auth.ts
- src/middleware/validation.ts (à créer si inexistant)

## Scénarios E2E (vérification du fix)

### Scénario 1 - Email vide bloqué
1. Naviguer vers /login
2. Laisser le champ email vide
3. Remplir le champ password avec "test123"
4. Cliquer sur "Se connecter"
5. **Vérifier** : message d'erreur "L'email est requis" visible
6. **Vérifier** : aucune requête réseau envoyée

### Scénario 2 - Email invalide bloqué
1. Naviguer vers /login
2. Remplir le champ email avec "pas-un-email"
3. Remplir le champ password avec "test123"
4. Cliquer sur "Se connecter"
5. **Vérifier** : message d'erreur "Email invalide" visible
```

---

## Diagramme 4 - Quality Gate (auto-validation)

```mermaid
flowchart TD
    INPUT["📋 Ticket dans draft/"] --> PARSE["📖 Lire et parser le .md<br/>Frontmatter + sections"]

    PARSE --> CHECKS["🔍 Vérifications automatiques"]

    CHECKS --> C1{📋 Complétude ?<br/>Titre, contexte, critères,<br/>fichiers, scénarios E2E}
    C1 -- Non --> FAIL1["❌ Sections manquantes<br/>listées dans le rejet"]

    C1 -- Oui --> C2{⚛️ Atomicité ?<br/>1 seule responsabilité,<br/>estimé < N fichiers,<br/>pas de 'et' dans le titre}
    C2 -- Non --> FAIL2["❌ Trop large<br/>→ suggestion de découpage"]

    C2 -- Oui --> C3{🧪 Testabilité ?<br/>Au moins 1 scénario E2E,<br/>critères d'acceptation<br/>vérifiables}
    C3 -- Non --> FAIL3["❌ Non testable<br/>→ suggestion de scénarios"]

    C3 -- Oui --> C4{🔗 Dépendances ?<br/>depends_on pointe vers<br/>des IDs existants,<br/>pas de cycle}
    C4 -- Non --> FAIL4["❌ Dépendance invalide<br/>ou cycle détecté"]

    C4 -- Oui --> C5{🔍 Code-aware ?<br/>Fichiers concernés existent,<br/>cohérent avec le codebase}
    C5 -- Non --> FAIL5["❌ Fichiers introuvables<br/>ou incohérence"]

    C5 -- Oui --> C6{🔎 Doublon ?<br/>Pas de ticket similaire<br/>dans pending/ ou in_progress/}
    C6 -- Oui, doublon --> FAIL6["❌ Doublon détecté<br/>→ lien vers le ticket existant"]

    C6 -- Non, unique --> PASS["✅ Qualité validée"]

    FAIL1 --> AUTOFIX{Auto-fix<br/>possible ?}
    FAIL2 --> AUTOFIX
    FAIL3 --> AUTOFIX
    FAIL4 --> AUTOFIX
    FAIL5 --> AUTOFIX
    FAIL6 --> REJECT

    AUTOFIX -- Oui --> FIX["🔧 Claude corrige le ticket<br/>Ajoute les sections manquantes<br/>Découpe si trop large<br/>Génère les scénarios E2E"]
    FIX --> RECHECK["🔄 Repasser la quality gate"]
    RECHECK --> CHECKS

    AUTOFIX -- "Non (après 2 tentatives)" --> REJECT["❌ backlog/rejected/<br/>Avec rapport détaillé"]

    PASS --> MOVE["📂 mv draft/ → pending/<br/>Ticket prêt pour exécution"]
```

### Critères de qualité

| # | Critère | Vérification | Auto-fixable ? |
|---|---------|-------------|----------------|
| 1 | **Complétude** | Toutes les sections requises sont présentes (contexte, critères, E2E) | ✅ Claude génère les sections manquantes |
| 2 | **Atomicité** | 1 seule responsabilité, ≤ 5 fichiers concernés, titre concis | ✅ Claude découpe en sous-tickets |
| 3 | **Testabilité** | ≥ 1 scénario E2E, critères d'acceptation avec des "Vérifier" | ✅ Claude génère des scénarios |
| 4 | **Dépendances** | IDs valides, pas de cycle dans le DAG | ⚠️ Partiel (peut corriger les IDs, pas les cycles logiques) |
| 5 | **Code-aware** | Fichiers listés existent dans le repo, patterns cohérents | ✅ Claude re-explore le codebase |
| 6 | **Unicité** | Pas de doublon avec les tickets existants | ❌ Nécessite un choix humain (merger ou garder) |

---

## Diagramme 5 - Cycle Bug Hunter complet

```mermaid
flowchart LR
    subgraph SETUP["🔧 Setup"]
        direction TB
        S1[Lire config.json<br/>stratégies activées]
        S1 --> S2[Démarrer container app<br/>port dédié]
        S2 --> S3[Ouvrir onglet Chrome<br/>vers localhost:PORT]
    end

    subgraph HUNT["🔍 Chasse aux bugs (boucle)"]
        direction TB
        H1[Choisir une stratégie<br/>rotation ou random]
        H1 --> H2[Explorer une zone<br/>de l'app]
        H2 --> H3{Anomalie ?}
        H3 -- Non --> H4[Logger la zone OK<br/>couverture++]
        H4 --> H1
        H3 -- Oui --> H5[Capturer les preuves<br/>screenshot + console + network]
        H5 --> H6[Analyser le codebase<br/>trouver la source]
        H6 --> H7[Rédiger le ticket<br/>dans draft/]
        H7 --> H8[Vérifier les doublons]
        H8 --> H1
    end

    subgraph REPORT["📊 Rapport"]
        direction TB
        R1[Générer le rapport<br/>de session]
        R2[Zones couvertes<br/>Bugs trouvés<br/>Durée]
    end

    SETUP --> HUNT
    HUNT -- "temps écoulé<br/>ou couverture max" --> REPORT
```

### Configuration Bug Hunter

```json
{
  "bug_hunter": {
    "enabled": true,
    "max_concurrent_hunters": 2,
    "session_duration_minutes": 30,
    "strategies": ["happy_path", "edge_cases", "chaos", "security", "performance"],
    "strategy_rotation": "round_robin",
    "coverage_tracking": true,
    "auto_create_tickets": true,
    "container": {
      "reuse_existing": true,
      "port_range": [4001, 4099]
    },
    "dedup": {
      "similarity_threshold": 0.8,
      "check_against": ["draft", "pending", "in_progress", "done"]
    }
  }
}
```

---

## Diagramme 6 - Structure complète du backlog (mise à jour)

```
backlog/
├── draft/                              # 🆕 Tickets bruts, pas encore validés
│   ├── TASK-010-add-search.md          # Créé par humain via /ticket-new
│   ├── BUG-042-empty-email.md          # Créé par Bug Hunter
│   └── TASK-011-refactor-db.md         # Créé par /ticket-from-spec
│
├── rejected/                           # 🆕 Tickets rejetés par la quality gate
│   └── TASK-012-too-vague.md           # + rapport de rejet en commentaire
│
├── pending/                            # ✅ Validés, prêts pour exécution
│   ├── TASK-001-add-auth.md
│   └── BUG-039-fix-404.md
│
├── in_progress/                        # 🔄 En cours d'exécution par un worker
│   └── TASK-003-refactor-api.md
│
├── done/                               # ✅ Terminés + mergés
│   └── TASK-000-setup-project.md
│
├── failed/                             # ❌ Échoués après max retries
│   └── TASK-004-migrate-db.md
│
└── skipped/                            # ⏭️ Dépendance en échec
    └── TASK-005-add-migration-tests.md
```

---

## Diagramme 7 - Machine à états complète (avec draft)

```mermaid
stateDiagram-v2
    [*] --> draft/ : Ticket créé (humain ou bug hunter)

    draft/ --> pending/ : Quality gate ✅
    draft/ --> rejected/ : Quality gate ❌
    draft/ --> draft/ : Auto-fix + revalidation

    rejected/ --> draft/ : Correction (manuelle ou auto)

    pending/ --> in_progress/ : Worker disponible + dépendances OK
    pending/ --> skipped/ : Dépendance en échec

    in_progress/ --> merging : Unit ✅ + E2E ✅
    in_progress/ --> failed/ : Max retries
    in_progress/ --> pending/ : Interruption système

    merging --> done/ : Merge réussi
    merging --> in_progress/ : Conflit → rebase
    merging --> failed/ : Conflit non résolvable

    failed/ --> pending/ : Reset manuel
    skipped/ --> pending/ : Dépendance résolue

    done/ --> [*]
```

---

## Diagramme 8 - Flux d'enrichissement code-aware

À chaque ticket créé, Claude explore systématiquement le codebase pour
enrichir le ticket avec du contexte concret.

```mermaid
flowchart TD
    INPUT["📝 Ticket brut<br/>(description + intentions)"] --> SCAN["🔍 Explorer le codebase"]

    SCAN --> S1["📂 Glob : trouver les fichiers<br/>liés aux mots-clés du ticket"]
    SCAN --> S2["🔎 Grep : chercher les patterns<br/>fonctions, classes, routes concernées"]
    SCAN --> S3["📖 Read : lire les fichiers<br/>identifiés, comprendre le contexte"]

    S1 --> ENRICH
    S2 --> ENRICH
    S3 --> ENRICH

    ENRICH["🧠 Enrichir le ticket"] --> E1["📂 Fichiers concernés<br/>chemins exacts + lignes"]
    ENRICH --> E2["🏗️ Patterns existants<br/>conventions, frameworks,<br/>structures à suivre"]
    ENRICH --> E3["⚠️ Risques identifiés<br/>couplages, effets de bord,<br/>tests existants à adapter"]
    ENRICH --> E4["🔗 Dépendances détectées<br/>autres tickets qui touchent<br/>les mêmes fichiers"]
    ENRICH --> E5["🧪 Scénarios E2E enrichis<br/>basés sur les routes/pages<br/>existantes"]

    E1 --> OUTPUT["📋 Ticket enrichi<br/>dans draft/"]
    E2 --> OUTPUT
    E3 --> OUTPUT
    E4 --> OUTPUT
    E5 --> OUTPUT
```

---

## Résumé : les 3 types d'agents Claude

| Agent | Rôle | Déclencheur | Input | Output |
|-------|------|-------------|-------|--------|
| **🧑 Ticket Creator** | Créer des tickets de qualité | Humain via slash commands | Description libre ou spec | Tickets dans draft/ |
| **🤖 Bug Hunter** | Trouver des bugs en explorant l'app | Automatique (planifié ou continu) | App running + codebase | Tickets bug dans draft/ |
| **✅ Quality Gate** | Valider et enrichir les tickets | Automatique (watch sur draft/) | Tickets bruts dans draft/ | Tickets dans pending/ ou rejected/ |
| **👷 Ticket Worker** | Exécuter les tickets | Automatique (watch sur pending/) | Tickets dans pending/ | Code mergé + tickets dans done/ |
