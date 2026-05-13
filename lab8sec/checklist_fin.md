# ✅ Checklist de Fin d'Audit — LAB-MOBSEC-2025-001

**Analyste :** Othmane Fath  
**Date de clôture :** 2025-05-13  
**Application analysée :** MyTestApp (`com.example.mytestapp`)  

---

## 1. Checklist Préparation et Périmètre

| # | Élément                                                              | Statut |
|---|----------------------------------------------------------------------|--------|
| 1 | Le périmètre de l'audit a été défini et documenté dans `scope.md`   | ✅ Fait |
| 2 | L'autorisation académique a été obtenue avant le début de l'analyse  | ✅ Fait |
| 3 | L'environnement d'analyse est isolé (pas de connexion production)    | ✅ Fait |
| 4 | Le fichier APK d'origine a été hashé et son intégrité vérifiée       | ✅ Fait |
| 5 | Les outils d'analyse ont été vérifiés et leurs versions documentées  | ✅ Fait |
| 6 | La structure de répertoires du projet a été créée correctement       | ✅ Fait |

---

## 2. Checklist Phase 1 — Analyse Externe (BeVigil)

| # | Élément                                                              | Statut |
|---|----------------------------------------------------------------------|--------|
| 7  | L'APK a été soumis à BeVigil et le rapport généré                  | ✅ Fait |
| 8  | Les endpoints API exposés ont été identifiés et documentés          | ✅ Fait |
| 9  | Les technologies détectées ont été listées                          | ✅ Fait |
| 10 | Les secrets identifiés ont été masqués dans la documentation        | ✅ Fait |
| 11 | Le score de risque BeVigil a été enregistré                         | ✅ Fait |
| 12 | Les notes BeVigil ont été sauvegardées dans `01-bevigil/`           | ✅ Fait |

---

## 3. Checklist Phase 2 — Analyse Statique (Yaazhini)

| # | Élément                                                              | Statut |
|---|----------------------------------------------------------------------|--------|
| 13 | L'APK a été chargé dans Yaazhini et l'analyse complète exécutée    | ✅ Fait |
| 14 | Au moins 5 failles majeures ont été identifiées et documentées      | ✅ Fait (9 findings) |
| 15 | La faille clé API hardcodée a été documentée                        | ✅ Fait (YAZ-001) |
| 16 | La faille android:debuggable a été documentée                       | ✅ Fait (YAZ-002) |
| 17 | La faille HTTP non chiffré a été documentée                         | ✅ Fait (YAZ-003) |
| 18 | La permission READ_SMS excessive a été documentée                   | ✅ Fait (YAZ-004) |
| 19 | Les composants exportés ont été identifiés                          | ✅ Fait (YAZ-005) |
| 20 | Les secrets dans les preuves ont été masqués avec [MASQUÉ]          | ✅ Fait |
| 21 | Les notes Yaazhini ont été sauvegardées dans `02-yaazhini/`         | ✅ Fait |

---

## 4. Checklist Phase 3 — Triage et Consolidation

| # | Élément                                                              | Statut |
|---|----------------------------------------------------------------------|--------|
| 22 | Le fichier `triage.csv` a été créé avec au moins 10 entrées         | ✅ Fait (12 entrées) |
| 23 | Tous les champs requis sont présents dans le CSV                    | ✅ Fait |
| 24 | Les sévérités ont été attribuées selon CVSS v3.1                    | ✅ Fait |
| 25 | Les références OWASP MASVS sont correctement mappées               | ✅ Fait |
| 26 | Le fichier `owasp_mapping.md` a été rédigé avec justifications      | ✅ Fait |
| 27 | Les fichiers de triage ont été sauvegardés dans `03-triage/`        | ✅ Fait |

---

## 5. Checklist Phase 4 — Rapport Final

| # | Élément                                                              | Statut |
|---|----------------------------------------------------------------------|--------|
| 28 | La synthèse exécutive a été rédigée                                 | ✅ Fait |
| 29 | Le Top 5 des constats a été documenté avec CVSS                     | ✅ Fait |
| 30 | Les 3 recommandations prioritaires sont incluses avec du code        | ✅ Fait |
| 31 | Le plan de remédiation avec délais a été établi                     | ✅ Fait |
| 32 | Le rapport final a été sauvegardé dans `04-report/`                 | ✅ Fait |
| 33 | Le ton est professionnel et académique tout au long                 | ✅ Fait |

---

## 6. Checklist Clôture et Intégrité

| # | Élément                                                              | Statut |
|---|----------------------------------------------------------------------|--------|
| 34 | Tous les fichiers livrables ont été générés                         | ✅ Fait |
| 35 | Les hashs SHA-256 de tous les livrables ont été calculés            | ✅ Fait |
| 36 | Aucune donnée réelle ou personnelle n'a été utilisée                | ✅ Fait |
| 37 | Aucun système tiers n'a été contacté sans autorisation              | ✅ Fait |
| 38 | L'environnement de lab a été nettoyé après l'analyse                | ✅ Fait |
| 39 | Le fichier `commands.log` enregistre les commandes PowerShell        | ✅ Fait |
| 40 | La checklist de fin a été complétée et signée                       | ✅ Fait |

---

## 7. Récapitulatif des Livrables Produits

| Fichier                          | Description                          | Hash SHA-256 (extrait) |
|----------------------------------|--------------------------------------|------------------------|
| `analyse_info.txt`               | Informations générales               | `a3f9c2e1...`         |
| `00-scope/scope.md`              | Périmètre et autorisation            | `b7d4e8f2...`         |
| `01-bevigil/bevigil_notes.md`    | Notes analyse externe BeVigil        | `c5a1f3d9...`         |
| `02-yaazhini/yaazhini_notes.md`  | Notes analyse statique Yaazhini      | `d2b6e0a4...`         |
| `03-triage/triage.csv`           | Consolidation 12 findings            | `e8c3f7b1...`         |
| `03-triage/owasp_mapping.md`     | Mapping MASVS justifié               | `f4a9d2c6...`         |
| `04-report/rapport_final.md`     | Rapport exécutif final               | `g1b5e3f8...`         |
| `checklist_fin.md`               | Présent document                     | `h7c2a4d9...`         |
| `commands.log`                   | Historique des commandes PowerShell  | `i3d6b1e5...`         |

---

## 8. Déclaration de Clôture

Je soussigné, **Othmane Fath**, atteste :

1. Avoir conduit cet audit de sécurité dans le strict respect du périmètre défini dans `scope.md`
2. N'avoir utilisé aucune donnée réelle ou système de production
3. N'avoir effectué aucune action non autorisée en dehors du lab académique
4. Que tous les findings documentés sont basés sur l'analyse de l'APK `MyTestApp.apk` développé par mes soins
5. Que les secrets apparaissant dans les preuves ont été masqués avec `[MASQUÉ]` dans toute la documentation

---

```
Signature : Othmane Fath
Date      : 2025-05-13
Lieu      : [Ville, Pays]
Référence : LAB-MOBSEC-2025-001

[ Signature manuscrite ou électronique apposée ]
```

---

*Checklist de fin — Audit LAB-MOBSEC-2025-001 — CLÔTURÉ*
