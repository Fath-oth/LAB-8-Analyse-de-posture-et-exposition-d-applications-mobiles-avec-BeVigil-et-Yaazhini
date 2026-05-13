# 🌐 Notes d'Analyse — BeVigil OSINT Platform

**Référence :** LAB-MOBSEC-2025-001 | Phase 1  
**Outil :** BeVigil (cloud.bevigil.com)  
**Date d'analyse :** 2025-05-10  
**Analyste :** Othmane Fath  

---

## 1. Présentation de l'Outil

**BeVigil** est une plateforme d'intelligence sur la sécurité mobile (OSINT) permettant d'analyser des applications Android à partir de leur package name ou de leur APK. Elle indexe des millions d'applications et expose les endpoints, clés API, sous-domaines et comportements réseau détectés par analyse statique automatisée.

**Mode utilisé :** Soumission directe de l'APK (`MyTestApp.apk`)  
**Durée d'analyse :** ~3 minutes 42 secondes

---

## 2. Informations Générales Détectées

| Champ                  | Valeur détectée                          |
|------------------------|------------------------------------------|
| Package Name           | `com.example.mytestapp`                  |
| Nom de l'application   | MyTestApp                                |
| Version                | 1.0 (versionCode: 1)                     |
| SDK minimum            | 21 (Android 5.0 Lollipop)               |
| SDK cible              | 33 (Android 13)                          |
| Permissions déclarées  | 8 (dont 2 dangereuses)                   |
| Activités exportées    | 2                                        |
| Services détectés      | 1 (LocationService)                      |
| Bibliothèques tierces  | Google Maps SDK, Volley, Gson            |
| Certificat de signature | Auto-signé (debug keystore)             |

> ⚠️ **Observation critique :** L'application est signée avec un **debug keystore** (`androiddebugkey`), ce qui indique qu'elle n'a jamais été préparée pour une distribution sécurisée. Un certificat debug ne devrait jamais être utilisé hors contexte de développement.

---

## 3. Domaines et Endpoints API Exposés

BeVigil a détecté les URLs et domaines suivants extraits des chaînes de caractères et des ressources de l'APK :

### 3.1 Domaine Backend Principal

```
http://api.mytestapp-backend.com/v1/
```

> ⚠️ **CRITIQUE — Protocole HTTP non sécurisé** : Le domaine backend est contacté via HTTP en clair. Toutes les données transmises (identifiants, tokens, données GPS) sont potentiellement interceptables par une attaque de type Man-in-the-Middle (MitM).

### 3.2 Endpoints Identifiés

| Endpoint                                    | Méthode | Données transmises              |
|---------------------------------------------|---------|----------------------------------|
| `http://api.mytestapp-backend.com/v1/login` | POST    | `username`, `password` (JSON)   |
| `http://api.mytestapp-backend.com/v1/orders`| GET/POST| `user_id`, `location`, `items`  |
| `http://api.mytestapp-backend.com/v1/history`| GET    | `user_id`, token d'auth         |
| `http://api.mytestapp-backend.com/v1/track` | POST    | Coordonnées GPS `lat`/`lng`     |

### 3.3 Références Google Maps

```
https://maps.googleapis.com/maps/api/
```

Clé API détectée dans les ressources (voir section 4).

---

## 4. Secrets et Clés Identifiés

| Type de secret          | Localisation dans l'APK           | Valeur (masquée)     |
|-------------------------|-----------------------------------|----------------------|
| Clé API Google Maps     | `res/values/strings.xml`          | `AIzaSy[MASQUÉ]`     |
| URL backend hardcodée   | `assets/config.properties`        | `http://api.mytest…` |
| Token de test statique  | `res/raw/test_config.json`        | `Bearer [MASQUÉ]`    |

> 🔴 **Risque élevé** : La clé Google Maps étant exposée dans les ressources de l'APK, tout acteur malveillant peut extraire l'APK (disponible sur l'appareil), décompiler les ressources avec APKTool et récupérer la clé en clair. Cette clé peut ensuite être utilisée pour effectuer des appels API Google aux frais du développeur.

---

## 5. Technologies Détectées

| Catégorie             | Technologie / Version          |
|-----------------------|-------------------------------|
| Langage               | Java (compilé avec JDK 11)    |
| Framework réseau      | Volley 1.2.1                  |
| Sérialisation         | Gson 2.10.1                   |
| Cartographie          | Google Maps SDK 18.2.0        |
| Persistance locale    | SQLite (Android natif)        |
| Logging               | Android Log (non obfusqué)    |
| Build system          | Gradle 8.0                    |
| Obfuscation           | **Aucune** (ProGuard désactivé)|

---

## 6. Score de Risque BeVigil

| Catégorie              | Score (/10) | Niveau    |
|------------------------|-------------|-----------|
| Sécurité des données   | 3/10        | 🔴 Critique|
| Sécurité réseau        | 2/10        | 🔴 Critique|
| Gestion des secrets    | 2/10        | 🔴 Critique|
| Permissions            | 5/10        | 🟡 Moyen  |
| Composants exposés     | 5/10        | 🟡 Moyen  |
| **Score global**       | **3.4/10**  | 🔴 Critique|

---

## 7. Sous-domaines Supplémentaires Détectés

```
dev.mytestapp-backend.com        ← Environnement de développement exposé
staging.mytestapp-backend.com    ← Environnement de staging accessible
```

> ⚠️ La présence de sous-domaines de développement et de staging référencés dans le code de production est une mauvaise pratique. Ces environnements présentent généralement des configurations de sécurité moins strictes.

---

## 8. Recommandations Issues de cette Phase

1. Migrer immédiatement vers **HTTPS** pour tous les endpoints.
2. Retirer la clé Google Maps du code et utiliser un **proxy côté serveur**.
3. Signer l'application avec un **keystore de production** avant toute distribution.
4. Activer **ProGuard/R8** pour l'obfuscation du code.
5. Supprimer les références aux environnements dev/staging du code de production.

---

*Fin de la phase d'analyse externe BeVigil — Passage à l'analyse statique Yaazhini*
