# Claude Code Autonomy System - Architecture

## Vue d'ensemble

Système complet de gestion autonome d'un backlog par Claude Code.

**Deux documents :**
- **[architecture.md](architecture.md)** (ce fichier) - Pipeline d'exécution : workers, sandboxes, merge
- **[ticket-pipeline.md](ticket-pipeline.md)** - Pipeline d'alimentation : création, bug hunting, quality gate

**Pipeline d'exécution :** Les tâches validées dans `pending/` sont traitées **en parallèle**.
Chaque tâche obtient son propre **git worktree** monté dans une **sandbox Docker isolée**.
Un **pool de workers** configurable traite N tâches simultanément. Les résultats validés
(tests unitaires + **E2E via Claude in Chrome**) passent dans une **file de merge
sérialisée** pour être intégrés à la branche principale.

**Pipeline d'alimentation :** Les tickets sont créés par l'**humain** (slash commands) ou
par des **Bug Hunters autonomes** (Claude explore l'app et crée des tickets bugs). Tous
les tickets passent par `draft/` puis par une **quality gate automatique** avant d'entrer
dans `pending/`. Voir [ticket-pipeline.md](ticket-pipeline.md) pour le détail.

---

## Diagramme 1 - Flux principal (orchestration parallèle)

```mermaid
flowchart TD
    START([🚀 Lancement du système]) --> SCAN[📂 Scanner backlog/pending/<br/>Lister les fichiers .md]
    SCAN --> RESOLVE[🔗 Résoudre les dépendances<br/>Construire le graphe DAG]
    RESOLVE --> READY[📋 Identifier les tâches prêtes<br/>depends_on satisfaites ou vide]

    READY --> SLOTS{Slots workers<br/>disponibles ?}
    SLOTS -- Non --> WAIT_SLOT[⏳ Attendre qu'un<br/>worker se libère]
    WAIT_SLOT --> SLOTS

    SLOTS -- Oui --> DISPATCH[📤 Dispatcher N tâches<br/>vers les workers libres]

    DISPATCH --> W1[👷 Worker 1<br/>TASK-001 → sandbox:3001]
    DISPATCH --> W2[👷 Worker 2<br/>TASK-002 → sandbox:3002]
    DISPATCH --> WN[👷 Worker N<br/>TASK-00N → sandbox:300N]

    W1 --> RESULT1[Résultat]
    W2 --> RESULT2[Résultat]
    WN --> RESULTN[Résultat]

    RESULT1 --> MERGE_Q
    RESULT2 --> MERGE_Q
    RESULTN --> MERGE_Q

    MERGE_Q[🔀 File de merge<br/>sérialisée FIFO] --> MERGE_ONE{Merge<br/>réussi ?}

    MERGE_ONE -- Oui --> MOVE_DONE[📂 in_progress/ → done/]
    MERGE_ONE -- Non, conflit --> REBASE[🔄 Rebase + re-test<br/>dans la sandbox]
    REBASE --> MERGE_Q

    MOVE_DONE --> MORE{Tâches restantes<br/>dans pending/ ?}
    MORE -- Oui --> SCAN
    MORE -- Non, workers actifs --> WAIT_ALL[⏳ Attendre les<br/>workers en cours]
    WAIT_ALL --> MORE
    MORE -- Non, tout fini --> DONE([✅ Backlog terminé<br/>Rapport final])
```

---

## Diagramme 2 - Flux d'un worker (1 tâche dans 1 sandbox)

```mermaid
flowchart TD
    RECV([📥 Recevoir tâche]) --> MOVE1[🔒 mv pending/ → in_progress/]

    MOVE1 --> WORKTREE[🌿 git worktree add<br/>.worktrees/TASK-ID<br/>-b task/TASK-ID-slug]
    WORKTREE --> SANDBOX[🐳 Créer sandbox Docker<br/>Volume : worktree monté<br/>Port dédié attribué par le pool]

    SANDBOX --> PLAN[🧠 Claude analyse la tâche<br/>Lire le .md dans le worktree]
    PLAN --> EXECUTE[⚡ Claude code dans la sandbox<br/>modifie le worktree isolé]

    EXECUTE --> UNIT{🧪 Tests unitaires ?}
    UNIT -- Non --> FIX[🔧 Claude corrige]
    FIX --> RETRY{Tentatives<br/>restantes ?}
    RETRY -- Oui --> EXECUTE
    RETRY -- Non --> TEARDOWN_F[🗑️ Teardown :<br/>docker rm + worktree remove]
    TEARDOWN_F --> FAIL_SIGNAL([❌ Signal échec<br/>→ orchestrateur])

    UNIT -- Oui --> REBUILD[🔄 Rebuild app dans sandbox]
    REBUILD --> HEALTH[⏳ Health check :PORT]
    HEALTH --> E2E[🌐 Claude in Chrome<br/>onglet dédié → localhost:PORT]

    E2E --> E2E_OK{E2E OK ?}
    E2E_OK -- Non --> FIX
    E2E_OK -- Oui --> COMMIT[📦 Git commit<br/>dans le worktree]
    COMMIT --> SUCCESS_SIGNAL([✅ Signal succès<br/>→ file de merge])
```

---

## Diagramme 3 - Gestion du parallélisme

```mermaid
flowchart LR
    subgraph POOL["👷 Worker Pool (max_concurrent configurable)"]
        direction TB
        W1["Worker 1<br/>🌿 .worktrees/TASK-001<br/>🐳 sandbox:3001<br/>🌐 Chrome tab 1"]
        W2["Worker 2<br/>🌿 .worktrees/TASK-003<br/>🐳 sandbox:3002<br/>🌐 Chrome tab 2"]
        W3["Worker 3<br/>🌿 .worktrees/TASK-005<br/>🐳 sandbox:3003<br/>🌐 Chrome tab 3"]
        W4["Worker 4<br/>💤 idle<br/>en attente"]
    end

    subgraph RESOURCES["🔌 Resource Allocator"]
        PA["Port pool : 3001-3099<br/>Worktrees : .worktrees/<br/>Attribue / libère au teardown"]
    end

    subgraph DAG["🔗 Dependency Graph"]
        T1[TASK-001] --> T3[TASK-003]
        T2[TASK-002] --> T4[TASK-004]
        T5[TASK-005]
        T3 --> T6[TASK-006]
    end

    subgraph MQ["🔀 Merge Queue"]
        direction TB
        MQ1["① TASK-005 (prêt)"]
        MQ2["② TASK-001 (en attente)"]
        MQ3["③ ..."]
    end

    DAG -- tâches prêtes --> POOL
    RESOURCES -- port + worktree --> POOL
    POOL -- succès --> MQ
    MQ -- merge sérialisé --> MAIN["🌿 main branch"]
```

---

## Diagramme 4 - File de merge et gestion des conflits

```mermaid
flowchart TD
    QUEUE[🔀 Merge Queue<br/>FIFO] --> LOCK[🔒 Acquérir le lock merge<br/>1 seul merge à la fois]
    LOCK --> TRY_MERGE{🌿 Sur le repo principal :<br/>git merge task/TASK-ID ?}

    TRY_MERGE -- Succès, fast-forward --> DONE_MERGE[✅ Merge OK]
    TRY_MERGE -- Succès, 3-way --> UNIT_RE{🧪 Re-run tests<br/>post-merge dans le worktree ?}
    UNIT_RE -- OK --> DONE_MERGE
    UNIT_RE -- Fail --> CONFLICT

    TRY_MERGE -- Conflit --> CONFLICT[⚠️ Conflit détecté]
    CONFLICT --> REBASE[🔄 Dans le worktree :<br/>git rebase main<br/>Claude résout les conflits]
    REBASE --> REBUILD[Rebuild + re-test<br/>unit + E2E dans la sandbox]
    REBUILD --> RETEST{Tests OK<br/>post-rebase ?}
    RETEST -- Oui --> TRY_MERGE
    RETEST -- Non --> RETRY_COUNT{Retries<br/>restants ?}
    RETRY_COUNT -- Oui --> REBASE
    RETRY_COUNT -- Non --> PARK[🅿️ Parker la tâche<br/>in_progress/ → failed/<br/>nécessite intervention]

    DONE_MERGE --> RELEASE[🔓 Libérer le lock merge]
    RELEASE --> CLEANUP[🗑️ git worktree remove<br/>+ docker rm sandbox]
    CLEANUP --> NOTIFY[📢 Notifier les autres workers<br/>main a avancé]
    NOTIFY --> NEXT[Tâche suivante<br/>dans la queue]
```

---

## Diagramme 5 - Structure du projet

```
claude_code_autonomy_system/
├── backlog/
│   ├── draft/                          # Tickets bruts (humain ou bug hunter)
│   │   ├── TASK-010-add-search.md
│   │   └── BUG-042-empty-email.md
│   ├── rejected/                       # Rejetés par la quality gate
│   │   └── TASK-012-too-vague.md
│   ├── pending/                        # Validés, prêts pour exécution
│   │   ├── TASK-001-add-auth.md
│   │   ├── TASK-002-fix-login-bug.md
│   │   └── TASK-003-add-dashboard.md
│   ├── in_progress/                    # En cours (1 par worker actif)
│   ├── done/                           # Terminées + mergées
│   ├── failed/                         # Échouées ou conflits non résolus
│   └── skipped/                        # Dépendance en échec
│
├── config.json                         # Configuration système + parallélisme
├── execution_log.json                  # Historique de toutes les exécutions
├── report.md                           # Rapport lisible
│
├── orchestrator/                       # Scripts d'orchestration
│   ├── run.sh                          # Point d'entrée
│   ├── scheduler.sh                    # DAG + sélection tâches prêtes
│   ├── worker.sh                       # Logique d'un worker
│   ├── sandbox.sh                      # Gestion Docker (create/teardown)
│   ├── worktree.sh                     # Gestion git worktree (add/remove)
│   ├── port-allocator.sh               # Attribution/libération des ports
│   ├── merge-queue.sh                  # File de merge sérialisée
│   └── e2e-runner.sh                   # Lancement tests browser
│
└── target-app/                         # L'application cible (git repo)
    ├── .worktrees/                     # Worktrees actifs (gitignored)
    │   ├── TASK-001/                   # Worktree isolé pour TASK-001
    │   │   └── (copie de travail complète)
    │   └── TASK-002/                   # Worktree isolé pour TASK-002
    │       └── (copie de travail complète)
    ├── Dockerfile                      # Comment builder l'app
    ├── docker-compose.yml              # Services annexes (DB, cache...)
    └── src/                            # Code source (branche main)
```

### Format d'un fichier tâche (.md)

```markdown
---
id: TASK-001
priority: 1
tags: [feature, auth]
depends_on: [TASK-000]
created_at: 2026-02-20T10:00:00Z
---
# Ajouter l'authentification JWT

## Contexte
L'API n'a actuellement aucune couche d'auth...

## Critères d'acceptation
- [ ] Endpoint POST /auth/login
- [ ] Middleware de vérification du token
- [ ] Tests unitaires passent

## Fichiers concernés
- src/middleware/auth.ts
- src/routes/auth.ts

## Scénarios E2E (Claude in Chrome)

### Scénario 1 - Login réussi
1. Naviguer vers /login
2. Remplir le champ email avec "test@example.com"
3. Remplir le champ password avec "password123"
4. Cliquer sur le bouton "Se connecter"
5. **Vérifier** : la page affiche "Bienvenue" et l'URL est /dashboard

### Scénario 2 - Login échoué
1. Naviguer vers /login
2. Remplir le champ email avec "bad@example.com"
3. Remplir le champ password avec "wrong"
4. Cliquer sur le bouton "Se connecter"
5. **Vérifier** : un message d'erreur "Identifiants invalides" est visible

### Scénario 3 - Accès protégé sans token
1. Naviguer directement vers /dashboard
2. **Vérifier** : redirection vers /login
```

Le **frontmatter YAML** porte les métadonnées machine (priorité, dépendances, dates).
Le **corps markdown** porte le contexte riche que Claude va lire pour comprendre la tâche.
La **section Scénarios E2E** décrit les tests navigateur en langage naturel que Claude in Chrome exécutera.
Le **statut** est déterminé par le dossier dans lequel se trouve le fichier.

---

## Diagramme 6 - Composants du système

```mermaid
flowchart TB
    subgraph INPUT["📥 Entrée"]
        BL[backlog/pending/]
        CFG[config.json]
        APP[target-app/]
    end

    subgraph ORCH["🎛️ Orchestrateur (hôte)"]
        SCHED[Scheduler + DAG<br/>Résout dépendances<br/>Identifie tâches prêtes]
        WTMGR[Worktree Manager<br/>git worktree add/remove]
        PMGR[Port Allocator<br/>Attribue/libère ports]
        SMGR[Sandbox Manager<br/>Crée/détruit containers]
        WPOOL[Worker Pool<br/>max_concurrent workers]
        MQUEUE[Merge Queue<br/>FIFO + lock exclusif]
    end

    subgraph WORKTREES["🌿 Git Worktrees (1 par tâche)"]
        WT1[".worktrees/TASK-001<br/>branche task/TASK-001"]
        WT2[".worktrees/TASK-002<br/>branche task/TASK-002"]
        WTN[".worktrees/TASK-00N<br/>branche task/TASK-00N"]
    end

    subgraph SANDBOXES["🐳 Sandboxes Docker (N simultanées)"]
        direction LR
        subgraph S1["sandbox:3001"]
            CC1[Claude Code] --> UNIT1[Tests]
            CC1 --> APP1[App :3001]
        end
        subgraph S2["sandbox:3002"]
            CC2[Claude Code] --> UNIT2[Tests]
            CC2 --> APP2[App :3002]
        end
        subgraph SN["sandbox:300N"]
            CCN[Claude Code] --> UNITN[Tests]
            CCN --> APPN[App :300N]
        end
    end

    subgraph CHROME["🌐 Claude in Chrome (hôte)"]
        TAB1[Tab 1 → :3001]
        TAB2[Tab 2 → :3002]
        TABN[Tab N → :300N]
    end

    subgraph OUTPUT["📤 Sortie"]
        LOGS[execution_log.json]
        REPORT[report.md]
        SCREENS[Screenshots E2E]
        MAIN[main branch<br/>merges sérialisés]
    end

    BL --> SCHED
    CFG --> SCHED
    CFG --> PMGR
    SCHED --> WPOOL
    WPOOL --> WTMGR
    WTMGR --> SMGR
    PMGR --> SMGR

    APP -- git worktree add --> WT1
    APP -- git worktree add --> WT2
    APP -- git worktree add --> WTN

    WT1 -- volume mount --> S1
    WT2 -- volume mount --> S2
    WTN -- volume mount --> SN

    APP1 --> TAB1
    APP2 --> TAB2
    APPN --> TABN

    S1 -- succès --> MQUEUE
    S2 -- succès --> MQUEUE
    SN -- succès --> MQUEUE
    MQUEUE -- merge 1 par 1 --> MAIN
    MQUEUE -- cleanup --> WTMGR
    WTMGR -- worktree remove --> WORKTREES
    SMGR -- docker rm --> SANDBOXES

    SMGR --> LOGS
    CHROME --> SCREENS
    LOGS --> REPORT
```

---

## Diagramme 7 - Machine à états d'une tâche

```mermaid
stateDiagram-v2
    [*] --> draft/ : Ticket créé (humain ou bug hunter)

    draft/ --> pending/ : Quality gate ✅
    draft/ --> rejected/ : Quality gate ❌
    draft/ --> draft/ : Auto-fix + revalidation
    rejected/ --> draft/ : Correction

    pending/ --> in_progress/ : Worker disponible + dépendances OK
    pending/ --> skipped/ : Dépendance en échec

    in_progress/ --> merging : Unit ✅ + E2E ✅ → file de merge
    in_progress/ --> failed/ : Max retries + teardown sandbox

    merging --> done/ : Merge réussi sur main
    merging --> in_progress/ : Conflit → rebase + re-test
    merging --> failed/ : Conflit non résolvable

    in_progress/ --> pending/ : Interruption système

    failed/ --> pending/ : Reset manuel
    skipped/ --> pending/ : Dépendance résolue

    done/ --> [*]
```

---

## Diagramme 8 - Séquence parallèle (2 workers)

```mermaid
sequenceDiagram
    participant O as Orchestrateur
    participant G as Git (repo principal)
    participant PA as Port Allocator
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant WT1 as Worktree TASK-001
    participant WT2 as Worktree TASK-002
    participant D1 as Sandbox :3001
    participant D2 as Sandbox :3002
    participant C1 as Chrome Tab 1
    participant C2 as Chrome Tab 2
    participant MQ as Merge Queue

    O->>O: Scanner pending/, résoudre DAG
    O->>O: TASK-001 et TASK-002 sont indépendantes

    par Création worktrees + sandboxes
        O->>G: git worktree add .worktrees/TASK-001 -b task/TASK-001
        G-->>WT1: Worktree créé
        O->>PA: Demander port → 3001
        O->>D1: docker run -v .worktrees/TASK-001:/workspace -p 3001:3000
        O->>W1: Dispatcher TASK-001
    and
        O->>G: git worktree add .worktrees/TASK-002 -b task/TASK-002
        G-->>WT2: Worktree créé
        O->>PA: Demander port → 3002
        O->>D2: docker run -v .worktrees/TASK-002:/workspace -p 3002:3000
        O->>W2: Dispatcher TASK-002
    end

    par Travail parallèle isolé
        W1->>WT1: Claude code dans le worktree
        W1->>D1: Tests unitaires dans la sandbox
        W1->>D1: Rebuild app
        W1->>C1: E2E → localhost:3001
        C1-->>W1: ✅ E2E OK
        W1->>WT1: git commit
    and
        W2->>WT2: Claude code dans le worktree
        W2->>D2: Tests unitaires dans la sandbox
        W2->>D2: Rebuild app
        W2->>C2: E2E → localhost:3002
        C2-->>W2: ✅ E2E OK
        W2->>WT2: git commit
    end

    W1->>MQ: TASK-001 prête à merger
    W2->>MQ: TASK-002 prête à merger

    rect rgb(255, 245, 230)
        Note over MQ,G: 🔒 Merge sérialisé (1 à la fois)
        MQ->>G: git checkout main && git merge task/TASK-001
        G-->>MQ: ✅ Fast-forward OK

        MQ->>G: git checkout main && git merge task/TASK-002
        alt Pas de conflit
            G-->>MQ: ✅ OK
        else Conflit
            G-->>MQ: ❌ Conflit
            MQ->>W2: Rebase nécessaire
            W2->>WT2: git rebase main
            W2->>D2: Re-test unit + E2E
            W2->>MQ: Prêt à re-merger
            MQ->>G: git merge task/TASK-002 (après rebase)
        end
    end

    par Cleanup parallèle
        O->>D1: docker stop + rm
        O->>G: git worktree remove .worktrees/TASK-001
        O->>PA: Libérer port 3001
    and
        O->>D2: docker stop + rm
        O->>G: git worktree remove .worktrees/TASK-002
        O->>PA: Libérer port 3002
    end
```

---

## config.json - Exemple

```json
{
  "target_app": {
    "path": "./target-app",
    "app_port": 3000,
    "health_endpoint": "/health",
    "health_timeout_seconds": 30
  },
  "worktree": {
    "base_path": ".worktrees",
    "cleanup_on_done": true,
    "cleanup_on_failed": false
  },
  "sandbox": {
    "image": "node:20",
    "dockerfile": "Dockerfile.sandbox",
    "port_range": [3001, 3099],
    "cleanup_images": false,
    "env": {
      "NODE_ENV": "development",
      "DATABASE_URL": "sqlite:///workspace/dev.db"
    }
  },
  "parallelism": {
    "max_concurrent": 4,
    "merge_strategy": "fifo",
    "rebase_on_conflict": true,
    "max_merge_retries": 2
  },
  "execution": {
    "max_retries": 3,
    "claude_mode": "claude --print",
    "test_command": "npm test",
    "build_command": "npm run build",
    "start_command": "npm start"
  },
  "git": {
    "main_branch": "main",
    "branch_prefix": "task/",
    "commit_message_template": "feat({{task_id}}): {{task_title}}",
    "auto_merge": true
  }
}
```

---

## Stack technique

| Composant | Techno | Justification |
|-----------|--------|---------------|
| Orchestrateur | Shell + Node | Boucle principale, gestion du pool |
| Backlog | Répertoire + Markdown | Un fichier .md par tâche, statut = dossier |
| Worker Pool | Processus concurrents | N workers, 1 worktree + 1 sandbox chacun |
| Isolation code | Git worktrees | Léger, pas de clone, branche isolée par tâche |
| Port Allocator | Script léger | Attribue/libère dans la range configurée |
| Sandbox | Docker + volume worktree | Isolation runtime, worktree monté en /workspace |
| Exécution code | `claude --print` ou SDK | Claude Code en mode programmatique |
| Tests E2E | Claude in Chrome (MCP) | 1 onglet par sandbox, tests en langage naturel |
| Merge Queue | Lock fichier + FIFO | Sérialise les merges, évite les race conditions |
| VCS | Git | Branches par tâche, merge sérialisé sur main |
| Logs | JSON + Markdown + Screenshots | Machine-readable + human-readable + visuel |

---

## Questions ouvertes

1. **Mode d'exécution Claude** : `claude --print` (one-shot) vs SDK (streaming) vs sous-processus interactif ?
2. **Docker Compose** : Faut-il supporter des services annexes (DB, Redis, etc.) par sandbox via docker-compose ?
3. **Chrome tabs** : Claude in Chrome peut-il gérer N onglets simultanément, ou faut-il sérialiser les E2E ?
4. **Merge conflicts** : Jusqu'où Claude peut-il résoudre des conflits automatiquement ?
5. **Notifications** : Webhook / Slack quand une tâche échoue ou quand le backlog est terminé ?
6. **Worktree et .git partagé** : Les worktrees partagent le même `.git` → les opérations git concurrentes (commit, rebase) sont-elles thread-safe ? (Réponse : oui, git utilise des lock files internes, mais les merges doivent rester sérialisés)
