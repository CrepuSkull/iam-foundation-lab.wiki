Welcome to the iam-foundation-lab wiki!

# IAM Foundation Lab · Wiki

Bienvenue dans le wiki du projet **iam-foundation-lab**.  
Ce wiki documente la démarche d'audit-remédiation IAM en 3 phases :  
de l'assainissement d'un AD hérité à la migration cloud et à la fédération d'identité.

---

## Navigation

| Page | Contenu |
|------|---------|
| **[AD Cleanup Guide](AD-Cleanup-Guide)** | Audit AD : scripts, détections, workflow d'assainissement |
| **[Migration Entra ID](Migration-Entra-ID)** | Checklist, accès conditionnel, validation post-synchro |
| **[Keycloak Architecture](Keycloak-Architecture)** | Fédération SAML/OIDC — architecture cible et roadmap |

---

## Philosophie du projet

> **On ne migre pas ce qu'on n'a pas nettoyé.**

Ce lab reproduit la séquence logique que j'applique en mission :

```
Phase 1 — Auditer          →  Photographier l'état réel de l'AD
                               Identifier : orphelins, inactifs, dérives RBAC, comptes admin à risque

Phase 2 — Assainir         →  Traiter les anomalies AVANT la migration
                               (via IAM-Lab-Identity-Lifecycle / leaver.ps1)

Phase 3 — Migrer           →  Azure AD Connect sécurisé
                               Politiques d'accès conditionnel (Zero Trust)
                               Validation post-synchronisation

Phase 4 — Fédérer          →  Keycloak pour les environnements hétérogènes
                               SAML 2.0 / OpenID Connect
```

---

## Structure du repo

```
iam-foundation-lab/
├── 1_ad_cleanup/
│   ├── audit-accounts.ps1     → Comptes inactifs, orphelins, hors-RBAC
│   ├── audit-admins.ps1       → Comptes à privilèges élevés
│   └── README.md
├── 2_azure_ad_path/
│   ├── pre-migration-checklist.md    → 20 points avant Azure AD Connect
│   ├── conditional-access-policies.md → 5 politiques Zero Trust
│   ├── rbac-entra-model.md           → Mapping rôles Entra ↔ groupes métier
│   ├── sync-validation.ps1           → Vérification post-synchro
│   └── README.md
└── 3_keycloak_path/
    ├── architecture.md        → Modèle de fédération documenté
    └── README.md
```

---

## Relation avec IAM-Lab-Identity-Lifecycle

Ces deux repos forment un écosystème complémentaire couvrant l'ensemble du spectre IAM :

```
iam-foundation-lab
│
├── Phase 1 : Audit AD        ← Photographie de l'existant
├── Phase 2 : Migration cloud ← Transformation de l'infrastructure
└── Phase 3 : Fédération      ← Ouverture aux environnements hybrides
                                        │
                                        ▼
                          IAM-Lab-Identity-Lifecycle
                          │
                          ├── Joiner (arrivées)
                          ├── Mover  (mutations)
                          ├── Leaver (départs)
                          └── Audit  (contrôle continu)
```

**En pratique :** iam-foundation-lab construit et assainit le référentiel.  
IAM-Lab-Identity-Lifecycle l'opère au quotidien.

---

## Retour d'expérience — VM Buildings Solutions (2020–2023)

Ce lab est le prolongement documenté d'une mission réelle.

**Contexte :** migration AD → Entra ID sur 300+ identités.

**Ce qui a bloqué la migration sans audit préalable :**
- 23 comptes d'anciens collaborateurs toujours actifs
- Plusieurs UPN en `@vmbuildings.local` incompatibles avec Azure AD Connect
- 4 comptes avec `PasswordNeverExpires` dont 2 dans des groupes admin

**Ce que l'audit préalable a permis :**
- Migration sans transfert de dette vers le cloud
- Politiques d'accès conditionnel déployées dès J+7 post-migration
- Zéro incident de synchronisation lors du déploiement Azure AD Connect

---

*Auteur : Arnaud MONTCHO — Consultant IAM/IGA — [github.com/CrepuSkull](https://github.com/CrepuSkull)*
