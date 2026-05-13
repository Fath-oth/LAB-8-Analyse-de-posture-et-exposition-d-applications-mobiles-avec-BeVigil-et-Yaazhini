# 📊 Rapport Final d'Audit de Sécurité Mobile

---

```
┌─────────────────────────────────────────────────────────────────┐
│          RAPPORT D'AUDIT DE SÉCURITÉ — APPLICATION ANDROID      │
│                        MyTestApp v1.0                           │
│              com.example.mytestapp — Android SDK 33             │
├─────────────────────────────────────────────────────────────────┤
│  Référence   : LAB-MOBSEC-2025-001                              │
│  Analyste    : Othmane Fath                                     │
│  Date        : 2025-05-13                                       │
│  Version     : 1.0 — FINAL                                      │
│  Diffusion   : Académique (restreint)                           │
└─────────────────────────────────────────────────────────────────┘
```

---

## 1. Synthèse Exécutive

L'audit de sécurité de l'application Android **MyTestApp** (`com.example.mytestapp`) a été conduit entre le 10 et le 13 mai 2025 dans le cadre d'un lab de sécurité mobile. L'analyse a combiné une phase de reconnaissance externe via la plateforme OSINT **BeVigil** et une analyse statique approfondie à l'aide de **Yaazhini**, complétée par une décompilation manuelle avec JADX.

### Verdict Global : 🔴 CRITIQUE

L'application présente un niveau de sécurité **inacceptable** pour un déploiement en production. Sur les 12 findings identifiés, **2 sont de sévérité Critique**, **4 sont de sévérité Élevée** et **4 sont de sévérité Moyenne**. Ces vulnérabilités, prises dans leur ensemble, exposent l'utilisateur à des risques significatifs de vol de données, d'interception réseau et d'atteinte à la vie privée.

L'application ne satisfait actuellement aucun des niveaux de vérification définis par l'OWASP MASVS (ni L1, ni L2).

### Tableau de Bord des Risques

```
 Critique  ████████ 2
 Élevé     ████████████████ 4
 Moyen     ████████████████ 4
 Faible    ████████ 2
           ─────────────────────
           Total : 12 findings
```

| Indicateur                        | Valeur          |
|-----------------------------------|-----------------|
| Score de risque global            | 🔴 Critique (3.4/10)|
| Conformité MASVS L1               | ❌ Non conforme |
| Protocoles chiffrés utilisés      | 0%              |
| Secrets hardcodés détectés        | 3               |
| Permissions non justifiées        | 1               |
| Composants dangereux exposés      | 2               |

---

## 2. Top 5 des Constats Critiques

---

### 🥇 Constat #1 — Clé API Google Maps Hardcodée

**Sévérité :** 🔴 Critique | **CVSS v3.1 :** 7.5 (AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N)

La clé d'API Google Maps est stockée en texte clair dans le fichier de ressources `res/values/strings.xml`. Cette clé est récupérable en moins de 30 secondes par toute personne disposant de l'APK, sans outil spécialisé. Elle permet d'effectuer des appels Google Maps aux frais du développeur, pouvant entraîner une interruption du service (dépassement de quota) ou des pertes financières directes.

**Risque métier :** Financier + Disponibilité du service

---

### 🥈 Constat #2 — Mode Debug Activé (`android:debuggable="true"`)

**Sévérité :** 🔴 Critique | **CVSS v3.1 :** 8.4 (AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N)

L'attribut `android:debuggable="true"` présent dans le manifeste Android active le protocole JDWP sur le processus de l'application. Un attaquant avec accès USB à l'appareil peut s'attacher au processus en temps réel, inspecter et modifier la mémoire, extraire des tokens d'authentification, des mots de passe et des données GPS, et contourner la logique de sécurité de l'application.

**Risque métier :** Confidentialité + Intégrité + Contournement des contrôles d'accès

---

### 🥉 Constat #3 — Transmission des Données en Clair (HTTP)

**Sévérité :** 🟠 Élevé | **CVSS v3.1 :** 7.4 (AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:N)

L'ensemble des communications avec le backend (`http://api.mytestapp-backend.com/v1/`) s'effectue via HTTP non chiffré. Les identifiants de connexion, les tokens d'authentification, les données de localisation GPS et l'historique des commandes transitent en clair sur le réseau. Sur un Wi-Fi public, une attaque Man-in-the-Middle est triviale avec des outils comme mitmproxy ou Wireshark.

**Risque métier :** Vol de credentials + Violation de la vie privée (données de localisation)

---

### 4️⃣ Constat #4 — Permission READ_SMS Non Justifiée

**Sévérité :** 🟠 Élevé | **CVSS v3.1 :** 6.5 (AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:N/A:N)

La permission Android dangereuse `READ_SMS` est déclarée dans le manifeste sans qu'aucune fonctionnalité de l'application ne la nécessite. Cette permission donne accès à l'intégralité de la boîte SMS de l'utilisateur, incluant potentiellement des codes d'authentification à deux facteurs, des notifications bancaires et des communications personnelles. En cas de compromission de l'application, cet accès pourrait être exploité pour contourner des mécanismes 2FA.

**Risque métier :** Violation de la vie privée + Contournement de l'authentification multi-facteurs

---

### 5️⃣ Constat #5 — Stockage de Mot de Passe en Clair (SharedPreferences)

**Sévérité :** 🟠 Élevé | **CVSS v3.1 :** 6.8 (AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N)

