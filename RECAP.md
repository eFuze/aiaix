# AIAIX — Récapitulatif lancement
**Date :** 27 février 2026

---

## Fichiers du projet

| Fichier | Description |
|---------|-------------|
| `aiaix.html` | Site principal (à déplacer ici depuis Downloads) |
| `aiaix-logo.html` | Logo en 3 versions (carré, horizontal, clair) |
| `RECAP.md` | Ce fichier |

---

## Hébergement — Netlify

- **URL Netlify :** `sweet-lolly-aab48c.netlify.app`
- **Domaine custom :** `aiaix.fr` + `www.aiaix.fr`
- **Déploiement :** Drag & drop du fichier `aiaix.html` sur le dashboard Netlify
- **Pour redéployer :** Aller sur Netlify → onglet "Deploys" → glisser-déposer le fichier mis à jour
- **Formulaire :** Netlify Forms natif (`data-netlify="true"`) — les soumissions arrivent dans Netlify → Forms

---

## DNS — Cloudflare (aiaix.fr)

> ⚠️ Les nameservers OVH ont été remplacés par Cloudflare. Ne plus toucher la Zone DNS OVH — tout se gère dans Cloudflare.

**Nameservers actifs :**
```
arturo.ns.cloudflare.com
rosemary.ns.cloudflare.com
```

**Records dans Cloudflare :**

| Type | Nom | Cible | Proxy | TTL |
|------|-----|-------|-------|-----|
| A | `aiaix.fr` | `75.2.60.5` | ✅ Proxied | Auto |
| CNAME | `www` | `sweet-lolly-aab48c.netlify.app` | ✅ Proxied | Auto |
| MX | `aiaix.fr` | `mx1/mx2/mx3.mail.ovh.net` | DNS only | Auto |
| TXT | `aiaix.fr` | `google-site-verification=XCOwwVaJQRPFLQiXBcLY8N4YzVBkU0RwiMmkBiLIkPE` | DNS only | Auto |
| TXT | `aiaix.fr` | `v=spf1 include:mx.ovh.com -all` | DNS only | Auto |

**SSL :** Cloudflare Universal SSL (géré automatiquement, pas par Netlify)

---

## Analytics

### Google Analytics 4
- **Measurement ID :** `G-B77KRLWRJQ`
- **Propriété :** AIAIX
- **Flux :** `https://aiaix.fr`
- **Dashboard :** [analytics.google.com](https://analytics.google.com)
- **Event custom :** `audit_request` déclenché à chaque soumission du formulaire

### Microsoft Clarity (heatmaps + sessions)
- **Project ID :** `vnvcmyol3f`
- **Dashboard :** [clarity.microsoft.com](https://clarity.microsoft.com)

---

## Google Search Console
- **Domaine vérifié :** `aiaix.fr`
- **Vérification :** record TXT (déjà en place dans OVH)
- **Indexation demandée :** oui (27/02/2026)
- **Dashboard :** [search.google.com/search-console](https://search.google.com/search-console)

---

## Google Business Profile
- **Statut :** en cours de création
- **Nom :** AIAIX
- **Catégorie :** Consultant en informatique
- **Description :**
  > AIAIX accompagne les PME et ETI de la région PACA dans leur transformation par l'intelligence artificielle. Basée à Aix-en-Provence, notre agence identifie les processus automatisables dans votre entreprise et déploie des solutions IA concrètes — en 4 semaines, avec un ROI mesurable. Spécialités : automatisation des tâches répétitives, traitement de documents, analyse de données, agents IA sur mesure. Secteurs : industrie, immobilier, santé, logistique, services, commerce. Premier rendez-vous : audit gratuit de vos processus, sans engagement.
- **À faire :** finaliser la vérification GBP (téléphone ou vidéo)

---

## Ce qui est intégré dans aiaix.html

### Formulaire d'audit (Netlify Forms)
- **Nom du form :** `audit-gratuit`
- **Champs :** Prénom, Email pro, Entreprise, Secteur, Effectif, Principal défi, Contexte (optionnel)
- **Réponse :** Les soumissions arrivent dans Netlify → Forms → `audit-gratuit`
- **Pour recevoir par email :** Netlify → Forms → paramétrer les notifications email

### Scripts inclus
```html
<!-- GA4 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-B77KRLWRJQ"></script>

<!-- Clarity -->
<!-- Project ID : vnvcmyol3f -->
```

---

## À faire — Prochaines étapes

- [ ] Finaliser Google Business Profile (vérification)
- [ ] Ajouter photo de profil GBP (utiliser `aiaix-logo.html` → Capture node screenshot)
- [ ] Configurer les notifications email dans Netlify Forms (pour recevoir les demandes d'audit)
- [ ] Ajouter un numéro de téléphone réel dans le site et GBP
- [ ] Google Search Console : surveiller l'indexation dans 48-72h
- [ ] Clarity : vérifier que les sessions s'enregistrent après 24h de trafic
- [ ] LinkedIn / Instagram : créer les profils avec le logo
- [ ] Campagne de prospection locale Aix pour générer les premiers leads

---

## Stack technique du site

- HTML/CSS/JS pur — zéro dépendance, zéro framework
- Fonts : Bebas Neue + Instrument Serif + DM Sans (Google Fonts)
- Palette : `#080808` (noir) + `#c8a96e` (or) + `#f8f6f2` (blanc)
- Hébergement : Netlify (gratuit, 100 form submissions/mois)
- SSL : Cloudflare Universal SSL (proxy actif, géré par Cloudflare)
- DNS : Cloudflare (nameservers changés depuis OVH le 27/02/2026)
