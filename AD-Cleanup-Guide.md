# AD Cleanup Guide

> L'audit AD est le point de départ de toute mission IAM.  
> Un référentiel non audité avant migration transfère sa dette dans le cloud.

---

## Pourquoi l'AD accumule de la dette identitaire

Un Active Directory hérité présente systématiquement les mêmes dérives :

| Dérive | Cause fréquente | Risque |
|--------|----------------|--------|
| Comptes d'anciens collaborateurs actifs | Process RH/IT non synchronisé | Accès non autorisé à des ressources internes |
| Comptes sans groupe d'appartenance | Créations manuelles hors processus | Surface d'attaque invisible |
| `PasswordNeverExpires` généralisé | Configuration initiale jamais révisée | Comptes avec credentials anciens, potentiellement compromis |
| Comptes admin utilisés au quotidien | Mauvaise configuration initiale | Violation SoD, surface d'attaque admin élargie |
| Comptes sans EmployeeID | Absence de source RH autoritaire | Impossibilité de rapprocher avec la RH |

**Ces 5 dérives sont les premières vérifiées lors d'un audit ISO 27001.**

---

## Script 1 — audit-accounts.ps1

### Objectif
Produire un état des lieux complet des comptes utilisateurs en moins de 10 minutes.

### Exécution

```powershell
# Mode lab (données simulées — aucun AD requis)
cd 1_ad_cleanup
.\audit-accounts.ps1

# Mode production (AD réel — RSAT requis)
.\audit-accounts.ps1 -UseRealAD -InactivityDays 90
```

### 5 contrôles effectués

**Contrôle 1 — Inactivité prolongée**
```
Seuil : 90 jours (paramétrable)
Niveau : HIGH
Action : Désactiver via leaver.ps1 après confirmation RH
```

**Contrôle 2 — Compte désactivé avec groupes actifs**
```
Symptôme : Enabled = False mais MemberOf non vide
Niveau : MEDIUM
Action : Supprimer de tous les groupes
Risque  : Si le compte est réactivé, les droits sont toujours là
```

**Contrôle 3 — Aucun groupe d'appartenance**
```
Symptôme : MemberOf vide sur compte actif
Niveau : MEDIUM
Action  : Affecter à un groupe RBAC ou désactiver
```

**Contrôle 4 — PasswordNeverExpires**
```
Niveau : MEDIUM
Action : Forcer changement au prochain logon
         `Set-ADUser -ChangePasswordAtLogon $true`
```

**Contrôle 5 — Aucun EmployeeID**
```
Niveau : MEDIUM
Action : Rapprocher avec RH ou traiter comme orphelin
```

### Exemple de sortie

```
[2026-03-24 10:15:00] [INFO] Comptes AD analysés : 47
[2026-03-24 10:15:01] [HIGH] ancien.admin [HIGH] — Inactif depuis 200 jours | PasswordNeverExpires
[2026-03-24 10:15:01] [HIGH] smoreau [HIGH] — EmployeeID absent
[2026-03-24 10:15:01] [WARN] pduval [MEDIUM] — Inactif depuis 95 jours
[2026-03-24 10:15:01] [INFO] FIN AUDIT — 4 anomalie(s) sur 47 comptes
```

---

## Script 2 — audit-admins.ps1

### Objectif
Audit ciblé sur les comptes à privilèges élevés — seuil d'inactivité plus strict (30 jours).

### Exécution

```powershell
.\audit-admins.ps1

# Cibler des groupes spécifiques
.\audit-admins.ps1 -AdminGroups "Domain Admins,GRP_IT_ADMINS,Backup Operators" -InactivityDays 30
```

### 5 contrôles spécifiques aux comptes admin

| Contrôle | Niveau | Justification |
|----------|--------|---------------|
| Admin inactif > 30 jours | HIGH | Un compte admin dormant est une cible de choix |
| Pas de compte standard séparé | HIGH | Violation SoD — usage quotidien avec droits admin |
| MFA non enregistré | HIGH | Premier contrôle ISO 27001 A.8.5 |
| `PasswordNeverExpires` | HIGH | Credentials anciens sur compte privilégié |
| Aucun EmployeeID | MEDIUM | Service account ou compte fantôme à documenter |

### La règle des deux comptes

```
❌ Mauvaise pratique : jdupont (Domain Admin) utilisé au quotidien
✅ Bonne pratique   :
   jdupont       → compte standard (messagerie, navigation, usage quotidien)
   a-jdupont     → compte admin (opérations d'administration uniquement)
```

Un auditeur ISO 27001 vérifiera systématiquement si les administrateurs ont deux comptes distincts.

---

## Workflow complet d'assainissement

```
Étape 1 : Export snapshot AD
          .\export-ad-snapshot.ps1 --label "baseline"
          → Photographie initiale — comparaison avant/après

Étape 2 : Audit comptes standards
          .\audit-accounts.ps1
          → Rapport CSV avec classification des risques

Étape 3 : Audit comptes admin
          .\audit-admins.ps1
          → Focus sur la surface d'attaque critique

Étape 4 : Remédiation
          → HIGH  : leaver.ps1 (après confirmation RH)
          → MEDIUM: traitement sous 30 jours, documenter la décision
          → LOW   : affecter un groupe RBAC ou désactiver

Étape 5 : Export snapshot post-cleanup
          .\export-ad-snapshot.ps1 --label "post-cleanup"
          → Comparer avec la baseline : preuve de l'assainissement

Étape 6 : Documentation
          → Rapport d'audit finalisé = livrable pour l'auditeur
```

---

## Lien avec la migration Entra ID

Une fois l'audit AD terminé et les anomalies traitées :

→ **[Migration Entra ID](Migration-Entra-ID)** — pré-migration checklist (20 points)

> Règle absolue : toutes les anomalies HIGH doivent être résolues  
> avant de lancer Azure AD Connect.

---

*[← Retour à l'accueil](Home) · [Migration Entra ID →](Migration-Entra-ID)*
