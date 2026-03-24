# Migration Microsoft Entra ID

> Documenter, sécuriser et valider la migration d'un Active Directory on-premise  
> vers Microsoft Entra ID (anciennement Azure AD).

---

## Prérequis absolus avant de commencer

L'AD doit être propre. Les anomalies HIGH de `audit-accounts.ps1` et `audit-admins.ps1`  
doivent être résolues. Voir **[AD Cleanup Guide](AD-Cleanup-Guide)**.

**Les 3 pièges les plus fréquents :**

### Piège 1 — Les UPN en `.local`
Azure AD Connect ne synchronise pas les UPN en `@domaine.local`.  
Tous les comptes doivent avoir un UPN en `@domaine.com` avant la synchro.

```powershell
# Identifier les UPN problématiques
Get-ADUser -Filter {UserPrincipalName -like "*.local"} | Select SamAccountName, UserPrincipalName

# Corriger
Set-ADUser -Identity "jdupont" -UserPrincipalName "jdupont@entreprise.com"
```

### Piège 2 — Les comptes orphelins migrés
Un compte orphelin dans l'AD sera synchronisé dans Entra ID et y survivra.  
Il aura une identité cloud sans propriétaire RH.  
→ **Traiter tous les orphelins AVANT la migration.**

### Piège 3 — Les doublons proxyAddresses
Des attributs `proxyAddresses` dupliqués bloquent silencieusement la synchronisation.  
Azure AD Connect rapportera une erreur de synchro sans l'identifier clairement.

```powershell
# Détecter les doublons
Get-ADUser -Filter * -Properties proxyAddresses |
  Group-Object { ($_.proxyAddresses | Where-Object {$_ -match "^SMTP:"}) } |
  Where-Object Count -gt 1
```

---

## Checklist pré-migration — 20 points

Disponible dans `2_azure_ad_path/pre-migration-checklist.md`.

### Bloc 1 — Prérequis AD (8 points)
- [ ] Tous les Leavers désactivés (audit-accounts.ps1 validé)
- [ ] Aucun orphelin actif sans EmployeeID
- [ ] Comptes admin avec compte standard séparé
- [ ] Attribut `mail` renseigné pour tous les comptes à migrer
- [ ] UPN en `@domaine.com` (pas de `.local`)
- [ ] Pas de doublons `proxyAddresses`
- [ ] `EmployeeID` renseigné sur tous les comptes actifs
- [ ] Groupes nommés selon convention RBAC

### Bloc 2 — Azure AD Connect (6 points)
- [ ] Compte de service dédié (droits minimaux — pas de Domain Admin)
- [ ] **Staging mode activé pour la première synchro**
- [ ] OUs à synchroniser explicitement sélectionnées
- [ ] OU Quarantine et comptes de service exclus du périmètre de synchro
- [ ] Mode d'authentification défini (Password Hash Sync / Pass-through)
- [ ] Synchro initiale validée en staging avant activation

### Bloc 3 — Post-synchronisation (6 points)
- [ ] Nombre de comptes Entra = nombre attendu (exécuter `sync-validation.ps1`)
- [ ] Aucune erreur dans Azure AD Connect Health
- [ ] Groupes synchronisés et correctement mappés
- [ ] Comptes désactivés AD = désactivés Entra (tester sur 5 samples)
- [ ] MFA activé sur tous les comptes admin
- [ ] Politique d'accès conditionnel de base activée

---

## Politiques d'accès conditionnel

Disponibles dans `2_azure_ad_path/conditional-access-policies.md`.

### Ordre de déploiement recommandé

```
Semaine 1 : POLICY-001 — MFA Admin obligatoire
            → Report-only 48h → Activer
            → Priorité absolue : un compte admin sans MFA annule tous les autres contrôles

Semaine 2 : POLICY-002 — MFA hors réseau d'entreprise
            → Report-only 48h → Activer
            → Couvre les accès depuis l'extérieur (télétravail, déplacements)

Semaine 3 : POLICY-003 — Blocage géolocalisation
            → Report-only 72h → Activer
            → Bloquer les pays hors périmètre (adapter selon contexte)

Semaine 4 : POLICY-004 — Conformité device (Finance / RH)
            → Après déploiement Intune
            → Les données sensibles nécessitent un device géré et conforme
```

### Règle d'or : toujours Report-only d'abord

> Ne jamais activer une politique d'accès conditionnel directement en production.  
> Le mode Report-only enregistre les impacts sans bloquer les utilisateurs.  
> Analyser le rapport 48h minimum avant activation.

### Comptes break-glass — obligatoires

Avant d'activer la moindre politique, créer 2 comptes break-glass :
- Créés directement dans Entra (hors synchronisation AD)
- Exclus de **toutes** les politiques d'accès conditionnel
- Credentials stockés en coffre physique (2 personnes requises)
- Alerte immédiate si connexion détectée

> Sans compte break-glass, une politique mal configurée peut verrouiller tous les administrateurs.

---

## Validation post-synchronisation

```powershell
# Exécuter après la première synchro
.\2_azure_ad_path\sync-validation.ps1
```

Le script compare le snapshot AD source avec l'état Entra ID et détecte :
- Comptes AD non synchronisés (migration manquée)
- Comptes présents dans Entra sans source AD (comptes créés directement dans le cloud)

**Sortie attendue si synchronisation propre :**
```
Comptes AD source    : 312
Comptes Entra        : 312
Anomalies détectées  : 0
[OK] Synchronisation validée
```

---

## Retour d'expérience — VM Buildings Solutions

**Chronologie de la migration :**

| Semaine | Action | Résultat |
|---------|--------|----------|
| S-4 | `audit-accounts.ps1` | 23 Leavers détectés, 8 orphelins |
| S-3 | Remédiation via `leaver.ps1` | AD assaini — 0 anomalie HIGH restante |
| S-2 | Checklist pré-migration | 3 UPN `.local` corrigés, `mail` renseigné |
| S-1 | Staging mode Azure AD Connect | 312 comptes validés sans erreur |
| S0  | Activation synchro | 0 incident |
| S+1 | `sync-validation.ps1` | 2 comptes manquants détectés et corrigés |
| S+1 | Déploiement POLICY-001 (MFA Admin) | Report-only 48h → Activé |
| S+4 | POLICY-002 (MFA hors réseau) | Activé après validation |

---

*[← AD Cleanup Guide](AD-Cleanup-Guide) · [Keycloak Architecture →](Keycloak-Architecture)*
