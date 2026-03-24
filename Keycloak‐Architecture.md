# Keycloak — Architecture de Fédération

> Phase 3 du lab — en cours d'implémentation.  
> Cette page documente l'architecture cible et les décisions de conception.

---

## Contexte et cas d'usage

Microsoft Entra ID couvre la majorité des besoins d'authentification dans les environnements Microsoft.  
Mais dans les organisations avec un parc applicatif hétérogène, certaines applications :

- Ne supportent pas OIDC / SAML nativement
- Sont hébergées on-premise ou chez un autre cloud provider
- Nécessitent une authentification Kerberos / LDAP legacy

**Keycloak répond à ce besoin :** il sert d'Identity Broker entre Entra ID (IdP principal)  
et les applications qui ne parlent pas directement à Entra.

---

## Architecture cible

```
┌─────────────────────────────────────────────────────┐
│                    Utilisateur                       │
└───────────────────────┬─────────────────────────────┘
                        │ Accès à une application
                        ▼
┌─────────────────────────────────────────────────────┐
│              Keycloak (Identity Broker)              │
│                   realm: lab.local                   │
│                                                      │
│  Identity Provider configuré :                       │
│  → Microsoft Entra ID (OIDC / SAML 2.0)             │
└──────┬──────────────────────────────────────────────┘
       │ Redirect vers Entra pour authentification
       ▼
┌─────────────────────────────────────────────────────┐
│            Microsoft Entra ID (IdP principal)        │
│  → Authentification + MFA                           │
│  → Renvoi du jeton signé à Keycloak                 │
└──────┬──────────────────────────────────────────────┘
       │ Jeton validé — SSO établi
       ▼
┌─────────────────────────────────────────────────────┐
│  Keycloak distribue l'accès aux applications :       │
│  ├── Application A  (SAML 2.0)                      │
│  ├── Application B  (OpenID Connect / OAuth 2.0)    │
│  └── Application C  (LDAP / Kerberos legacy)        │
└─────────────────────────────────────────────────────┘
```

**Résultat pour l'utilisateur :** une seule authentification Entra (avec MFA) donne accès à toutes les applications, y compris celles qui ne supportent pas Entra nativement.

---

## Protocoles supportés

| Protocole | Usage | Cas d'usage typique |
|-----------|-------|---------------------|
| **SAML 2.0** | Fédération d'identité | Applications métier anciennes, SaaS enterprise |
| **OpenID Connect** | Authentification moderne | Applications web, APIs REST |
| **OAuth 2.0** | Délégation d'accès | APIs, microservices |
| **LDAP** | Annuaire legacy | Applications qui ne supportent que LDAP |

---

## Décisions de conception

### Pourquoi Keycloak plutôt que Entra seul ?

| Besoin | Entra seul | Keycloak + Entra |
|--------|-----------|-----------------|
| Applications Microsoft 365 | ✅ | ✅ |
| Applications SAML legacy | ⚠️ Limité | ✅ |
| Environnements multi-cloud | ⚠️ Complexe | ✅ |
| Réduction dépendance vendor | ❌ | ✅ |
| Coût (open source) | Licences Azure AD P2 | Gratuit |

### Keycloak comme couche d'abstraction
En positionnant Keycloak comme broker, les applications ne connaissent que Keycloak.  
Si l'organisation migre de Entra vers un autre IdP, seule la configuration Keycloak change —  
les applications ne sont pas impactées.

---

## Roadmap d'implémentation

| Étape | Description | Statut |
|-------|-------------|--------|
| 1 | Installation Keycloak via Docker Compose | 🔜 Prévu |
| 2 | Création du realm `lab.local` | 🔜 Prévu |
| 3 | Configuration Entra ID comme Identity Provider | 🔜 Prévu |
| 4 | Application OIDC de test (app Node.js simple) | 🔜 Prévu |
| 5 | Application SAML de test | 🔜 Prévu |
| 6 | Mapping attributs Entra → Keycloak → Application | 🔜 Prévu |
| 7 | Documentation procédures et runbook | 🔜 Prévu |

---

## Docker Compose cible (provisoire)

```yaml
version: '3.8'
services:
  keycloak:
    image: quay.io/keycloak/keycloak:latest
    command: start-dev
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: ${KC_ADMIN_PASSWORD}
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: ${KC_DB_PASSWORD}
    ports:
      - "8080:8080"
    depends_on:
      - postgres

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: ${KC_DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

> ⚠️ En lab uniquement (`start-dev`). Ne pas utiliser en production sans configuration TLS.

---

## Ressources

- [Documentation officielle Keycloak](https://www.keycloak.org/documentation)
- [Intégration Azure AD / Keycloak — Microsoft Learn](https://learn.microsoft.com/en-us/azure/active-directory/saas-apps/keycloak-tutorial)
- [SAML 2.0 — OASIS Standard](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)

---

*[← Migration Entra ID](Migration-Entra-ID) · [Retour à l'accueil](Home)*