Le mot de passe de l'utilisateur est persisté en clair dans les SharedPreferences de l'application (`SessionManager.java:35`). Sur un appareil rooté — une configuration courante chez les utilisateurs avancés et les testeurs — ce fichier XML est lisible directement depuis le système de fichiers. Cette pratique est contraire à toutes les recommandations de l'OWASP MASVS et aux guidelines Android.

**Risque métier :** Vol de credentials + Compromission du compte utilisateur

---

## 3. Trois Recommandations Prioritaires

---

### 🔧 Priorité #1 — Migrer Vers HTTPS et Sécuriser les Secrets

**Effort :** ⭐⭐ Moyen | **Impact :** 🔴 Critique | **Délai recommandé :** Immédiat

Cette recommandation regroupe les deux vecteurs d'attaque les plus exploitables à distance :

**Actions concrètes :**

**a) Migration HTTPS :**
```java
// AVANT (dangereux)
private static final String BASE_URL = "http://api.mytestapp-backend.com/v1/";

// APRÈS (sécurisé)
private static final String BASE_URL = "https://api.mytestapp-backend.com/v1/";
```

```xml
<!-- res/xml/network_security_config.xml -->
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system"/>
        </trust-anchors>
    </base-config>
</network-security-config>
```

**b) Suppression de la clé Google Maps du code client :**
- Créer un endpoint backend proxy : `GET /api/maps/geocode?address=...`
- Le serveur effectue l'appel Google Maps avec la clé stockée côté serveur
- Restreindre la clé dans Google Cloud Console par HTTP referrer et bundle ID

---

### 🔧 Priorité #2 — Désactiver le Mode Debug et Activer l'Obfuscation

**Effort :** ⭐ Faible | **Impact :** 🔴 Critique | **Délai recommandé :** Immédiat

**Actions concrètes :**

```xml
<!-- AndroidManifest.xml — NE PAS mettre debuggable=true manuellement -->
<!-- Gradle gère automatiquement cet attribut selon le buildType -->
<application
    android:label="MyTestApp"
    <!-- Supprimer android:debuggable="true" -->
    android:allowBackup="false"
    ...>
```

```groovy
// build.gradle (app)
android {
    buildTypes {
        release {
            minifyEnabled true
            shrinkResources true
            debuggable false  // explicite pour la clarté
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
            signingConfig signingConfigs.release
        }
        debug {
            debuggable true  // uniquement pour les builds de développement
        }
    }
}
```

---

### 🔧 Priorité #3 — Réviser les Permissions et Sécuriser le Stockage

**Effort :** ⭐⭐ Moyen | **Impact :** 🟠 Élevé | **Délai recommandé :** Court terme (< 2 semaines)

**Actions concrètes :**

**a) Supprimer la permission READ_SMS :**
```xml
<!-- AndroidManifest.xml — SUPPRIMER cette ligne -->
<!-- <uses-permission android:name="android.permission.READ_SMS" /> -->
```

**b) Utiliser Android Keystore pour les données sensibles :**
```java
// Remplacement de SharedPreferences par EncryptedSharedPreferences (Jetpack Security)
MasterKey masterKey = new MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build();

SharedPreferences encryptedPrefs = EncryptedSharedPreferences.create(
    context,
    "UserSession",
    masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
);
// NE JAMAIS stocker le mot de passe — stocker uniquement le token JWT
encryptedPrefs.edit().putString("auth_token", jwtToken).apply();
```

**c) Protéger les composants exportés :**
```xml
<activity
    android:name=".OrderDetailActivity"
    android:exported="false" />  <!-- Ou android:permission="...INTERNAL" -->
```

---

## 4. Plan de Remédiation Suggéré

| Priorité | Action                              | Délai    | Effort | Impact |
|----------|-------------------------------------|----------|--------|--------|
| P0       | Supprimer debuggable=true           | J+0      | 5 min  | Critique|
| P0       | Migrer vers HTTPS                   | J+1      | 1h     | Critique|
| P0       | Retirer la clé Maps du client       | J+2      | 4h     | Critique|
| P1       | Supprimer permission READ_SMS       | J+2      | 5 min  | Élevé  |
| P1       | Chiffrer les SharedPreferences      | J+3      | 2h     | Élevé  |
| P1       | Fermer les composants exportés      | J+3      | 30 min | Élevé  |
| P2       | Supprimer les logs sensibles        | J+5      | 2h     | Moyen  |
| P2       | Activer ProGuard                    | J+5      | 2h     | Moyen  |
| P2       | Générer keystore de production      | J+5      | 1h     | Moyen  |
| P3       | Implémenter certificate pinning     | J+14     | 4h     | Moyen  |
| P3       | Configurer allowBackup              | J+14     | 30 min | Faible |

---

## 5. Conclusion

Cet audit révèle que l'application **MyTestApp** présente des vulnérabilités fondamentales qui, combinées, créent une chaîne d'exploitation réaliste : un attaquant sur le réseau local peut intercepter les credentials via HTTP, puis, avec un accès physique à l'appareil, extraire les données persistées via le debug keystore et ADB. La mise en œuvre des trois recommandations prioritaires permettrait d'éliminer les risques les plus critiques et de porter l'application au niveau de conformité MASVS L1.

> Ce rapport a été produit dans un cadre académique. Les vulnérabilités décrites ont été intentionnellement introduites à des fins pédagogiques.

---

**Signé :** Othmane Fath  
**Date :** 2025-05-13  
**Référence :** LAB-MOBSEC-2025-001 — v1.0 FINAL
