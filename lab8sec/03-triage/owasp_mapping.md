# 🗺️ Mapping OWASP MASVS — Justification des Correspondances

**Référence :** LAB-MOBSEC-2025-001 | Phase 3  
**Référentiel appliqué :** OWASP MASVS v2.1 (2023)  
**Analyste :** Othmane Fath  
**Date :** 2025-05-12  

---

## 1. Introduction au MASVS

Le **Mobile Application Security Verification Standard (MASVS)** est le référentiel de référence de l'OWASP pour la sécurité des applications mobiles. Dans sa version 2.1, il est structuré autour de **5 catégories principales** :

| Catégorie         | Sigle             | Description                                        |
|-------------------|-------------------|----------------------------------------------------|
| Stockage          | MASVS-STORAGE     | Protection des données au repos                    |
| Cryptographie     | MASVS-CRYPTO      | Utilisation correcte des primitives cryptographiques|
| Authentification  | MASVS-AUTH        | Contrôle d'accès et authentification               |
| Réseau            | MASVS-NETWORK     | Sécurité des communications réseau                 |
| Plateforme        | MASVS-PLATFORM    | Interactions avec l'OS Android/iOS                 |
| Code              | MASVS-CODE        | Qualité et sécurité du code source                 |
| Résilience        | MASVS-RESILIENCE  | Résistance à la rétro-ingénierie et au tampering   |

---

## 2. Mapping Détaillé par Catégorie

---

### 📦 MASVS-STORAGE — Protection des Données au Repos

**Contrôle concerné :** Les données sensibles ne doivent pas être stockées en clair dans des emplacements accessibles.

#### MASVS-STORAGE-1 : Stockage de données sensibles
> *"L'application ne stocke pas de données sensibles dans des emplacements non protégés."*

**Findings associés :**
- **TRIAGE-006** — Mot de passe stocké en clair dans SharedPreferences (`SessionManager.java:35`)

**Justification :** Les SharedPreferences Android sont stockées dans un fichier XML en texte clair à l'emplacement `/data/data/<package>/shared_prefs/`. Bien que cet emplacement soit protégé par les permissions Unix (accès limité à l'UID de l'application), sur un appareil rooté, tout processus avec droits root peut lire ce fichier. Le stockage du mot de passe utilisateur dans ce fichier constitue une violation directe de ce contrôle. L'Android Keystore System doit être utilisé pour les données hautement sensibles.

---

#### MASVS-STORAGE-2 : Secrets dans le code source
> *"L'application ne contient pas de secrets hardcodés dans le code source ou les ressources."*

**Findings associés :**
- **TRIAGE-001** — Clé API Google Maps en clair dans `res/values/strings.xml`

**Justification :** Une clé API constitue une donnée secrète permettant d'utiliser un service payant. Son stockage dans les ressources de l'APK (fichier ZIP décompressable sans outil spécifique) expose directement ce secret. MASVS-STORAGE-2 exige que les secrets ne soient pas embarqués dans le binaire. La bonne pratique consiste à utiliser un backend proxy qui fait les appels Google Maps, de sorte que la clé n'existe jamais côté client.

---

#### MASVS-STORAGE-3 : Journaux applicatifs
> *"L'application ne consigne pas de données sensibles dans les journaux applicatifs."*

**Findings associés :**
- **TRIAGE-007** — Credentials et coordonnées GPS loggés via `Log.d()`

**Justification :** Les logs Android sont accessibles via ADB sur tout appareil en mode débogage, et potentiellement par toute application disposant de la permission `READ_LOGS`. Consigner des mots de passe et des coordonnées GPS dans des logs de debug qui atteignent la version de production est une violation directe de ce contrôle.

---

#### MASVS-STORAGE-8 : Sauvegardes Android
> *"L'application désactive les sauvegardes ou protège les données sensibles lors de sauvegardes."*

**Findings associés :**
- **TRIAGE-009** — `android:allowBackup="true"` sans configuration sélective

**Justification :** Lorsque `allowBackup` est activé sans règles de sélection, l'intégralité des données de l'application (SharedPreferences, bases SQLite, fichiers internes) peut être extraite via `adb backup` sans déverrouillage sur les versions Android antérieures à 9. Cela permet à un attaquant ayant accès USB à l'appareil d'exfiltrer l'ensemble des données persistées.

---

### 🌐 MASVS-NETWORK — Sécurité des Communications

#### MASVS-NETWORK-1 : Transport chiffré
> *"Les données sont chiffrées sur le réseau en utilisant TLS. Le canal sécurisé est utilisé de manière cohérente."*

**Findings associés :**
- **TRIAGE-003** — API backend contactée via HTTP (`http://api.mytestapp-backend.com/v1/`)

