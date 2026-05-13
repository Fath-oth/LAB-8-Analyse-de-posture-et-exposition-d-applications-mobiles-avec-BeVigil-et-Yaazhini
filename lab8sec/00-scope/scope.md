# 📋 Périmètre de l'Audit de Sécurité Mobile

**Référence :** LAB-MOBSEC-2025-001  
**Analyste :** Othmane Fath  
**Date :** 2025-05-10  
**Version du document :** 1.0

---

## 1. Objectif de l'Audit

Cet audit de sécurité a pour objectif d'identifier les vulnérabilités présentes dans l'application Android **MyTestApp** (`com.example.mytestapp`), développée dans le cadre d'un travail pratique précédent. L'analyse couvre les risques liés à la sécurité mobile selon le référentiel **OWASP MASVS v2.1**, en mettant l'accent sur :

- La protection des données sensibles stockées et transmises
- La sécurité de l'implémentation cryptographique
- La configuration de sécurité du manifeste Android
- L'exposition des composants applicatifs
- La gestion des secrets et des clés d'API

---

## 2. Périmètre Inclus (In-Scope)

| Élément                        | Description                                              |
|-------------------------------|----------------------------------------------------------|
| `MyTestApp.apk`               | Fichier APK complet soumis à l'analyse statique          |
| `AndroidManifest.xml`         | Configuration de l'application (permissions, composants) |
| Code source Java décompilé    | Via JADX — analyse des classes et de la logique métier   |
| Ressources XML                | Layouts, strings.xml, config réseau                      |
| Bibliothèques tierces embarquées | Volley, Google Maps SDK                              |
| Trafic réseau simulé          | Interception via Burp Suite en environnement de lab      |
| Stockage local                | SharedPreferences, SQLite, fichiers internes/externes    |

---

## 3. Périmètre Exclu (Out-of-Scope)

| Élément                              | Justification                                          |
|--------------------------------------|--------------------------------------------------------|
| Infrastructure backend (serveur API) | Non accessible dans le cadre académique                |
| Tests dynamiques en production       | Interdits — application non déployée                  |
| Analyse de trafic réseau réel        | Aucune connexion vers des tiers non autorisés          |
| Ingénierie sociale                   | Hors périmètre du lab                                 |
| Tests de charge / DoS                | Non pertinents pour un audit mobile statique           |
| Comptes ou données utilisateurs réels | Aucune donnée réelle n'est impliquée                 |

---

## 4. Autorisation Académique

> ⚠️ **DÉCLARATION IMPORTANTE**
>
> Ce test de sécurité est réalisé **exclusivement dans un cadre académique contrôlé**. L'application analysée a été **développée par l'analyste lui-même** dans le cadre d'un TP antérieur. Aucun système tiers, aucune infrastructure de production, et aucune donnée réelle n'ont été impliqués.
>
> L'ensemble des activités d'analyse décrites dans ce rapport sont conformes aux **politiques d'utilisation acceptable** de l'établissement d'enseignement et aux **lois en vigueur** sur la sécurité informatique (notamment la loi française relative à la fraude informatique — Article 323-1 du Code Pénal, et son équivalent marocain).

**Responsable pédagogique validant le périmètre :** [Nom de l'encadrant]  
**Date de validation :** 2025-05-09  
**Signature :** ___________________________

---

## 5. Limites Éthiques

1. **Confidentialité** : Aucun secret ou donnée sensible réelle ne sera divulgué hors du rapport académique.
2. **Non-nuisance** : Aucune action destructrice ni modification de systèmes tiers n'a été réalisée.
3. **Proportionnalité** : Les techniques utilisées sont strictement proportionnées aux objectifs pédagogiques.
4. **Responsabilité** : L'analyste s'engage à signaler tout incident imprévu à l'encadrant dans les meilleurs délais.
5. **Données personnelles** : Aucune collecte de données à caractère personnel (RGPD).

---

## 6. Méthodologie Adoptée

```
Phase 1 — Reconnaissance externe   → BeVigil OSINT
Phase 2 — Analyse statique locale  → Yaazhini + JADX + APKTool
Phase 3 — Triage et consolidation  → Matrice CSV + Mapping OWASP
Phase 4 — Rapport final            → Synthèse executive
```

---

## 7. Critères de Sévérité (CVSS v3.1)

| Niveau       | Score CVSS | Couleur  |
|--------------|------------|----------|
| Critique     | 9.0 – 10.0 | 🔴       |
| Élevé        | 7.0 – 8.9  | 🟠       |
| Moyen        | 4.0 – 6.9  | 🟡       |
| Faible       | 0.1 – 3.9  | 🟢       |
| Informatif   | N/A        | ⚪       |

---

*Document approuvé pour usage académique — LAB-MOBSEC-2025-001*