**Justification :** MASVS-NETWORK-1 exige l'utilisation systématique de TLS pour toute communication réseau. L'utilisation de HTTP en clair pour transmettre des identifiants et des données de localisation est une violation grave. Android 9+ bloque par défaut les connexions HTTP (sauf si `cleartextTrafficPermitted="true"` est explicitement déclaré), ce qui signifie que l'application a dû explicitement autoriser ce trafic non sécurisé ou cibler une version SDK antérieure.

---

#### MASVS-NETWORK-2 : Vérification des certificats
> *"L'application vérifie le certificat X.509 du point de terminaison distant et n'accepte que les certificats signés par une CA de confiance."*

**Findings associés :**
- **TRIAGE-010** — Absence de certificate pinning

**Justification :** Sans pinning, l'application accepte tout certificat valide signé par une CA du système. Un attaquant peut installer une CA racine malveillante (possible sur Android sans MDM) et effectuer une attaque MitM transparente. Le certificate pinning offre une couche de défense supplémentaire, notamment pertinente pour les applications manipulant des données de localisation sensibles.

---

### 📱 MASVS-PLATFORM — Interactions avec la Plateforme

#### MASVS-PLATFORM-1 : Permissions minimales
> *"L'application ne demande que le minimum de permissions nécessaires à son fonctionnement."*

**Findings associés :**
- **TRIAGE-004** — Permission `READ_SMS` non justifiée par les fonctionnalités

**Justification :** Le principe de moindre privilège impose de ne déclarer que les permissions strictement nécessaires. L'application de commande pizza nécessite `INTERNET`, `ACCESS_FINE_LOCATION` et éventuellement `WRITE_EXTERNAL_STORAGE`, mais pas `READ_SMS`. Demander des permissions non nécessaires augmente la surface d'attaque et peut indiquer un risque de spyware involontaire (ou intentionnel).

---

#### MASVS-PLATFORM-2 : Composants IPC sécurisés
> *"L'application expose des composants IPC uniquement lorsque c'est nécessaire et ceux-ci sont protégés de manière appropriée."*

**Findings associés :**
- **TRIAGE-005** — `OrderDetailActivity` exportée sans permission requise

**Justification :** Un composant Android exporté sans permission est accessible à toute application installée sur le même appareil. Cela constitue une violation de l'isolation inter-applications. MASVS-PLATFORM-2 exige que les composants non destinés à l'usage externe soient marqués `android:exported="false"` ou protégés par une permission personnalisée de niveau `signature`.

---

### 🛡️ MASVS-RESILIENCE — Résistance au Tampering

#### MASVS-RESILIENCE-2 : Protection contre le débogage
> *"L'application implémente des protections anti-débogage et les mécanismes de débogage sont désactivés."*

**Findings associés :**
- **TRIAGE-002** — `android:debuggable="true"` dans le manifeste

**Justification :** `android:debuggable="true"` est l'indicateur le plus direct et le plus dangereux en termes de résilience. Il active le protocole JDWP (Java Debug Wire Protocol), permettant à un attaquant de s'attacher au processus en cours d'exécution, d'inspecter la mémoire, de modifier des variables et de détourner le flux d'exécution.

---

#### MASVS-RESILIENCE-3 : Obfuscation du code
> *"L'application applique une obfuscation à tous ses composants et empêche la désassemblage dynamique."*

**Findings associés :**
- **TRIAGE-011** — ProGuard/R8 désactivé

**Justification :** Sans obfuscation, la décompilation JADX produit du code Java quasi-identique au code source original, exposant l'architecture, les algorithmes et les logiques métier de l'application. L'obfuscation ne constitue pas une protection absolue mais augmente significativement le coût pour un attaquant.

---

### ⚙️ MASVS-CODE — Qualité du Code

#### MASVS-CODE-2 : Signature et intégrité
> *"L'application est signée et provisionnée correctement."*

**Findings associés :**
- **TRIAGE-008** — Application signée avec le debug keystore par défaut

**Justification :** Le debug keystore d'Android est identique sur toutes les installations de l'Android SDK et sa clé privée est universellement connue. Une application signée avec ce keystore ne présente aucune garantie d'intégrité ou d'authenticité.

---

## 3. Synthèse du Mapping

```
┌─────────────────────────────────────────────────────────────┐
│                  Couverture MASVS — MyTestApp               │
├──────────────────────┬──────────────────────────────────────┤
│ MASVS-STORAGE        │ 4 findings (STORAGE-1,2,3,8)        │
│ MASVS-NETWORK        │ 2 findings (NETWORK-1,2)             │
│ MASVS-PLATFORM       │ 2 findings (PLATFORM-1,2)            │
│ MASVS-RESILIENCE     │ 2 findings (RESILIENCE-2,3)          │
│ MASVS-CODE           │ 1 finding  (CODE-2)                  │
│ MASVS-CRYPTO         │ 0 finding                            │
│ MASVS-AUTH           │ 0 finding (non analysé dans ce scope)│
└──────────────────────┴──────────────────────────────────────┘
```

---

*Document de mapping OWASP MASVS — LAB-MOBSEC-2025-001*
